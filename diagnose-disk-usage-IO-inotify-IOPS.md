```
apt install inotify-tools
```

```
stdbuf -oL -eL inotifywait -r -m /etc /opt /root /home /usr /lib /boot /var 2>&1 | stdbuf -oL grep -v -e OPEN -e NOWRITE -e ACCESS -e /exclude_dir
```

Diagnosing disk writes.
Use extra -e arguments for the grep to exclude directories