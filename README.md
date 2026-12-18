# 3nmWrapX2

**A performance-focused iDream fork for running ARM64 macOS software on iPads with Apple M3 or newer.**

3nmWrapX2 builds on [iDream](https://github.com/JacobSalih/iDream) by Jacob Salih. The goal is to bring compatible Mac apps and 3D games closer to native performance on Apple silicon. The standalone app mode pursues that goal through user-space translation and Metal integration, alongside the full macOS desktop mode inherited from iDream.

> [!NOTE]
> **Work in progress · Active testing.** The project is still under development. Compatibility and performance are being tested, and near-native performance remains a goal.

[Installation](#installation) · [Build from source](#build-from-source) · [Screenshots](#screenshots) · [License and credits](#license-and-credits)

## Two ways to run Mac software

| Mode | How it works | Use it for |
| --- | --- | --- |
| **macOS desktop** | Boots an ARM64 macOS guest using JIT-based CPU emulation. Configure the guest's CPU, memory, display, and virtual disk. | Trying the macOS desktop, testing apps in a full guest environment, and using a portable machine on a USB-C SSD. |
| **Standalone Mac apps · Experimental** | Loads compatible ARM64 executables through user-space ABI and system-call translation, with work on framework and service shims and Metal integration. | Trying individual Mac apps and testing graphics compatibility without booting the desktop. |

Standalone app compatibility varies by title and the macOS frameworks it needs. Importing an `.app` or `.dmg` does not guarantee that the app will launch. Metal support and 3D game performance are still under development.

## Installation

The fork currently provides source code. For a packaged upstream build, download the **iDream** IPA from [iDream Releases](https://github.com/JacobSalih/iDream/releases) or use the [iDream sideloading feed](https://raw.githubusercontent.com/JacobSalih/iDream/main/source.json) in a compatible client. To install **3nmWrapX2** itself, build the fork from source.

### Requirements

- **Minimum chip:** Apple M3. Current development and testing target M3 or newer iPads.
- **JIT for the macOS desktop:** Set up JIT before booting the macOS guest. The app includes a **Setup JIT** screen on supported versions.
- **Storage:** Plan for about **43 GB of free space** for a local installation. Actual space depends on the macOS image and virtual disk.

### First boot

1. Open the app and configure JIT for your device.
2. Open **Install**, choose a macOS image, and select where to keep the virtual machine. The app downloads the required macOS installation files from Apple.
3. When installation finishes, open the machine and boot the macOS desktop.

For a portable setup, choose **Full External SSD** in the installer and select a folder on a USB-C SSD. APFS is recommended because sparse virtual disks allocate physical space as data is written. To reopen an existing machine, use **Open Portable Mac from External Drive…**.

### Try a standalone Mac app

Tap **+** on the home screen and import a compatible ARM64 `.app` bundle or `.dmg` from Files. If an app fails to launch, record the app version, device model, iPadOS version, and relevant log output so the failure can be reproduced.

## Build from source

On a Mac, install **Xcode 27 or later** and **XcodeGen**, and make the prebuilt [Husk](https://github.com/Leviidev/Husk) dependencies available. The scripts use `~/Documents/Coding/Husk` by default. Set the `HUSK` environment variable if your checkout is elsewhere.

Clone the fork, then run the build commands from its root directory.

```bash
git clone https://github.com/SFTXAJ3/3nmWrapX2.git
cd 3nmWrapX2

ios/scripts/fetch_deps.sh
tools/build_ios_restore.sh
make ios-lib
HENGE_IPA_OUT="$PWD/3nmWrapX2.ipa" ios/scripts/package_ipa.sh
```

The resulting IPA needs to be signed for your device. See the [iOS build notes](ios/README.md) for signing profiles and entitlements.

## Repository layout

| Path | Contents |
| --- | --- |
| [`ios/`](ios/) | iOS app, JIT helper, and packaging scripts |
| [`core/`](core/), [`devices/`](devices/), [`host/`](host/) | Emulation engine, guest devices, and host integration |
| [`tl/`](tl/) | Translation-layer code for standalone Mac apps |
| [`tools/`](tools/), [`tests/`](tests/) | Developer utilities and tests |
| [`docs/`](docs/), [`Screenshots/`](Screenshots/) | Project documentation and screenshots |

## Screenshots

These screenshots come from upstream iDream and show the inherited desktop and virtual machine settings.

| macOS desktop | Virtual machine settings |
| --- | --- |
| ![macOS desktop running on iPad](Screenshots/IMG_0939.png) | ![Virtual machine CPU, memory and hardware settings](Screenshots/IMG_0941.png) |

## License and credits

3nmWrapX2 is distributed under the [GNU General Public License v3.0 or later](LICENSE). See the [licensing notes](docs/licensing.md) for component licenses and attribution details.

- [iDream](https://github.com/JacobSalih/iDream) by **Jacob Salih**, the immediate upstream project.
- [Leviidev/Henge](https://github.com/Leviidev/Henge), [BlkDev9/Henge](https://github.com/BlkDev9/Henge), and [iPac](https://github.com/iancheng64-cmd/ipac), the upstream projects credited by iDream.

Preserve the upstream iDream and Henge credits in source documentation and the app's Settings/About screen when redistributing a derivative. Apple macOS images and boot firmware are downloaded during guest installation.
