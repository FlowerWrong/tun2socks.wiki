Welcome to the tun2socks wiki!

## android

1. root you android device
2. `GOOS=linux GOARCH=arm GOARM=7 go build -o tun2socks cmd/main.go`, edit `GOARM` for free.
3. `adb push tun2socks /data/local/tmp/` and `adb push config.ini /data/local/tmp/`
4. start tun2socks

```bash
adb shell "su -c 'sleep 1'"
adb start-server

adb shell
cd /data/local/tmp/
./tun2socks -config=config.ini
```