<div align="center">

<img src="images/logo.png" width="96" alt="Glimit logo">

# Glimit

**Copy here, paste there.**<br>
A free universal clipboard for Windows, Mac, Linux, Android and iPhone. End-to-end encrypted.

[![Latest version](https://img.shields.io/github/v/release/KaramHittini/glimit-releases?label=latest%20version&color=FDA481&labelColor=1D1E21)](https://github.com/KaramHittini/glimit-releases/releases/latest)

**[Download](#download)** · [Website](https://glimit.xyz) · [Guide](https://glimit.xyz/guide) · [Support](https://glimit.xyz/support)

<img src="images/hero.png" width="100%" alt="Glimit on a computer showing a photographed note and the text read from it, beside Glimit on a phone listing clips that arrived from other devices">

</div>

Everything you copy on one device is ready to paste on every other device you own: text, pictures with the words in them, and files up to 64 MB. If a device is offline, what you copied reaches it when it's back online.

## Download

Choose your device. These links always get the newest version.

| Device | Download | Good to know |
| --- | --- | --- |
| **Windows** 10 and 11 | [**Glimit-Setup.exe**](https://github.com/KaramHittini/glimit-releases/releases/latest/download/Glimit-Setup.exe) | Updates itself. |
| **Mac** with macOS 11 or later | [**Glimit.dmg**](https://github.com/KaramHittini/glimit-releases/releases/latest/download/Glimit.dmg) | For Apple silicon and Intel Macs. Updates itself. The first time, right-click Glimit and choose **Open**. |
| **Android** 7 or later | [**Glimit.apk**](https://github.com/KaramHittini/glimit-releases/releases/latest/download/Glimit.apk) | Tells you when an update is ready. |
| **Linux** (x86_64) | [**Glimit.AppImage**](https://github.com/KaramHittini/glimit-releases/releases/latest/download/Glimit.AppImage)<br>or [Glimit.deb](https://github.com/KaramHittini/glimit-releases/releases/latest/download/Glimit.deb) | Easiest: the one-line install below. The AppImage updates itself; the .deb doesn't. |
| **iPhone and iPad** | [**Open the web app**](https://glimit.xyz/app) | Works in Safari and installs to your Home Screen. No App Store needed. |

**Linux in one line.** Paste this in a terminal. It installs Glimit, adds it to your app launcher and keeps it up to date. It works on Ubuntu, Debian, Fedora, Arch and most others, and asks before installing anything that's missing.

```sh
curl -fsSL https://glimit.xyz/install.sh | sh
```

Looking for an older version? See [all releases](https://github.com/KaramHittini/glimit-releases/releases).

## Get started

1. **Install Glimit on two devices**, for example your computer and your phone.
2. **Sign in on the first one.** No account yet? Create one in the app, or [on the website](https://glimit.xyz/login?mode=create).
3. **Add the second one.** It shows a QR code: scan it with Glimit on the first device and tap **Approve**. No password needed. Or sign in there with your password, then type the 6-digit code it shows into Glimit on the first device.
4. **Copy on one, paste on the other.** That's it.

## What you can copy

### Text, the moment you copy it

Addresses, codes, links, whole paragraphs. Formatted text keeps its formatting in apps that support it.

<img src="images/desk-text.png" width="100%" alt="Glimit on Windows showing a message that just arrived from a Pixel 9">

### Pictures, and the words in them

Take a photo of a note on your phone, then paste the picture or just its text on your computer. The words are read on the device that copied the picture.

<img src="images/desk-image.png" width="100%" alt="Glimit on Windows showing a photographed note with its recognised text">

### Files up to 64 MB

Copy a file on one computer and it waits in **Downloads/Glimit** on the other. Phones list incoming files and save the ones you choose.

<img src="images/desk-files.png" width="100%" alt="Glimit on Windows listing files that arrived from another computer">

### Your clipboard remembers

Glimit keeps your recent clips from every device: 50 by default, up to 200 in Settings. On Windows, press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>Shift</kbd>+<kbd>V</kbd> to see them, pick one, and press <kbd>Enter</kbd> to paste it into the app you were using.

### On your phone too

<p align="center">
  <img src="images/phone-clips.webp" width="260" alt="Glimit on a phone: the Clips tab, with a text note, a photographed shopping list and a link">
  &nbsp;&nbsp;
  <img src="images/phone-usage.webp" width="260" alt="Glimit on a phone: the Usage tab, with clips and data sent in the last 30 days by device and by kind">
</p>

## Private by design

- **End-to-end encrypted.** Clips are locked on your device before they leave it. Glimit's server only passes them on and can't read them.
- **Deleted within a day.** Every clip is removed from the server within 24 hours, delivered or not.
- **Never from password managers.** Anything an app marks as sensitive stays where you copied it.
- **Your own list of apps to skip.** Add any app, and nothing copied in it ever leaves the device.

More in the [privacy policy](https://glimit.xyz/privacy).

## Trouble installing?

<details>
<summary><b>Windows says it “protected your PC”</b></summary>

1. Click **More info** in that window.
2. Then click **Run anyway**.

Glimit isn't signed with a paid certificate yet, so Windows warns about it until enough people have run it.

</details>

<details>
<summary><b>Mac says it can't verify Glimit</b></summary>

1. Drag Glimit to **Applications**.
2. Right-click (or Control-click) it and choose **Open**, then **Open** again.
3. If macOS still refuses, open **System Settings → Privacy & Security** and click **Open Anyway**.

Glimit isn't signed with a paid Apple certificate, so macOS asks once. Pasting for you needs the Accessibility permission (**System Settings → Privacy & Security → Accessibility**).

</details>

<details>
<summary><b>Android won't install the app</b></summary>

The first time, Android asks you to allow installs from the browser you downloaded with. Tap **Settings**, turn on **Allow from this source**, go back, and tap **Install**.

</details>

<details>
<summary><b>Glimit won't start on Linux</b></summary>

1. Run `curl -fsSL https://glimit.xyz/install.sh | sh` again. It finds what's missing and offers to install it.
2. Downloaded the AppImage yourself? Run `chmod +x Glimit.AppImage && ./Glimit.AppImage`. If it complains about FUSE, install it: `sudo apt install libfuse2t64` (Ubuntu 24.04 and later; `libfuse2` before), `fuse-libs` on Fedora, `fuse2` on Arch.
3. On Wayland, the first auto-paste asks for permission, and the keyboard shortcut may need the `Glimit --show` command bound to a key in your desktop settings.

On Debian or Ubuntu you can use the .deb instead: `sudo apt install ./Glimit.deb`. It doesn't update itself.

</details>

<details>
<summary><b>Installing on iPhone or iPad</b></summary>

1. Open **[glimit.xyz/app](https://glimit.xyz/app)** in Safari.
2. Tap **Share**, then **Add to Home Screen**.
3. Open Glimit from your Home Screen and sign in.
4. Approve it from Glimit on your computer or phone by entering the code it shows.

It syncs while it's open: iOS doesn't let a web app keep running in the background.

</details>

<details>
<summary><b>Check that your download is genuine</b></summary>

Every release lists the SHA-256 checksum of each file in [SHA256SUMS.txt](https://github.com/KaramHittini/glimit-releases/releases/latest/download/SHA256SUMS.txt). Work out your file's checksum and compare it with the matching line:

- **Windows** (Command Prompt): `certutil -hashfile Glimit-Setup.exe SHA256`
- **Mac:** `shasum -a 256 Glimit.dmg`
- **Linux:** `sha256sum Glimit.AppImage`

</details>

## Help

- **[Guide](https://glimit.xyz/guide):** how to use Glimit
- **[Support](https://glimit.xyz/support):** questions and problems
- [Privacy policy](https://glimit.xyz/privacy) · [Terms of use](https://glimit.xyz/terms) · [Delete your account](https://glimit.xyz/delete-account)

<sub>This repository only holds Glimit's downloads. The source code is private.</sub>
