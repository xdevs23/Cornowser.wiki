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