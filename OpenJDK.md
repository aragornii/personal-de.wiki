OpenJDK is a free and open-source implementation of the Java Platform, Standard Edition.

**Official website:** https://openjdk.org/  
**Official download website:** https://jdk.java.net/ 

**Needed to:** install Android SDK without installing Android Studio.  
**Applies to version:** OpenJDK JDK 18.0.1.1

***

# Install
## Windows
1. Download Windows/x64 build (zip file) from https://jdk.java.net/18/.
2. Unzip the downloaded file in your preferred folder (e.g. `D:\OpenJDK\`).
3. In the Windows taskbar search for 'Advanced system settings' and click on 'Environment variables'.
4. Create a new system variable named `JAVA_HOME` pointing to `D:\OpenJDK\jdk-18.0.1.1`.
5. Edit the existing 'Path' system variable adding `%JAVA_HOME%` and `D:\OpenJDK\jdk-18.0.1.1\bin`.

Open an elevated PowerShell and check if the `JAVA_HOME` system variable is properly set by running `echo $env:JAVA_HOME`; you must get the following output:
```
D:\OpenJDK\jdk-18.0.1.1
```
Also, run `java --version` to verify if OpenJDK is successfully installed; you must get the following output:
```
openjdk 18.0.1.1 2022-04-22  
OpenJDK Runtime Environment (build 18.0.1.1+2-6)
OpenJDK 64-Bit Server VM (build 18.0.1.1+2-6, mixed mode, sharing)
```
# Uninstall
## Windows
1. Delete the `jdk-18.0.1.1` in `D:\OpenJDK\`.
2. Remove the `%JAVA_HOME%` and `D:\OpenJDK\jdk-18.0.1.1\bin in the 'Path' existing system variable.
3. Remove the `JAVA_HOME` system variable.

Open an elevated PowerShell and confirm OpenJDK is uninstalled by running `java --version`; you must get the following error message:
```
java : The term 'java' is not recognized as the name of a cmdlet, function, script file, or operable program. Check
the spelling of the name, or if a path was included, verify that the path is correct and try again.
```
# Update
## Windows
Follow the steps in the [uninstall section](#uninstall) to uninstall Open JDK and install a newer version following the steps in the [install section](#install).