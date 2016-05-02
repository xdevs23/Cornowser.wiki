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

```

## Preparing to build

To build Cornowser you shall have a private keystore. Please create one using e. g. Android Studio and save it as privatekey.jks in the root of the Cornowser project directory.
Make sure that you don't loose your private key.

