# Auto-Blank Laptop Screen on ZimaOS (Wake on Keypress)

When running **ZimaOS** on a repurposed laptop, keeping the lid open helps with cooling, but leaving the display on 24/7 wastes power and causes screen burn-in. 

This guide sets up automatic console blanking after **1 minute** of inactivity and wakes the display immediately when any key is pressed—without needing to modify GRUB or risk losing settings during minor updates.

## 1. Quick Test (Current Session Only)

Open the ZimaOS web terminal (**Settings > General > Developer mode > SSH web-based terminal**) and run:

```bash
sudo bash -c 'TERM=linux setterm --blank 1 --powersave powerdown --powerdown 1 < /dev/tty1 > /dev/tty1'
