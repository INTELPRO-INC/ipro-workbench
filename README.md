# IPRO Workbench

The development environment for INTELPRO IPRO7, IPRO7AI and IPRO6S, built on Eclipse Theia. One desktop
app sets up the SDK and tools, creates and builds applications, flashes the board and shows its serial
console.

| System | 0.4.1 (Preview) |
|---|---|
| macOS, Apple silicon, macOS 12 or later | [`IPRO-Workbench-0.4.1-mac-arm64.dmg`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.4.1/IPRO-Workbench-0.4.1-mac-arm64.dmg) (221 MB) |
| Windows 11, x64 | [`IPRO-Workbench-0.4.1-win-x64.7z`](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.4.1/IPRO-Workbench-0.4.1-win-x64.7z) (177 MB, the installer in a 7z) |
| Linux | not available yet |

Operation manual V1.4, written for 0.4.0: [English](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.4.1/IPRO-Workbench-Operation-Manual-V1.4-en.pdf) (93 pages, 14.1 MB) · [Traditional Chinese](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.4.1/IPRO-Workbench-Operation-Manual-V1.4-zh-TW.pdf) (88 pages, 14.3 MB). The notebook and Colab support added in 0.4.1 is described in the [release notes](https://github.com/INTELPRO-INC/ipro-workbench/releases/tag/v0.4.1).

0.4.1 is a preview: the installers are not signed by Apple or Microsoft, so the first start needs one
extra step (below).

## What it does

- **Setup**: checks the IPRO SDK, RISC-V toolchain, CMake / Ninja / Python, IntelProCube and OpenOCD, and
  installs what is missing from INTELPRO's GitHub releases with one button.
- **Applications**: lists the SDK's applications and their configurations (`defconfig_*`), creates new
  ones from templates, and builds, flashes and monitors with one command. Boards are flashed through the IPRO
  Debug Probe, or over their own USB (boot2's USB downloader).
- **Flash**: a Flash Tool that writes, reads and erases ranges of the flash, and whole-flash backup and
  restore of a board.
- **OTA**: makes the OTA package of an IPRO7 or IPRO6 application and sends it to the board over its console UART.
- **Board tools**: serial monitor with filter, timestamps, log and plotter; a sensor dashboard laid out by
  the application's `dashboard.yaml`; Kconfig settings editor; pin
  configurator; partition table; memory map and size budget; crash decoding; register reference.
- **Tests and measurement**: runs the SDK's on-board tests, flashes AI models, BLE DTM RF tests, Wi-Fi
  scan and iperf, power measurement with a Nordic PPK2, 802.15.4 packet capture into Wireshark, and a
  low-power page for IPRO6 applications (sleep statistics, automatic PDS, a timed sleep, DTIM).
- **Notebooks**: Jupyter notebooks run on Google Colab from inside the IDE (Select Kernel → Colab), for
  example the IPRO7AI Voice Training Kit.
- **AI**: an MCP server, so AI coding assistants can build, flash and read test results through the IDE.

## Install on macOS

1. Download the DMG and check it. In Terminal:

   ```bash
   curl -LO https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.4.1/IPRO-Workbench-0.4.1-mac-arm64.dmg
   shasum -a 256 IPRO-Workbench-0.4.1-mac-arm64.dmg
   ```

   You should see `ef1af2220c82f8fe21d5399e02dc629c111817520234c35c0843ee83f04a9ace`.

2. Copy the app to Applications and start it. If an older version is in Applications, quit it first; the
   `rm` line removes it so no file of the old version stays behind:

   ```bash
   rm -rf "/Applications/IPRO Workbench.app"
   hdiutil attach IPRO-Workbench-0.4.1-mac-arm64.dmg
   cp -R "/Volumes/IPRO Workbench 0.4.1-arm64/IPRO Workbench.app" /Applications/
   hdiutil detach "/Volumes/IPRO Workbench 0.4.1-arm64"
   open "/Applications/IPRO Workbench.app"
   ```

   You should see the IPRO Workbench window with **IPRO Home** in the middle and the IPRO side bar
   (**Applications**, **Board**, **Environment**) on the left.

If you downloaded the DMG with a browser and dragged the app to Applications instead, macOS says it cannot
check the app the first time. Open **System Settings → Privacy & Security**, find IPRO Workbench and click
**Open Anyway**, or run `xattr -dr com.apple.quarantine "/Applications/IPRO Workbench.app"` once.

## Install on Windows

1. Download the 7z, check it and unpack the installer. The installer comes in a 7z because browsers and
   mail filters often block a bare `.exe`. In PowerShell, in the download folder:

   ```powershell
   (Get-FileHash .\IPRO-Workbench-0.4.1-win-x64.7z -Algorithm SHA256).Hash
   tar -xf .\IPRO-Workbench-0.4.1-win-x64.7z
   (Get-FileHash .\IPRO-Workbench-0.4.1-win-x64.exe -Algorithm SHA256).Hash
   ```

   You should see `50A806AD48EF9B26B83588B0F8C997BDA17E357FB81C7EDB30033D7AA182F0CE` for the 7z, then
   `FA87563371DD8399B479BBE5A77D4C94849D6F6AA3DB9162C417F33823BCEA9C` for the installer it holds.
   (`tar` is built into Windows 10 and 11; 7-Zip unpacks it too.)

2. Run `IPRO-Workbench-0.4.1-win-x64.exe`. When Windows SmartScreen says "Windows protected your PC",
   click **More info**, then **Run anyway**. Pick the folder and finish the installer. An installed
   IPRO Workbench is replaced, even when you pick another folder.
3. Start **IPRO Workbench** from the Start menu.

   You should see the IPRO Workbench window with **IPRO Home** in the middle and the IPRO side bar on the
   left.

To install without the wizard, run `.\IPRO-Workbench-0.4.1-win-x64.exe /S /D=C:\IPRO\Workbench`.

## First run

1. **Set up the tools.** When something is missing, the banner at the top of IPRO Home says
   **Finish the setup**. Click **Fix Environment**.

   You should see the **IPRO Setup** output download and install each tool into `IPRO/tools` in your
   home folder. When it is done, every row of the **Environment** view has a green check. A toolchain or
   IntelProCube you already have can be used instead: click **Use one already on this computer…** on its
   row.
2. **Open the SDK.** On IPRO Home, click **Open SDK…** and choose an IPRO SDK folder, or click
   **Install SDK from GitHub…**.

   You should see the SDK's applications in the **Applications** view, grouped by category.
3. **Connect the board.** Plug the IPRO Debug Probe into the computer and the board.

   You should see the probe and its UART and CCI ports in the **Board** view.
4. **Build, flash and monitor.** Select `ipro_unit_test` in **Applications** and click
   **Build, Flash and Monitor** (⌘⌥R on macOS, Ctrl+Alt+R on Windows).

   You should see the build in the **IPRO Build** output, ending with the flash and RAM usage,
   `[All Success]` in **IPRO Flash**, and `ALL TESTS PASSED` in the **IPRO Monitor** terminal.

The interface follows the system language (English, Traditional Chinese, Simplified Chinese or
Japanese). To change it, open the
command palette (⇧⌘P / Ctrl+Shift+P) and run **Configure Display Language**.

## Known limitations in 0.4.1

- Not signed by Apple (not notarized) or Microsoft; see the install steps for the first start.
- JTAG debugging is not ready yet.
- Automatic updates are off (`updates.checkForUpdates`); install new versions from this page.
- IPRO6 boards print no partition table at boot, so it is not compared with the board's. They print the
  build stamp the board view uses from IPRO SDK V2.3.0 on.
- IPRO6 OTA and the Low Power page are made for IPRO SDK V2.3.1: it has `ipro6_demo`'s
  `defconfig_ipro6_lpwifi_ota` and reports a timed sleep's wake-up reason as RTC. The operation manual
  says what to do with V2.3.0.
- 802.15.4 packet capture and dictionary logging need IPRO SDK V2.4.1 or later.
- Colab needs a Google account and an internet connection; GPU runtimes use Colab compute units. Remove
  the server when you are done (**Colab: Remove Server**).
- On Windows, build the IPRO SDK with the RISC-V toolchain 14.2.1 (what **Fix Environment** installs);
  13.1.1 cannot link the SDK's prebuilt libraries.
- Wi-Fi Throughput (iperf): the board's network name and password cannot contain spaces, and the board
  echoes the password in the monitor. When the board sends to a Windows PC, the firewall must allow
  incoming TCP port 5001.

## Updates

Each version is a release of this repository. The release also carries the bare Windows `.exe`, `latest-mac.yml`,
`latest.yml` and the blockmap files that the built-in updater reads; you do not need to download them.

## License

IPRO Workbench © 2026 INTELPRO. It is built on [Eclipse Theia](https://github.com/eclipse-theia/theia)
(EPL-2.0 OR GPL-2.0-only WITH Classpath-exception-2.0) and Electron (MIT); the Electron and Chromium
license texts are inside the app. The bundled VS Code plugins from Open VSX keep their own licenses, in the
app's `plugins` folder.

## 繁體中文

IPRO Workbench 是 INTELPRO IPRO7、IPRO7AI、IPRO6S 的開發環境，以 Eclipse Theia 為基礎：補齊 SDK 與工具、
建立與建置應用程式、燒錄開發板、看序列埠輸出，都在同一個桌面程式裡。0.4.1 是預覽版，提供 macOS（Apple
silicon，macOS 12 以上）與 Windows 11 x64；Linux 版尚未提供。

安裝時照上面各系統的步驟：下載、核對 SHA-256、安裝。Windows 版的安裝檔包在 `.7z` 裡（瀏覽器與郵件常擋直接下載的 `.exe`），先用 PowerShell 的 `tar -xf` 或 7-Zip 解開再執行。安裝檔沒有 Apple 或 Microsoft 簽章：macOS 用瀏覽器下載時，
第一次開啟要到「系統設定 → 隱私權與安全性」按「仍要打開」；Windows 的 SmartScreen 按「其他資訊 → 仍要執行」。
第一次使用：按首頁的「補齊環境」安裝工具，「開啟 SDK…」或「從 GitHub 安裝 SDK…」，接上除錯探棒與開發板，
選 `ipro_unit_test` 按「建置、燒錄並監看」。介面跟著系統語言（英文、繁體中文、簡體中文、日文），系統是繁體中文時就是繁體中文介面。每項功能的逐步操作見[操作手冊](https://github.com/INTELPRO-INC/ipro-workbench/releases/download/v0.4.1/IPRO-Workbench-Operation-Manual-V1.4-zh-TW.pdf)（PDF）。0.4.1 起內建 Jupyter 筆記本與 Google Colab：開啟 `.ipynb`，「選取核心 → Colab」即可在 Colab 上執行，例如 IPRO7AI 語音訓練套件。

## Related

[IPRO SDK](https://github.com/INTELPRO-INC/IPRO-SDK) · [Documentation](https://intelpro-inc.github.io/ipro-sdk-docs/) ·
Tools: [ipro-toolchain](https://github.com/INTELPRO-INC/ipro-toolchain), [ipro-cube](https://github.com/INTELPRO-INC/ipro-cube),
[ipro-build-tools](https://github.com/INTELPRO-INC/ipro-build-tools), [ipro-openocd](https://github.com/INTELPRO-INC/ipro-openocd)
