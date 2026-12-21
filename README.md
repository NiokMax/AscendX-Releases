# AscendX Client

A native desktop launcher for Minecraft Java Edition. Keep separate mod sets and worlds, manage downloads, and preview skins and accessories in the Wardrobe.

## [Download for Windows x64](https://github.com/NiokMax/AscendX-Releases/releases/latest/download/AscendX-Setup.exe)

[Portable launcher](https://github.com/NiokMax/AscendX-Releases/releases/latest/download/AscendX.exe) · [Release notes](https://github.com/NiokMax/AscendX-Releases/releases/latest) · [SHA-256 checksums](https://github.com/NiokMax/AscendX-Releases/releases/latest/download/SHA256SUMS.txt)

**Linux x86-64** — [Debian installer](https://github.com/NiokMax/AscendX-Releases/releases/latest/download/AscendX-Linux-amd64.deb) · [AppImage](https://github.com/NiokMax/AscendX-Releases/releases/latest/download/AscendX-Linux.AppImage) · [Portable archive](https://github.com/NiokMax/AscendX-Releases/releases/latest/download/AscendX-Linux-x86_64.tar.gz). Tested on Ubuntu 26.04 under WSL 2 with X11. Requires glibc 2.43 or newer. The packages require desktop libraries including GTK 3, OpenGL and XKB.

Verify the downloaded file against SHA256SUMS.txt. On Ubuntu, install the Debian package with `sudo apt install ./AscendX-Linux-amd64.deb` to resolve dependencies. For the AppImage, run `chmod +x AscendX-Linux.AppImage` followed by `./AscendX-Linux.AppImage`. For the portable archive, extract into an empty folder and run `./usr/bin/AscendX`.

### Windows installer preview

Version 1.3.0 is in testing. The download links above still point to the public release. In the preview, choose a dedicated installation folder, review the required disk space, select shortcuts and click **Install**. Use **Settings → Updates** for future versions. To remove the preview, use **Windows Settings → Apps → AscendX Client → Uninstall**. Your worlds and settings are kept.

### Get started

1. Use Windows x64 with a graphics driver that supports OpenGL 3.3. Allow space for the selected game, Java runtime, mods and worlds. Requirements vary by Minecraft version.
2. Run the installer for your Windows account or launch the portable executable. The Windows packages are unsigned. If security software reports a threat, stop and report the detection.
3. Use your Microsoft account with a Minecraft Java entitlement for online play. Open **Library → Download Minecraft** in 1.0.4. In 1.2.0, select **Instances → Create Instance**.
4. Choose the Minecraft version and loader. For unmodified Minecraft select Vanilla. Check the available loader builds before adding mods, then return to Home and select **Play**.

The version selector includes releases, snapshots and historical builds. Loader availability depends on the game version. Each instance keeps its own files. Back up worlds before changing versions. Wardrobe previews do not guarantee visibility to other players.

### AscendX 1.2.0

The Windows links above always download the latest public release.

![AscendX Home using a demonstration profile](home.png)

![Compact Wardrobe with wings and player preview](wardrobe.png)

### Updates and troubleshooting

Close Minecraft before updating. AscendX checks at startup by default. Use **Settings → Updates → Check for Updates** and choose **Update Launcher**. On earlier builds choose **Update Now**, then **Update & Restart**. In-app updates use signed metadata and package hashes.

If the window does not open, check the graphics driver and OpenGL support. For a game launch failure, check Java and the mod loader, then use instance repair. For a security alert, record the product, exact detection name, file hash and launcher version. Do not bypass the warning.

### Privacy and support

Instances and account settings are stored locally. Authentication, version checks, downloads, server queries and optional connected services involve network requests to their providers. Review Discord activity preferences before enabling presence. Never post tokens, account databases, private server addresses or complete logs.

[Join the support Discord](https://discord.gg/y8GxJV9YtG) or [report an issue](https://github.com/NiokMax/AscendX-Releases/issues/new) with the launcher version, operating system and steps to reproduce. Remove personal details from screenshots and reports first.

This repository distributes compiled releases and documentation. AscendX is independent of Mojang and Microsoft.
