# Preparation

1. Set up the AIKEA HW kit
1. Prepare a SD card >= 8 GB
1. Get the latest AIKEA product image
1. AIKEA User Guide

# Create AIKEA SD Card

```
$ unzip -p /media/debug/2bfe335b-b9b8-411e-ae98-513c90ea3cb5/2020-01-16-raspbian-buster-aikea.zip | sudo dd of=/dev/sdc bs=4M conv=fsync status=progress
$ sudo sync
```

# Boot and Setup AIKEA

1. Follow the AIKEA User Guide and connect AIKEA to your WiFi AP.
2. You do not need to reboot AIKEA after connecting to your WiFi AP.

# Personalize AIKEA

1. SSH login with the new local IP allocated by your WiFi AP.
1. Add more WiFi APs
    1. Edit `/etc/wpa_supplicant.conf`
1. Extend root filesystem size if your SD card is > 8 GB
    1. Run `raspi-config`
    1. Choose `7 Advanced Options` -> `A1 Expand Filesystem ...`
    1. Reboot
    1. If you can not see the desktop UI after rebooting, mount the SD card, remove `quiet` from `boot/cmdline.txt`, and reboot again