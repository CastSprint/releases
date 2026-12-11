# Install CastSprint Screen v0.3.5 Preview

Get the assets and SHA-256 checksums from the [v0.3.5 Preview release](https://github.com/CastSprint/releases/releases/tag/screen-v0.3.5). Use the file for your operating system and architecture. [Verify your download](./verify-downloads.md) before opening it.

## macOS receiver

Requires macOS 14 or later on Apple Silicon. Open the DMG, drag **CastSprint** to **Applications**, then launch that copy. This preview uses an ad-hoc app signature and is awaiting Apple notarization. If macOS blocks the verified download, the system may offer an exception for this app under **System Settings → Privacy & Security → Open Anyway**. Use that exception only after verifying the download and if your Mac's policy permits it. [Apple's app security guide](https://support.apple.com/en-us/102445)

- **Wi-Fi mirroring** needs **Local Network** access when macOS asks. You can review it under **System Settings → Privacy & Security → Local Network**.
- **iPhone or iPad over USB** uses a data-capable cable and an unlocked device. Tap **Trust** on the iPhone or iPad when prompted, then select the USB device in CastSprint. This route uses the native macOS receiver and does not require the iOS companion.
- **OBS window or display capture** may ask for **Screen & System Audio Recording** permission for OBS. Grant only the permissions needed for your chosen OBS source.

## Windows receiver

Requires Windows 10 or 11 x64. Run the **Setup EXE** and follow the installer. With the **ZIP**, extract the whole archive and run `castsprint_receiver.exe` from the extracted folder. These preview packages are awaiting Authenticode signing. A reputation warning or a managed-PC policy may affect startup.

For Wi-Fi mirroring, allow the receiver through Windows Defender Firewall on the **Private** profile if Windows prompts. On an existing setup use **Windows Security → Firewall & network protection → Allow an app through firewall**. [Microsoft's firewall guide](https://support.microsoft.com/en-us/windows/security/firewall/risks-of-allowing-apps-through-windows-firewall)

For Android USB, install **Android SDK Platform-Tools** and add its folder to your user `PATH`. Connect the unlocked phone with a data cable, approve USB debugging and run `adb devices`. When the phone appears as `device`, select **Android USB Gaming** in CastSprint. If Windows cannot see the phone, check the cable and the phone manufacturer's USB driver. [Platform-Tools](https://developer.android.com/tools/releases/platform-tools) · [Windows USB drivers](https://developer.android.com/studio/run/oem-usb)

## Linux receiver

Use the x86-64 package. The preview binaries are built on Ubuntu 24.04, which is the tested packaging baseline.

With the **DEB**, open a terminal in the download directory and install the local file:

```sh
sudo apt install ./CastSprint-Screen-v0.3.5-Linux-amd64.deb
```

Launch **CastSprint** from the app menu or run `castsprint_receiver_linux`. With the **TAR.GZ**, extract it and run:

```sh
tar -xzf CastSprint-Screen-v0.3.5-Linux-x86_64.tar.gz
./CastSprint-v0.3.5-Linux-x86_64/bin/castsprint_receiver_linux
```

The DEB resolves its declared system-library dependencies through APT. On a minimal Ubuntu 24.04 system, the standalone archive can use `libasound2t64`, `libxkbcommon-x11-0` for X11, and a working Vulkan Mesa or vendor driver. Use the normal desktop user to run CastSprint. For Android USB, install Android Platform-Tools and make sure your desktop user can see the authorized device with `adb devices`.

## Android sender

Requires Android 10 or later. Open the APK using your browser or file manager. If Android prompts, allow **Install unknown apps** for that app only. After installation, you can turn that allowance off again. This preview uses the same signing certificate as the official v0.3.3 and v0.3.4 APKs. An existing copy installed from a different signing key may produce an Android package conflict. [Android app signing](https://developer.android.com/studio/publish/app-signing)

- **Screen sharing** requires approval in Android's native prompt each time the system asks. Choose a single app or full-screen sharing based on what you want the receiver to see.
- **Camera** is used to scan a pairing QR code. You can paste the receiver's pairing link instead.
- **Audio** may request Android's audio recording permission for supported internal playback capture. Some apps restrict capture of their audio.
- **Notifications** can show the active session and its stop action. The app may request notification access on recent Android versions.
- **USB Gaming** needs a data cable and **Developer options → USB debugging**. Unlock the phone and approve its **Allow USB debugging** prompt for your computer, then select **Android USB Gaming** in the desktop receiver. USB debugging is needed for USB routes only. [Android USB debugging settings](https://developer.android.com/studio/debug/dev-options)

## iPhone and iPad sender

A public **Screen v0.3.5 IPA** and a Screen TestFlight link are pending. For a signed development build on a registered device, install through Xcode with a team that can provision both the app and its Broadcast Extension in the same App Group. iOS or iPadOS 16 and later may require **Settings → Privacy & Security → Developer Mode** for a development install. [Apple's registered-device distribution guide](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices) · [Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

On an installed iOS sender, allow **Local Network** for Wi-Fi pairing and **Camera** only if scanning the QR code. Select the desktop receiver and use **Launch Broadcast Picker → CastSprint Broadcast → Start Broadcast**. You can use iPhone/iPad USB directly on a supported Mac while the iOS companion distribution is pending.

## Pair over Wi-Fi

1. Connect both devices to the same trusted local network. Avoid a guest network that isolates devices.
2. On desktop, select **Wi-Fi (LAN) Mirroring Receiver**. Open the pairing QR code.
3. In the phone app, scan the desktop QR code or paste the complete pairing link where supported. On Android, choose **Wi-Fi (LAN)** and tap **Start mirroring**. On iOS, start the CastSprint broadcast.
4. If discovery fails, check the desktop's LAN access and firewall. The receiver defaults to **TCP 27183** and uses local mDNS for discovery. If you selected another receiver port, use the port shown in the app. Keep these permissions limited to the trusted LAN.
