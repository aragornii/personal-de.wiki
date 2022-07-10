In this page we will go through the installation of the Android SDK using the Android Command Line Tools, without having to install Android Studio.

**Official website:** https://developer.android.com/studio  

**Needed to:** xxx.  
**Applies to version:** commandlinetools-win-8512546_latest.zip

***

# Install
## Windows
1. Download the SDK tools package for Windows `commandlinetools-win-8512546_latest.zip` from https://developer.android.com/studio.
2. Create in your preferred folder/drive (e.g. `D:\`) the following folders (`D:\Android\cmdline-tools\latest\`).
3. Unzip the folders `bin` and `lib` and the files `NOTICE.txt` and `source.properties`, of the downloaded file, into the `D:\Android\cmdline-tools\latest\` folder created in the previous step.
4. Create a new system variable named `ANDROID_SDK_ROOT` pointing to `D:\Android\cmdline-tools\latest`.
4. Create a new system variable named `ANDROID_HOME` pointing to `D:\Android`.
5. Edit the existing 'Path' system variable adding `%ANDROID_SDK_ROOT%`, `%ANDROID_HOME%` and `D:\Android\cmdline-tools\latest\bin`.

Open an elevated PowerShell and check if the `ANDROID_SDK_ROOT` system variable are properly set by running `echo $env:ANDROID_SDK_ROOT`; you must get the following output:
```
D:\Android\cmdline-tools\latest
```
Check if the `ANDROID_HOME` system variable is properly set by running `echo $env:ANDROID_HOME`; you must get the following output:
```
D:\Android
```
Also, run `sdkmanager --version` to verify if the Android Command Line Tools are successfully installed; you must get the following output:
```
7.0
```
You can run `sdkmanager --list` to list all the packages that can be installed.  

7. Run `sdkmanager “platforms;android-33” “platform-tools” “build-tools;33.0.0”` to install the basic packages needed to operate.

At this point, if you run `sdkmanager --list_installed` in an elevated PowerShell you must get the following output:
```
Installed packages:=====================] 100% Fetch remote repository...
  Path                 | Version | Description                | Location
  -------              | ------- | -------                    | -------
  build-tools;33.0.0   | 33.0.0  | Android SDK Build-Tools 33 | build-tools\33.0.0
  platform-tools       | 33.0.2  | Android SDK Platform-Tools | platform-tools
  platforms;android-33 | 1       | Android SDK Platform 33    | platforms\android-33
```

8. Run `sdkmanager --install "system-images;android-33;google_apis;x86_64"` to install the selected Android system image (the download is approximately 4GB and it could take a few minutes depending on the internet connection speed).
9. Edit the existing 'Path' system variable adding `D:\Android\emulator`.

Check that the emulator is properly installed by running `emulator --version` in an elevated PowerShell; you must get the following output:
```
INFO    | Android emulator version 31.2.10.0 (build_id 8420304) (CL:N/A)
```