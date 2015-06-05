#How to enable USB host API support

1. Some Android devices have no support [USB On The Go (OTG)](http://en.wikipedia.org/wiki/USB_On-The-Go)
2. [USB host mode is supported in Android 3.1 and higher](http://developer.android.com/guide/topics/connectivity/usb/host.html)
3. Also for this you need ROOT access.



To enable USB host API support you should add a file named
android.hardware.usb.host.xml and containing the following lines:

```xml
<permissions>
 <feature name="android.hardware.usb.host"/>
</permissions>
```

into folder

```sh
/system/etc/permissions
```

in that folder find file named
>handheld_core_hardware.xml or tablet_core_hardware.xml

and add

```xml
<feature name="android.hardware.usb.host" />
```
into ```<permissions>``` section.

Reboot your device. USB host API should work.

Procedure:

```sh
adb pull /system/etc/permissions/tablet_core_hardware.xml
```

Update that file and create android.hardware.usb.host.xml as specified by Greg-q.

```sh
adb push android.hardware.usb.host.xml /system/etc/permissions
adb push tablet_core_hardware.xml /system/etc/permissions
```
Reboot.

##Videos:

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/oaXYMx8-SZ4/0.jpg)](https://www.youtube.com/watch?v=oaXYMx8-SZ4)

##links:
http://stackoverflow.com/a/11992683/984156

http://stackoverflow.com/a/17036007/984156