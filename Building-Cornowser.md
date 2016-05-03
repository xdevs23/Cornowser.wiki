This guide is going to help you building Cornowser.
For best results, please follow the guide properly.

## Prerequisites

We highly recommend using **Linux** to build Cornowser. However, it is not limited to Linux only.
This guide is focused on Linux, not on Windows or Mac OS X.
It is possible that most steps work on Mac OS X as well.

##### Requirements
```
Gradle (Please use Android Studio)
```

We recommend using a Debian based linux distribution.

For best experience, we recommend you to use an alias for adb or symlinking it as a system binary.
This step is optional and only necessary for using our automatic debug scripts.

###### Symlinking as system binary (system-wide)

Use following command in your terminal:
```
sudo ln -s ANDROID_SDK_PATH/platform-tools/adb /usr/bin/adb
```

Instead of `ANDROID_SDK_PATH` use your own Android SDK path.

###### Creating an alias (for current user)

Use following command in your terminal:
```
echo "alias adb=\"ANDROID_SDK_PATH/platform-tools/adb\"">>~/.bashrc
```
This will add an alias for adb to your `.bashrc` file.

Make sure to import the alias by using following command:
```
source ~/.bashrc
```
This step is automatically made when starting a new terminal session.

## Downloading the source

Downloading the source is one of the easiest steps.
You have two ways:

###### Downloading using git

For this way you need the git tool to be installed.

On Debian based systems use the following command:

```
sudo apt-get install git
```

Now change the directory where you want to download the source to.
Git will create a new directory for the source, hence you don't need to create a directory yourself.

Use the following command to download the source:
```
git clone https://github.com/xdevs23/Cornowser.git
```
Now the source code is stored inside the `Cornowser/` directory.


##### Downloading as a ZIP

You can also download the source code as a zip, which does not require the git tool.

Download it [here](https://github.com/xdevs23/Cornowser/archive/master.zip).

If you want to download a specific version of Cornowser, download the source code from [here](https://github.com/xdevs23/Cornowser/releases).

## Preparing to build

To build Cornowser you shall have a private keystore. Please create one using e. g. Android Studio and save it as privatekey.jks in the root of the Cornowser project directory.
Make sure that you don't loose your private key.

## Building

To build Cornowser with just one command, change the directory to the project directory root of Cornowser and execute following command:

```
source buildReleaseApp.sh
```

If you want to debug the app, connect your device to your machine or start the emulator. Make sure to enable **USB debugging** in _Settings -> Developer options -> USB debugging_. If you can't find developer options on your device, tap 7 times on _Build number_ in _Settings -> About phone_.
Now use this command:
```
source debugapp.sh
```
It will build, install and open Cornowser and start logcat capture for Cornowser.

## Publishing OTA updates

If you want to publish OTA updates for your own Cornowser distribution, change the URLs to your repository in `app/src/main/java/io/xdevs23/cornowser/browser/updater/UpdaterStorage.java`. You usually only need to change the variable `URL_RAW_CB_GITHUB_REPO` by changing the github username.

Then change version info in `app/build.gradle` and build using the following command:

```
source prepareupdate.sh <version name> <version code> <release type>
```
Version name is e. g. 1.0.7.7<br />
Version code is the date of release including release type e. g. 2016050230 for a beta release on 2nd of May 2016. See the comments in `app/build.gradle` for more information.



***

# **Cornowser distributions MUST be released as OPEN SOURCE PROJECTS and MUST CONTAIN CLEAR AND PROPER CREDITS TO US AND OUR DEVELOPMENT.**

***