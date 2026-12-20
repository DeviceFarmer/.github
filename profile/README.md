# DeviceFarmer

DeviceFarmer develops open-source tools for running and remotely controlling device labs. It continues the work of the [OpenSTF](https://github.com/openstf) project.

## Projects

### STF

- **[stf](https://github.com/DeviceFarmer/stf)**: Smartphone Test Farm, a web application for controlling and managing Android devices remotely from your browser.
- **[stc](https://github.com/DeviceFarmer/stc)**: a command-line client for STF: token sign-in and remote ADB through the STF ADB gateway. Install with `brew install devicefarmer/tap/stc`.
- **[stf-device-db](https://github.com/DeviceFarmer/stf-device-db)**: an open-data database of smartphones, tablets and wearables used by STF.

### Android device-side tools

- **[minicap](https://github.com/DeviceFarmer/minicap)**: streams real-time screen capture data out of Android devices.
- **[minitouch](https://github.com/DeviceFarmer/minitouch)**: a minimal multitouch event producer for Android.
- **[minirev](https://github.com/DeviceFarmer/minirev)**: minimal reverse port forwarding for Android.
- **[STFService.apk](https://github.com/DeviceFarmer/STFService.apk)**: an Android service that monitors and performs various actions on the device; meant for test devices, not personal ones.

### Node.js libraries

- **[adbkit](https://github.com/DeviceFarmer/adbkit)**: a pure Node.js client for the Android Debug Bridge.
- **[adbkit-logcat](https://github.com/DeviceFarmer/adbkit-logcat)**: a Node.js interface for working with Android's logcat output.
- **[adbkit-monkey](https://github.com/DeviceFarmer/adbkit-monkey)**: a Node.js interface to the Android monkey tool.
- **[adbkit-apkreader](https://github.com/DeviceFarmer/adbkit-apkreader)**: extracts information from APK files.

### Docker

- **[docker-adb](https://github.com/DeviceFarmer/docker-adb)**: a Docker image for the Android Debug Bridge, with platform tools such as `adb` and `fastboot`.

Documentation and news: [devicefarmer.github.io](https://devicefarmer.github.io).

## Security

Please report vulnerabilities privately through GitHub's Private Vulnerability Reporting in the affected repository. See the [security policy](https://github.com/DeviceFarmer/.github/blob/master/SECURITY.md).

## Support

DeviceFarmer projects are maintained in my spare time. If you find them useful and want to support ongoing maintenance, you can do so via [GitHub Sponsors](https://github.com/sponsors/koral--).
