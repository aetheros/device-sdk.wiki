When a host is connected to a device's Wi-Fi AP, ADB can be used to get a shell on the device, and for app management.

Ensure the `adb` command is installed on the host.

Create a connection to the device's adb service:
```
adb connect 192.168.225.1:5555
```

If successful, the `adb devices` command will show the attached device:
```
$ adb devices
...
192.168.225.1:5555	device
```

If `192.168.225.1:5555` is the only device listed, then the `-s` option is not necessary when using `adb` or `aosapp`.  Otherwise, use `-s 192.168.225.1:5555` to specify which device is being addressed.

To open a shell on the device, use the `adb -s 192.168.225.1:5555 shell`.

`aosapp` also accepts the `-s` option. For example:
```
{aossdk} bryan@platypus:~/code/git/aos-metering-app$ aosapp -s 192.168.225.1:5555 activate
aos_metering_app running      [ok]
[STATUS: aos_metering_app activated]
```

