# TrebleDroid AOSP GSI

## Build
To get started with building AOSP GSI, you'll need to get familiar with [Git and Repo](https://source.android.com/source/using-repo.html) as well as [How to build a GSI](https://github.com/phhusson/treble_experimentations/wiki/How-to-build-a-GSI%3F).
- Create a new working directory for your AOSP build and navigate to it:
    ```
    mkdir aosp; cd aosp
    ```
- Clone this repo:
    ```
    git clone https://github.com/ponces/treble_aosp -b android-16.0
    ```
- Finally, start the build script:
    ```
    bash treble_aosp/build.sh
    ```

## Issues

[Open issue](https://github.com/ponces/treble_aosp/issues/new/choose)

## Troubleshooting 
Mobile data not working? Check your APN proxy settings

If mobile data or internet access isn't working after installing the Android 16 GSI, check your Access Point Name (APN) configuration.

Observed fix:

- Open Settings → Network & Internet → SIMs → Access Point Names.
- Inspect the active APN for an unexpected proxy configuration.
- On my device, I cleared the proxy settings and saved the APN.
- Full internet access was restored afterward.

**Test environment:**
- Device: TECNO Spark 20 (KJ5)
- ROM: Android 16 AOSP GSI
- Connection: Mobile data (APN proxy cleared)
- Network state: fully active

Note: This is a device-specific observation, not a guaranteed fix for every carrier or device.

Note: This is a device-specific observation, not a guaranteed fix for every carrier or device. Check with your carrier before changing required APN settings.

## Credits
These people have helped this project in some way or another, so they should be the ones who receive all the credit:
- [phhusson](https://github.com/phhusson)
- [AndyYan](https://github.com/AndyCGYan)
- [eremitein](https://github.com/eremitein)
- [kdrag0n](https://github.com/kdrag0n)
- [Peter Cai](https://github.com/PeterCxy)
- [haridhayal11](https://github.com/haridhayal11)
- [sooti](https://github.com/sooti)
- [Iceows](https://github.com/Iceows)
- [ChonDoit](https://github.com/ChonDoit)
