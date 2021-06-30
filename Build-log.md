## 2021-06-28
* Purchased Rpi and SD card
* Installed stock Raspbian with the Raspberry Pi Imager tool
* Connected to the home WLAN.

### Issues
 - There was no image on the screen. Turns out the HDMI-DisplayPort cable didn't work with the Pi. Used a DVI-HDMI cable instead.

## 2021-06-29
* Re-imaged the SD card with new settings. Press Ctrl-Shift-X in the imager tool to access settings.
  https://www.thedigitalpictureframe.com/how-to-set-up-your-raspberry-pi-for-your-digital-picture-frame/
  - WLAN settings loaded on the card, country, SSID, PSK
  - Keyboard layout, hostname (fotoram.local), my SSH pubkey
* Change password for `pi`
* `sudo apt-get install neovim`
* Updated the base system `sudo apt-get update + upgrade`. Reboot.
* Install pipx, for installing picframe in a venv `sudp apt-get install pipx`
* Add BK as backup hotspot in wpa_supplicant
* Disable cups. `sudo systemctl disable cups ; sudo systemctl disable cups-browsed`

### Wireguard
https://git.zx2c4.com/wireguard-tools/about/src/man/wg-quick.8
* `sudo apt-get install wireguard`
* sudo vi /etc/wireguard/wg_sv4.conf
```
[Interface]
Address = 192.168.20.15/24
PrivateKey = <...>
# PublicKey = PMhNvQhTuKBmtnHo7UrBkZvuNC6RRgVfNf95L3p0LiI=

[Peer]
PublicKey = TXf+5RLvW1Up9g3lFs7GyzFQVN4Ys9eRYBpE54O7zHg=
AllowedIPs = 192.168.20.0/24
Endpoint = <domain>:51820
PersistentKeepalive = 25
```

* `sudo systemctl enable wg-quick@wg_sv4` + `sudo systemctl start wg-quick@wg_sv4`

* Add the new peer on the router and restart the interface.

### Samba
`sudo apt-get install samba`. Say no to WINS config.
`sudo smbpasswd -a pi`. Create a user.
### Issues
 - The WLAN password entered in the RPi imager was stored as a hash in /etc/wpa_supplicant/wpa_supplicant.conf. That didn't work, so I had to connect to the WLAN using the GUI.
 - The keyboard layout wasn't set correctly from the imager.

### Picframe setup
* Install picframe `pipx install --system-site-packages picframe`. System packages are required since the wheel for numpy doesn't support the RPi.
* `. .profile` after installation completes.
* Increase graphics memory to 128 MB in raspi-config (advanced settings), 64 MB is not enough for picframe.
* picframe -i .
* Adjust picframe_data/config/configuration.yaml according to https://www.thedigitalpictureframe.com/how-to-add-crossfading-slide-transitions-to-your-digital-picture-frame-using-pi3d/
* Set systemd to autostart the viewer. File ~/.config/systemd/user/picframe.service
```
[Unit]
Description=PictureFrame on Pi3

[Service]
ExecStart=/home/pi/.local/bin/picframe ~/picframe_data/config/configuration.yaml
#Restart=always

[Install]
WantedBy=default.target
```
* chmod 644 ~/.config/systemd/user/picframe.service
* systemctl --user daemon-reload
* systemctl --user enable picframe.service

## Issues 
* Picframe doesn't require pyheif, so it can't display heic images by default.
  https://www.thedigitalpictureframe.com/the-heic-photo-format-now-works-with-the-pi3d-digital-picture-frame-image-viewer/

#### Installing pyheif
The Pi 3A+ starts to swap with make -j4, even -j2 fails when linking.
```
sudo apt-get install libffi-dev  # required for building pyheif

wget https://github.com/strukturag/libheif/releases/download/v1.12.0/libheif-1.12.0.tar.gz
tar xzf ; cd ; 
./configure --disable-static --disable-go --disable-examples --disable-tests --disable-visibility --disable-rav1e --disable-x265 --disable-aom --disable-gdk-pixbuf
make 
sudo make install

pipx inject picframe pyheif
```