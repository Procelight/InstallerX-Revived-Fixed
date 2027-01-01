# InstallerX Revived Pro

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Latest Release](https://img.shields.io/github/v/release/Procelight/InstallerX-Revived-Fixed?label=Release)](https://github.com/Procelight/InstallerX-Revived-Fixed/releases/latest)
[![Platform](https://img.shields.io/badge/Android-17-3DDC84?logo=android&logoColor=white)](#supported-environment)
[![Root](https://img.shields.io/badge/KernelSU%20Next-Module-orange)](#installation-kernelsu-next-module)
[![Telegram](https://img.shields.io/badge/Telegram-t.me%2Ftechprocelight-2CA5E0?logo=telegram&logoColor=white)](https://t.me/techprocelight)

> A reimagined, premium Android package installer with Material 3 Expressive design and frosted-glass blur.

**InstallerX Revived Pro** is a dedicated fork of [InstallerX Revived](https://github.com/wxxsfxyzm/InstallerX-Revived) (originally [InstallerX](https://github.com/iamr0s/InstallerX) by `iamr0s`), maintained by **Procelight**.

Built to replace limited stock or OEM package installers, the Pro edition delivers a completely different visual feel, deep frosted blur integration, a redesigned Home experience, and a seamless system-level installation workflow via **KernelSU Next**.

## What’s New in Pro

- **Material 3 Expressive UI:** A refreshed, cohesive visual language with a floating bottom bar and a redesigned Home screen featuring **Profiles** and **History**.
- **Frosted Blur Integration:** Floating frosted-glass install popup for a clean, modern, premium feel.
- **Confirm Install Fix:** Resolved the confirmation prompt issue for smoother, reliable installs.
- **Files by Google Fix:** Fixed direct APK installation from Files by Google (credits to `igorcv88`).
- **Clear Action Labels:** Explicitly indicates whether an action is a fresh **Install** or an **Update**.
- **New Identity:** Updated **PL** icon and branding.

## Core Highlights

- **Package formats:** APK, APKS, APKM, XAPK, APK files inside ZIP archives, and batch APK installation.
- **Install flows:** Floating dialog installation, background notification installation, automatic installation, and silent installation when privileges allow.
- **Authorizers:**
  - **Root (Recommended):** Full privileged operations via KernelSU Next.
  - **Shizuku:** Shell or root capabilities depending on activation method.
  - **Dhizuku:** DevicePolicyManager-based operations such as default installer locking and app installation.
  - **None:** System-limited, with silent install support when running as the system package installer.
- **Profiles & History:** Configure install mode, authorizer override, installer/requester metadata, target user, DexOpt, auto-delete behavior, split selection, blacklist policies, and signature gates.
- **Safety controls:** Package-name and SharedUID blacklists, signature mismatch and unknown-signature policy gates, permission previews with update diffs, install flags, and ABI architecture warnings.

## Supported Environment

- **Android:** Android 17
- **Root / Install Method:** Flashable **KernelSU Next** module

## Installation (KernelSU Next Module)

> ⚠️ **Warning:** This module replaces your system package installer. Flash at your own risk.

1. **Back up** your important data.
2. **Coming from another InstallerX module?** Remove the existing module and **reboot** before flashing this one.
3. Flash the **InstallerX Revived Pro** `.zip` in **KernelSU Next**.
4. **Reboot** your device.
5. Open the app, set **Authorizer** to **Root**, and grant root access.

> ℹ️ **Note on Files by Google:** When installing directly from Files by Google, the progress bar shown is Files' built-in bar. Use **"Open with"** to launch InstallerX's full frosted-glass install screen.

## Downloads & Community

- **Releases:** [GitHub Releases](https://github.com/Procelight/InstallerX-Revived-Fixed/releases/latest)
- **Telegram Channel:** [t.me/techprocelight](https://t.me/techprocelight)
- **Upstream Documentation:** [InstallerX Revived Docs](https://wxxsfxyzm.github.io/InstallerX-Revived-Website/)

## Building

InstallerX Revived Pro is an Android Gradle project.

### Prerequisites

- **JDK 25** with `JAVA_HOME` configured correctly.
- Android SDK / Android Studio with the required platform and build tools installed.
- GitHub Packages credentials for the snapshot `miuix` dependency.

### GitHub Packages Authentication

Add your GitHub username and a classic personal access token with the `read:packages` scope to your global Gradle properties file (`~/.gradle/gradle.properties` on Linux/macOS or `%USERPROFILE%\.gradle\gradle.properties` on Windows):

```properties
gpr.user=YOUR_GITHUB_USERNAME
gpr.key=YOUR_PERSONAL_ACCESS_TOKEN
