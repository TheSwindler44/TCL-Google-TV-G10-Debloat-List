# TCL G10 Google TV Debloat

ADB debloating instructions for the TCL G10 (US model, Android 14, AU12 firmware).

## 1. Enable ADB

On the TV:

1. Open **Settings → System → About**.
2. Select **Android TV OS Build** repeatedly to enable Developer Options.
3. Open **Developer Options**.
4. Enable **USB debugging** or wireless debugging.
5. Note the TV's IP address.

## 2. Connect to the TV

Replace the example IP with your TV's IP address:

```bash
adb connect 192.168.0.160:5555
```

Check the connection:

```bash
adb devices
```

The TV must appear with the status `device` before continuing.

## 3. Apply the Debloat List

Run:

```bash
while IFS= read -r pkg; do
    pkg="${pkg%%#*}"
    pkg="$(echo "$pkg" | xargs)"
    [ -z "$pkg" ] && continue
    adb shell pm disable-user --user 0 "$pkg"
done < debloat.txt
```


## 4. Verify Disabled Packages

List all currently disabled packages:

```bash
adb shell pm list packages -d
```

Check whether a particular package is disabled:

```bash
adb shell pm list packages -d | grep PACKAGE_NAME
```

## 5. Restart the TV

```bash
adb reboot
```

Disabled package states persist across normal restarts. The debloat list does not need to be applied again.

## 6. Re-enable a Disabled Package

To restore an individual application or service:

```bash
adb shell pm enable --user 0 PACKAGE_NAME
```

For example, restore Google TV Ambient Mode:

```bash
adb shell pm enable --user 0 com.google.android.apps.tv.dreamx
```

The package should return to its enabled state immediately. Some services may require a restart.

### Important: TCL Services

The debloat list disables these two TCL packages. If you experience issues with TCL functionality or memory management, restore them:

**TCL User Agreement:**

```bash
adb shell pm enable --user 0 com.tcl.useragreement
```

**TCL Guard:**

```bash
adb shell pm enable --user 0 com.tcl.guard
```

You can restore both at once:

```bash
adb shell pm enable --user 0 com.tcl.useragreement
adb shell pm enable --user 0 com.tcl.guard
```

## 7. Restore All Packages in the Debloat List

To re-enable every package in the list, run:

```bash
while IFS= read -r pkg; do
    pkg="${pkg%%#*}"
    pkg="$(echo "$pkg" | xargs)"
    [ -z "$pkg" ] && continue
    adb shell pm enable --user 0 "$pkg"
done < debloat.txt
```

This restores the packages listed in `debloat.txt`, including packages that may already have been disabled before applying the list.

---

## Warnings

**Never disable:**

```text
com.google.android.apps.tv.launcherx
```

Disabling this package has caused boot loops on the exact G10 US / AU12 firmware.

Keep these essential packages enabled:

- `com.google.android.gms` — Google Play Services
- `com.google.android.gsf` — Google Services Framework
- `com.google.android.apps.mediashell` — Chromecast
- `com.google.android.tungsten.setupwraith` — Google TV setup
- `com.tcl.systemserver` — TCL system services
- `com.tcl.tv` — Television functionality
- `com.tcl.tvinput` — TV input
- `com.tcl.ttvs` — TCL firmware/update functionality

**Note:** Disabled packages persist after reboot. A factory reset may restore their original states. This profile is intended for the TCL G10 US model running Android 14 / AU12; other models and firmware versions may have different package dependencies.
