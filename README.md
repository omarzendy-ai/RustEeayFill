<p align="center"><img src="assets/icon.png" width="128" alt="RustEeayFill icon"></p>
<h1 align="center">RustEeayFill</h1>
<p align="center">A file manager for Linux, written in Rust with GTK4, with verified file copies.</p>

## Features

**Safe copying**
- Each file is written under a temporary name, flushed, read back and compared (BLAKE3) before it gets its real name
- When moving to another drive, the original is deleted only after the copy passes the check
- Progress bar with percentage and speed, plus a cancel button
- Existing files are not overwritten by a copy; the new one gets a number, e.g. `file (2)`

**Files**
- Grid and list views, image thumbnails loaded in the background, hidden files
- Ctrl + scroll to resize icons
- Drag and drop onto folders, the sidebar, the path bar and Trash, and out to other apps such as a browser
- Compress to tar.gz, tar.xz, tar.zst, zip or 7z, and extract archives
- Trash with "Empty trash", and pinned folders in the sidebar
- Drive cards with free space; flash drives are mounted when plugged in

**Look**
- Dark and light modes, several themes, Windows 11 colours, a Liquid Glass style
- Optional colours from matugen / pywal, and a blurred picture as background
- Window buttons shown on desktop environments (GNOME, KDE, ...) and hidden on window managers (Hyprland, Sway, ...)
- English and Arabic

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl+C / Ctrl+X / Ctrl+V | Copy, cut, paste |
| Ctrl+A / Esc | Select all, clear the selection |
| Delete / Shift+Delete | Move to trash, delete permanently (asks first) |
| F2 / F5 | Rename, refresh |
| Ctrl+Shift+N | New folder |
| Ctrl+H | Show or hide hidden files |
| Ctrl+L | Edit the path |
| Backspace, Alt+Left / Alt+Right / Alt+Up | Back, forward, parent folder |
| Ctrl + / Ctrl - / Ctrl 0 | Bigger icons, smaller icons, default size |

## Install

Requirements on Arch Linux:

```bash
sudo pacman -S --needed gtk4 librsvg libarchive zip 7zip
```

Download the AppImage from [Releases](../../releases), then:

```bash
chmod +x RustEeayFill-2.5-x86_64.AppImage
./RustEeayFill-2.5-x86_64.AppImage
```

The AppImage is built for x86_64, needs glibc 2.39 or newer, and uses the GTK4 installed on your system. On first run it adds itself to your application menu.

## Build from source

```bash
sudo pacman -S --needed rust gtk4 librsvg
cargo build --release
./target/release/rusteeayfill
cargo test --release
```

## Credits

Developed by **Omar Zendy** — [github.com/omarzendy-ai](https://github.com/omarzendy-ai)

Design inspired by RustyFiles (MIT).

---

<div dir="rtl">

## بالعربية

**RustEeayFill** مدير ملفات لنظام لينكس، مكتوب بلغة Rust وواجهة GTK4. يتحقق من كل ملف بعد نسخه، ولا يحذف الأصل عند النقل إلى قرص آخر إلا بعد التأكد من سلامة النسخة. يدعم العربية والإنجليزية، والسمات الداكنة والفاتحة، وضغط الملفات وفكها، وسلة المحذوفات، وبطاقات الأقراص.

</div>
