**Simple script which runs on boot and puts swap on zram**

- prevents swap from wearing out the sd-card
- is faster than disk backed swap

**Install**
```
sudo bash -c "$(wget -O - https://github.com/wiedehopf/adsb-scripts/raw/master/zram-swap-install.sh)"
```

**Uninstall**

```
sudo systemctl disable --now zram-swap
sudo reboot
```