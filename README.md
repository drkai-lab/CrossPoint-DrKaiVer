# CrossPoint Reader — CrossPoint-DrKaiVer

**English** | [日本語](#日本語)

This is my fork of [CrossPoint Reader](https://github.com/crosspoint-reader/crosspoint-reader), tuned for reading Japanese, Chinese, and Korean books on the Xteink X3 and X4. It does not run on the X4Pro, so please don't flash it there.

Upstream CrossPoint had no Japanese or Chinese UI at all, and the font situation on the device was rough: book text could be made to work with an SD-card font, but small UI text like file names and book titles fell back to a built-in font with no CJK glyphs and showed up as ◆?. This fork is my attempt to fix that properly and keep only what I actually use.

The UI speaks five languages — Japanese, English, Simplified Chinese, Traditional Chinese, and Indonesian — and everything else was removed to save flash. The main font is Noto Sans JP, shipped on the SD card in sizes from 8pt to 18pt so even the smallest UI text renders. Simplified-Chinese characters that JP lacks are filled in from a small Noto Sans SC supplement, and Hangul comes from a Noto Sans KR supplement, so Korean books and file names display too. Korean isn't a UI language, though; it's only there so the text reads correctly.

Besides txt and epub, the reader now opens Markdown and PDF files (PDF is text extraction only — don't expect layout). The file browser can sort by name, date, or type with folders first, and there's a file cache on the SD card under `/.crosspoint/cache` with an LRU cap of 64 MiB by default. There's also OS backup and restore to the SD card, keeping a few generations under `/.crosspoint/backup/`, which I wanted before trusting the device with anything important.

## Installing

Grab the SD kit from [Releases](https://github.com/drkai-lab/CrossPoint-DrKaiVer/releases) and copy its contents to the root of your SD card. For a first install you need a PC: open the [Flash Tools](https://crosspointreader.com/#flash-tools) in Chrome or Edge, connect the device over USB-C, and write `firmware-default.bin` with the "Custom .bin" option. Stock Xteink firmware has no SD-card update menu, so that step can't be skipped. Once CrossPoint is on the device, later updates can go through Settings → General → SD Card Firmware Update. After flashing, pick **NotoSansJP** under Settings → Reader → Font Family, otherwise the CJK text won't use the new font.

## Status

The current release is [v1.0.0-drkai](https://github.com/drkai-lab/CrossPoint-DrKaiVer/releases/tag/v1.0.0-drkai). The firmware in it is built from the `drkai-ver` branch, which sits on upstream commit `8503b7f`; `main` and `develop` additionally merge in newer upstream work, but I haven't shipped firmware built from those yet. On my own X4 the flashing and Japanese display are confirmed working. The Hangul glyphs are verified inside the font files, but I haven't yet confirmed Korean text on the real screen, so consider that part untested for now. Host tests pass (1167/1167 C++, 23/23 Python) on `main`.

The long version of what changed and why is in [`docs/FORK_CHANGES.md`](docs/FORK_CHANGES.md).

---

## 日本語

[CrossPoint Reader](https://github.com/crosspoint-reader/crosspoint-reader) のフォークで、Xteink X3 / X4 で日本語・中国語・韓国語の本を読むために調整したものです。X4Pro 用ではないので、そちらには焼かないでください。

本家 CrossPoint には日本語や中国語の UI がそもそも無くて、フォント周りも正直つらい状態でした。本文は SD カードのフォントでなんとかなっても、ファイル名や本のタイトルみたいな小さい UI 文字は CJK の字形が無い内蔵フォントに落ちて ◆? になってしまう。このフォークはそれをきちんと直して、自分が使うものだけ残した版です。

UI 言語は日本語・英語・簡体字・繁体字・インドネシア語の5つだけで、残りはフラッシュ容量のために削りました。主フォントは Noto Sans JP で、8pt から 18pt まで SD カードに入れてあるので、小さい UI 文字も化けません。JP に無い簡体字は Noto Sans SC の補助字形で、ハングルは Noto Sans KR の補助字形で補っています。韓国語の本やファイル名も表示できますが、UI 言語に韓国語は含まれていません。あくまで本文が読めるようにするためのものです。

対応形式は txt / epub に加えて Markdown と PDF（PDF はテキスト抽出のみで、レイアウト再現は期待しないでください）。ファイルブラウザは名前・日付・種類で並び替えできてフォルダが先に来ます。SD カード上に `/.crosspoint/cache` のファイルキャッシュ（LRU、既定で 64MiB 上限）も付けました。あと、本体を信用する前に欲しかったので、SD カードへの OS バックアップ／リストア（`/.crosspoint/backup/` に数世代保持）も入っています。

### 入れ方

[Releases](https://github.com/drkai-lab/CrossPoint-DrKaiVer/releases) から SD キットをダウンロードして、中身を SD カードのルートにコピーしてください。初めて入れる場合は PC が必要で、Chrome / Edge で [Flash Tools](https://crosspointreader.com/#flash-tools) を開き、USB-C でつないで「Custom .bin」から `firmware-default.bin` を書きます。純正ファームウェアには SD 更新の項目が無いので、この手順は省略できません。一度 CrossPoint が入れば、その後の更新は設定 → General →「SD Card Firmware Update」からできます。焼いたら設定 → Reader → Font Family で **NotoSansJP** を選んでください。選ばないと CJK の文字に新しいフォントが使われません。

### 状態

現在のリリースは [v1.0.0-drkai](https://github.com/drkai-lab/CrossPoint-DrKaiVer/releases/tag/v1.0.0-drkai) です。配布ファームウェアは上流コミット `8503b7f` を土台にした `drkai-ver` ブランチからビルドしたもので、`main` と `develop` には上流の新しい変更とのマージも入っていますが、そちらからビルドしたファームウェアはまだ配布していません。手元の X4 では焼き込みと日本語表示を確認済みです。ハングルはフォントファイル内の字形までは検証済みですが、実機の画面で韓国語が表示されるところはまだ確認できていないので、その部分は未検証として扱ってください。ホストテストは `main` で全通過しています（C++ 1167/1167、Python 23/23）。

何をどう変えたかの詳しい話は [`docs/FORK_CHANGES.md`](docs/FORK_CHANGES.md) に書いてあります。

---

[![Fund contributors](https://img.shields.io/badge/%F0%9F%91%91_Fund_contributors-royalty.dev-BB953A?style=for-the-badge&labelColor=1a1a1a)](https://app.royalty.dev/crosspoint-reader/crosspoint-reader)

CrossPoint is open-source e-reader firmware - community-built, fully hackable, free forever. It's maintained by a growing community of developers and readers who believe your device should do what you want - not what a manufacturer decided for you.

### Now running on:

- **ESP32C3-based** Xteink X4 and X3.
- **ESP32S3-based** Xteink X4Pro and X4Classic, Seeed reTerminal Sticky, M5PaperMono, Metalio E-Ink 4, EEGOREAD A4 and Boox Picco.

Check [our Devices page](https://crosspointreader.com/devices) for the full list.

![CrossPoint Reader running on Xteink device](./docs/images/cover.jpg)

> If you're planning to buy an Xteink device, consider purchasing an **X3/X4 Developer Edition** through https://crosspointreader.com. CrossPoint receives a small share of each sale, helping fund development costs.

## What can CrossPoint do?

- **Reader engine**: EPUB 2/3 rendering with embedded-style option, image handling, hyphenation, kerning, adaptive table layouts, native CJK ruby annotations, chapter navigation, footnotes, bookmarks, dictionary lookups ([StarDict](docs/dictionary.md)), go-to-percent, auto page turn, orientation control, focus reading, KOReader progress sync and more.

- **Various formats**: native handling for `.epub`, `.xtc/.xtch`, `.txt`, and `.bmp`.

- **Touch reading**: follow EPUB links and look up words in the dictionary on touch-enabled devices.

- **Highlights and clippings**: highlight text in EPUBs and save excerpts as clippings. Use the reader menu on button devices, or hold a word and drag the selection handles on touch devices. Look up selected words or phrases in the dictionary. Enable Sync Clippings to sync saved excerpts through a compatible CrossPoint Sync server. See [Clippings and Highlights](USER_GUIDE.md#53-clippings-and-highlights).

- **Screenshots.**

- **Custom fonts**: install your favorite fonts on the SD card.

- **Tilt page turn (X3 and Sticky)**.

- **Bluetooth page turners**: pair a remote under Settings → Connectivity → Bluetooth Page Turner. Map short and long presses to page turns, chapter navigation, the reader menu, or clipping selection.

- **USB Drive mode (X4Pro)**: access the SD card as USB mass storage.

- **Library workflow**: indexed title/author search, recently-added and alphabetical views, multilingual grouping, folder browser, recent books, and SD-cache management.

- **Wireless workflows**:
  
  - File transfer web UI
  - EPUB Optimizer
  - Web settings UI/API (edit many device settings from browser)
  - WebSocket fast uploads
  - WebDAV handler
  - AP mode (hotspot) and STA mode (join existing Wi-Fi), both with QR helpers
  - Calibre wireless connect flow
  - OPDS browser with saved servers (up to 8), search, pagination, and direct download; hold Back for one second and release in a catalog to return to the main menu
  - OTA update checks and installs from GitHub releases

- **Customization**: night mode, multiple themes (Classic, Lyra, Lyra Extended, RoundedRaff), sleep screen modes including transparent overlays, front/side button remapping, status bar controls, power-button behavior, refresh cadence, and more.

- **Localization**: 34 UI languages and counting, including CJK font fallback and RTL support.

- **SD card plugins**: install plugins for book catalogs, downloads, and tools in the device's web interface. Enable Plugins under Settings → Connectivity to show them on Home. On-device plugins use existing firmware screens and operations. JavaScript runs in a browser on your phone or computer, and its page must stay open while it works. Plugins follow [CrossPoint's reading-focused scope](SCOPE.md#out-of-scope). See the [plugin guide](docs/sd-plugins.md).

### Coming soon:

- More themes.

- Much more! stay tuned.

---

## USB-locked devices (Xteink Unlocker)

Some Xteink units purchased from third-party stores (e.g. AliExpress) ship with USB flashing locked from the factory.
If your device is locked, you will need to use the **Xteink Unlocker** tool available at
https://crosspointreader.com/#unlock-tool before you can flash CrossPoint.

**You do not need this tool if you bought your device directly from xteink.com.** Those units are not locked.

**Not sure if your device is locked?** Power it on, connect the USB-C cable, and try flashing via the web flasher first (see
[Install firmware](#install-firmware) below). If the browser's serial device picker does not show your device, try a different
USB port or browser before assuming the device is locked. Only reach for the unlocker if the device still doesn't appear.

> ### ⚠️ WARNING: READ THIS BEFORE USING THE UNLOCKER ⚠️
> 
> **The only officially supported firmwares in the unlock tool are CrossPoint and CrossInk.**
> 
> Flashing any other firmware on a USB-locked device may **permanently brick the device** or leave it **permanently
> stuck on that firmware with no recovery path**. Once USB flashing is re-locked, your only way back is via OTA, and if
> the firmware you flashed doesn't support OTA, **there is no way out**.

## Install firmware

### Web installer (recommended)

1. Connect your device to your computer via USB-C and wake/unlock the device
2. Go to https://crosspointreader.com/#flash-tools, select your device (X3, X4, Xteink X4Pro, Seeed reTerminal Sticky, or M5PaperMono), and choose an official CrossPoint release.

### Web installer (specific version)

1. Connect your device to your computer via USB-C and wake/unlock the device
2. Download the firmware file for your device from [Releases](https://github.com/crosspoint-reader/crosspoint-reader/releases), or compile yourself.
3. Go to https://crosspointreader.com/#flash-tools, select your device, click "Custom .bin" and upload the firmware file.

### Revert to Official Firmware

To revert to the official firmware, you can also flash the latest official firmware using https://crosspointreader.com/#flash-tools.

### Command line

1. Install [`esptool`](https://github.com/espressif/esptool):

```bash
pip install esptool
```

2. Download the firmware file for your device from the [releases page](https://github.com/crosspoint-reader/crosspoint-reader/releases).
3. Connect your device via USB-C.
4. Find the device port. On Linux, run `dmesg` after connecting. On macOS:

```bash
log stream --predicate 'subsystem == "com.apple.iokit"' --info
```

5. Flash an X3 or X4:

```bash
esptool.py --chip esp32c3 --port /dev/ttyACM0 --baud 921600 write_flash 0x10000 /path/to/firmware.bin
```

   Flash an Xteink X4Pro, Seeed reTerminal Sticky, or M5PaperMono:

```bash
esptool.py --chip esp32s3 --port /dev/ttyACM0 --baud 921600 write_flash 0x10000 /path/to/firmware.bin
```

### Manual

See [Development quick start](#development-quick-start) below.

---

## Custom SD-card fonts

On devices with external RAM enabled in CrossPoint, copy `.ttf`, `.otf`, or `.ttc` files to the SD card and select them as reader fonts. Put one file in `/fonts/` or `/.fonts/`, or put one family's files in a subfolder. See the [SD card font guide](./docs/sd-card-fonts.md) for the folder layout and styles.

On other devices, convert the font to `.cpfont` first. `.cpfont` files also work on devices with external RAM enabled and have better performance. No firmware reflash is needed to add fonts.

To make `.cpfont` files:

1. Go to https://crosspointreader.com/fonts and open the "SD-card font builder" form.
2. Upload up to four styles (regular, bold, italic, bold-italic), set the family name, point sizes, and Unicode range.
3. Download the generated `.cpfont` files.
4. Copy them to your SD card under `/fonts/YourFont/` (or `/.fonts/YourFont/` to hide the folder).
5. Select the font on the device from the font settings.

Conversion runs the firmware repo's `lib/EpdFont/scripts/fontconvert_sdcard.py` script unmodified, so output matches a local host build.

---

## Documentation

- [User Guide](./USER_GUIDE.md)
- [Web server usage](./docs/webserver.md)
- [Web server endpoints](./docs/webserver-endpoints.md)
- [Project scope](./SCOPE.md)
- [Contributing docs](./docs/contributing/README.md)
- [Touch and UI development](./docs/contributing/touch-and-ui.md) - how to build new screens on the FreeInkUI activity bases (UiListActivity and friends), plus build envs for the non-Xteink touch devices

---

## Development quick start

### Prerequisites

- [pioarduino PlatformIO Core](https://github.com/pioarduino/platformio-core) or [VS Code + pioarduino IDE](https://github.com/pioarduino/pioarduino-vscode-ide)
- Python 3.8+
- `clang-format` 21
- USB-C cable supporting data transfer

### Setup

```bash
git clone --recursive https://github.com/crosspoint-reader/crosspoint-reader
cd crosspoint-reader

# if cloned without --recursive:
git submodule update --init --recursive
```

### Nix/NixOS

Nix/NixOS users can enter the development shell with either `nix develop` (flakes) or `nix-shell`:

```bash
nix develop -f nix
# or
nix-shell nix
```

To flash a connected ESP32-C3 device, enable PlatformIO's udev rules in your NixOS configuration:

```nix
services.udev.packages = with pkgs; [ platformio-core.udev ];
```

After rebuilding the system configuration, reconnect the device or reload udev rules.

### Build / flash / monitor

```bash
pio run --target upload
```

### Contributor pre-PR checks

```bash
./bin/clang-format-fix
pio check -e default
pio run -e default
```

### Debugging

After flashing the new features, it’s recommended to capture detailed logs from the serial port.

First, make sure all required Python packages are installed:

```python
python3 -m pip install pyserial colorama matplotlib
```

After that run the script:

```sh
# For Linux
# This was tested on Debian and should work on most Linux systems.
python3 scripts/debugging_monitor.py

# For macOS
python3 scripts/debugging_monitor.py /dev/cu.usbmodem2101
```

Minor adjustments may be required for Windows.

---

## Internals

CrossPoint Reader is pretty aggressive about caching data down to the SD card to minimise RAM usage. The ESP32-C3 only has ~380KB of usable RAM, so we have to be careful. A lot of the decisions made in the design of the firmware were based on this constraint.

### Data caching

The first time chapters of a book are loaded, they are cached to the SD card. Subsequent loads are served from the
cache. This cache directory exists at `.crosspoint` on the SD card. The structure is as follows:

```text
.crosspoint/
├── epub_<hash>/         # one directory per book, named by content hash
│   ├── progress.bin     # reading position (chapter, page, etc.)
│   ├── cover.bmp        # generated cover image
│   ├── book.bin         # metadata: title, author, spine, TOC
│   ├── css_rules.cache  # parsed CSS rule cache
│   ├── img_*            # rendered image cache files
│   └── sections/        # per-chapter layout cache
│       ├── 0.bin
│       ├── 1.bin
│       └── ...
├── settings.json        # device settings
├── state.json           # resume/runtime state
└── recent.json          # recent books list
```

Removing `/.crosspoint` clears all cached metadata and forces a full regeneration on next open. Book deletes, overwrites, and moves done through the firmware or web UI clear or re-key matching caches; manual SD-card edits may leave stale cache directories behind.

For more details on the internal file structures, see the [file formats document](./docs/file-formats.md).

---

## Contributing

Contributions are welcome. If you're new to the codebase, start with the [contributing docs](./docs/contributing/README.md). For things to work on, check the [ideas discussion board](https://github.com/crosspoint-reader/crosspoint-reader/discussions/categories/ideas) — leave a comment before starting so we don't duplicate effort.

Everyone here is a volunteer, so please be respectful and patient. For governance and community expectations, see [GOVERNANCE.md](./GOVERNANCE.md).

---

## Community forks

One of the best things about open source is that anyone can take the code in a different direction. If you need something outside CrossPoint's [scope](./SCOPE.md), check out the community forks:

- [CrossInk](https://github.com/uxjulia/CrossInk) — UX focused with minimal reading stats and broader customizations for the reading experience.

- [papyrix-reader](https://github.com/bigbag/papyrix-reader) — Adds FB2 and MD format support. Actively maintained with Arabic script support. Custom themes.

- [inx](https://github.com/obijuankenobiii/inx) — Completely reimagines the user interface with tabbed navigation.

- [Witch(hunt) Reader](https://github.com/jpirnay/witchhunt-reader) — More faithful CSS styling and background work for slightly snappier interaction. Weather information panel. Markdown support.

**Note:** Many of these features will make their way into CrossPoint over time. Each project chooses its own priorities and tradeoffs.

Want to build your own device? Be sure to check out the [Silkscreen](https://silkscreenreader.com) project or [OnePage Reader](https://github.com/MoveCall/onepage-reader).

---

CrossPoint Reader is **not affiliated with Xteink or any device manufacturer**.
