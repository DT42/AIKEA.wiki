# Modifications Based on BerryNet Image

1. Manually create /var/log/aikea.
1. Manually delete /var/log/berrynet/ and /etc/supervisor/conf.d/berrynet_tflite.conf.
1. Config package needs to divert dnsmsq config.
1. Manually `cp -a etc/* /etc` changes `/etc/raspap` www-data:www-data to pi:pi. The functional scripts will hit by permission errors.
1. Manually build and install no-license checking bntrainer.
1. Manually install Telegram and camera clients.
1. Manually disable apache2.

# Cleanup Steps

1. Follow BerryNet steps: https://github.com/DT42/BerryNet-repo/wiki/Create-BerryNet-Image

    ```
    $ sudo apt-get clean
    $ sudo apt-get autoclean
    $ sudo rm -rf /var/log/aikea/*
    $ rm -rf ~/.bash_history
    ```

1. Delete `/etc/raspap/telegram.json`.
1. Delete WiFi AP info from admin page.
1. SSH login by 192.168.50.1.
1. Shutdown.

# Create Image from SD Card

Note: The SD card size for creating image is 8 GB.

```
$ sudo dd if=/dev/sdc bs=4M conv=fsync status=progress | zip -9 > /media/debug/2bfe335b-b9b8-411e-ae98-513c90ea3cb5/2020-01-16-raspbian-buster-aikea.zip
```

# Verify Image by Creating AIKEA SD Card

Note: The SD card size for writing image is >= 8 GB.

```
$ unzip -p /media/debug/2bfe335b-b9b8-411e-ae98-513c90ea3cb5/2020-01-16-raspbian-buster-aikea.zip | sudo dd of=/dev/sdc bs=4M conv=fsync status=progress
```