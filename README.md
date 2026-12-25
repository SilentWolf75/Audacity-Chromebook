# Audacity for Chromebook

**[Open the Chromebook installer page](https://silentwolf75.github.io/Audacity-Chromebook/)** and choose **Copy install command**. Skip the .deb file on newer Chromebooks.

This independent experimental Android port requires x86-64 Android 9 or newer, Linux Terminal and ADB debugging. Save your work and close Audacity first.

If ADB is already enabled, go straight to Terminal. Otherwise, read [Google’s instructions](https://support.google.com/chromebook/answer/9770692). **Turning ADB off later requires a factory reset.** Set up Linux in Settings, then open **Develop Android apps → Enable ADB debugging** and restart. Stop if asked to reset the device.

### Install or update
Open the Linux Terminal, paste the command with **Ctrl + Shift + V**, and press Enter. Choose **Allow** if prompted. When you see **Success**, launch **Audacity Android Experimental**.

```bash
(set -e; command -v adb >/dev/null && command -v curl >/dev/null || { sudo apt-get update && sudo apt-get install -y adb curl || exit 1; }; work=$(mktemp -d); trap 'rm -f "$work/Audacity.apk"; rmdir "$work"' EXIT; cd "$work"; curl -fL --retry 2 -o Audacity.apk https://github.com/SilentWolf75/Audacity-Chromebook/releases/download/v1.0.0-preview/Audacity-Android-Experimental-x86_64.apk; echo 'c9ecc6a967f01694e295edd08270ff6f4d8916249218bcd536a1fc8b5c50012a  Audacity.apk' | sha256sum -c -; adb connect arc:5555; echo 'Choose Allow on your Chromebook if prompted.'; timeout 90 adb -s arc:5555 wait-for-device || { echo 'Check ADB debugging and choose Allow, then try again.'; exit 1; }; adb -s arc:5555 shell getprop ro.product.cpu.abilist | tr -d '\r' | grep -qw x86_64 || { echo 'This build needs x86-64 Android.'; exit 1; }; adb -s arc:5555 install -r Audacity.apk)
```

[Download the APK directly](https://github.com/SilentWolf75/Audacity-Chromebook/releases/download/v1.0.0-preview/Audacity-Android-Experimental-x86_64.apk) if you already use ADB. The command downloads and verifies it for you. It installs adb and curl if needed.

Local files, playback and recording worked on an Acer Chromebook 315. Download Google Drive files first. Saving and exporting to shared storage are unfinished. This installation command still needs a Chromebook test.
