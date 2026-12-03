# Auto-Blank Laptop Screen on ZimaOS (Wake on Keypress)

I'm a novice tinkering with an old laptop repurposed as a ZimaOS home server. I wanted to keep the lid open for better cooling without leaving the screen glowing 24/7, and after a bit of trial and error, put together these commands to turn the display off after 1 minute of inactivity and wake it back up as soon as you press any key.

This guide configures the Linux console to automatically blank and power down the display after **1 minute** of inactivity and wake immediately when any key is pressed—without touching GRUB or risking `systemd` TTY lockups.

---

## Quick Setup (All-in-One)

1. Open the ZimaOS web dashboard and go to **Settings > General > Developer mode > SSH web-based terminal** (or connect via SSH).
2. Run this single command to apply screen blanking immediately **and** save it to run automatically on every reboot:

```bash
sudo bash -c 'TERM=linux setterm --blank 1 --powersave powerdown --powerdown 1 < /dev/tty1 > /dev/tty1' && (sudo crontab -l 2>/dev/null | grep -v setterm; echo "@reboot sleep 10 && TERM=linux /usr/bin/setterm --blank 1 --powersave powerdown --powerdown 1 < /dev/tty1 > /dev/tty1") | sudo crontab -
```

Leave the keyboard untouched for 60 seconds—the screen will turn off and wake back up as soon as you press any key.

---

## Step-by-Step Commands (If You Prefer Running Separately)

### 1. Test in the Current Session
```bash
sudo bash -c 'TERM=linux setterm --blank 1 --powersave powerdown --powerdown 1 < /dev/tty1 > /dev/tty1'
```

### 2. Persist Across Reboots via Cron
```bash
(sudo crontab -l 2>/dev/null | grep -v setterm; echo "@reboot sleep 10 && TERM=linux /usr/bin/setterm --blank 1 --powersave powerdown --powerdown 1 < /dev/tty1 > /dev/tty1") | sudo crontab -
```

### 3. Verify the Cron Job Was Saved
```bash
sudo crontab -l
```

---

## Customization & Extras

### Change the Idle Timeout
Replace `1` in both `--blank 1` and `--powerdown 1` with your preferred number of minutes (for example, `5` for 5 minutes):

```bash
sudo bash -c 'TERM=linux setterm --blank 5 --powersave powerdown --powerdown 5 < /dev/tty1 > /dev/tty1' && (sudo crontab -l 2>/dev/null | grep -v setterm; echo "@reboot sleep 10 && TERM=linux /usr/bin/setterm --blank 5 --powersave powerdown --powerdown 5 < /dev/tty1 > /dev/tty1") | sudo crontab -
```

### Prevent Sleep if the Lid Is Closed Accidentally
If you also want ZimaOS to stay awake if the laptop lid is ever bumped shut:

```bash
sudo sed -i 's/^#\?HandleLidSwitch=.*/HandleLidSwitch=ignore/' /etc/systemd/logind.conf && sudo systemctl restart systemd-logind
```

### Undo / Disable Auto-Blanking
To remove the reboot rule and set the console timeout back to default (`0` = never blank):

```bash
(sudo crontab -l 2>/dev/null | grep -v setterm) | sudo crontab - && sudo bash -c 'TERM=linux setterm --blank 0 --powersave off < /dev/tty1 > /dev/tty1'
```

---

## Why This Approach?

* **Why `sudo bash -c`?** Running `sudo setterm ... < /dev/tty1 > /dev/tty1` directly fails with `-bash: /dev/tty1: Permission denied` because the unprivileged shell evaluates `<` and `>` before `sudo` elevates. Wrapping the command in `sudo bash -c` opens `/dev/tty1` as root.
* **Why `TERM=linux`?** SSH and web terminals default to `TERM=xterm`, which prevents `setterm` from sending Linux virtual console powerdown escape sequences.
* **Why `@reboot` cron instead of `systemd` `TTYPath`?** Binding a `systemd` unit with `TTYPath=/dev/tty1` conflicts with `getty@tty1.service` (ZimaOS's console UI) and hangs `systemctl`. A delayed `@reboot` cron entry avoids TTY ownership locks cleanly.
* **Note on ZimaOS updates:** Major ZimaOS appliance upgrades can occasionally reset host-level `/var/spool/cron` or `/etc` modifications. If the screen stops blanking after a major OS update, re-run the Quick Setup command above.
