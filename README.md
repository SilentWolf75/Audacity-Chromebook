# Audacity for Chromebook

**[Download Audacity-Chromebook-Setup.deb](https://github.com/SilentWolf75/Audacity-Chromebook/releases/download/v1.0.0-preview/Audacity-Chromebook-Setup.deb)**

For Intel or AMD Chromebooks with x86-64 Android 9 or newer. This independent experimental port runs as an Android app. The installer uses Linux on the Chromebook. No Windows PC or terminal commands are needed.

### Before installing
If ADB debugging is already enabled, skip to the installation steps. Otherwise, read [Google’s ADB instructions](https://support.google.com/chromebook/answer/9770692) first. **Turning ADB off later requires a factory reset that erases local data.**

In Chromebook Settings, set up **Linux development environment**, then choose **Develop Android apps → Enable ADB debugging**. Restart and confirm. If the option is missing or you’re asked to reset the Chromebook, stop here.

### Install or update
1. Save your work and close Audacity. Download the .deb file above. Stay online while Linux installs the required tools.
2. In Files → Downloads, right-click the .deb and choose **Install with Linux**. If needed, copy it to Linux files first.
3. Open **Install Audacity** in the Chromebook launcher. Select **Install or update** and choose **Allow** if Android asks about USB debugging.
4. Open **Audacity Android Experimental** from the launcher.

Local audio files, playback and recording worked on an Acer Chromebook 315. Download Google Drive files before opening them. Saving and exporting to shared storage are unfinished. The setup helper has passed simulated tests and still needs a Chromebook test.
