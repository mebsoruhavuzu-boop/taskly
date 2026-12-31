# 📝 Taskly

<p align="center">
  <img src="https://raw.githubusercontent.com/mebsoruhavuzu-boop/taskly/main/docs/screenshots/feature_graphic.png" alt="Taskly Feature Graphic" width="100%">
</p>

<p align="center">
  <strong>Taskly</strong> is a sleek, responsive, and minimalist to-do list application crafted with Flutter, featuring real-time bidirectional cloud synchronization between <strong>Android</strong>, <strong>Linux Desktop</strong>, <strong>Windows Desktop</strong>, and the <strong>Web</strong>.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.note.taskly&amp;referrer=utm_source%3Dgithub_readme%26utm_medium%3Dreferral"><img src="https://img.shields.io/badge/Google_Play-Taskly-green?logo=google-play&style=for-the-badge" alt="Google Play"></a>
  <a href="https://apps.microsoft.com/detail/9NZDLMGF9KPC"><img src="https://img.shields.io/badge/Microsoft_Store-Taskly_Notes-0078D4?logo=microsoft&style=for-the-badge" alt="Microsoft Store"></a>
  <a href="https://www.youtube.com/watch?v=dUhbyYuGqTA"><img src="https://img.shields.io/badge/Demo_Video-28s-red?logo=youtube&style=for-the-badge" alt="28s Demo Video"></a>
  <a href="https://snapcraft.io/taskly-notes"><img src="https://img.shields.io/badge/Snap_Store-taskly--notes-82BEA0?logo=snapcraft&style=for-the-badge" alt="Snap Store"></a>
  <a href="https://github.com/microsoft/winget-pkgs/pull/523181"><img src="https://img.shields.io/badge/WinGet-Taskly.Taskly_1.0.46-0078D4?logo=windows&style=for-the-badge" alt="WinGet"></a>
  <a href="https://taskly-notes.web.app"><img src="https://img.shields.io/badge/Web_App-Live-orange?logo=firebase&style=for-the-badge" alt="Web App"></a>
  <a href="https://github.com/mebsoruhavuzu-boop/taskly/releases/tag/v1.0.46"><img src="https://img.shields.io/badge/Windows_&_Linux-v1.0.46-blue?logo=github&style=for-the-badge" alt="Download v1.0.46"></a>
  <a href="https://taskly-notes.web.app/downloads.html">Download Taskly 1.0.46 — Linux / Arch / Windows</a>
</p>

---

## 📱 Screenshots

<p align="center">
  <img src="https://raw.githubusercontent.com/mebsoruhavuzu-boop/taskly/main/docs/screenshots/home_tasks.png" width="30%" alt="Tasks List">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/mebsoruhavuzu-boop/taskly/main/docs/screenshots/folders.png" width="30%" alt="Categories & Folders">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/mebsoruhavuzu-boop/taskly/main/docs/screenshots/splash.png" width="30%" alt="Splash Screen">
</p>

---

## Taskly 1.0.46 — Linux, Windows & Arch Linux

Taskly is a Flutter to-do app with 10 languages, with English as the default. Tasks sync across Android, Linux, Windows and the web when signed in with the same Google account. Offline changes merge when the app reconnects.

**Current downloads:** [taskly-notes.web.app/downloads.html](https://taskly-notes.web.app/downloads.html)

[Web app](https://taskly-notes.web.app/) · [Google Play](https://play.google.com/store/apps/details?id=com.note.taskly&referrer=utm_source%3Dgithub_readme%26utm_medium%3Dreferral) · [Microsoft Store](https://apps.microsoft.com/detail/9NZDLMGF9KPC) · [28s Demo Video](https://www.youtube.com/watch?v=dUhbyYuGqTA) · [Snap Store](https://snapcraft.io/taskly-notes) · [Guide](https://taskly-notes.web.app/guide_taskly.html) · [Privacy](https://taskly-notes.web.app/privacy_taskly.html) · [Account deletion](https://taskly-notes.web.app/delete-account.html)

## Snap Store installation (Ubuntu, Debian, Fedora, Arch, etc.)

Taskly (`1.0.46`) is available globally on the Snap Store (`core24`, strict confinement, automatic updates):

```bash
sudo snap install taskly-notes
```

Store page: [snapcraft.io/taskly-notes](https://snapcraft.io/taskly-notes)

## Arch Linux installation

This repository provides the PKGBUILD installation recipe. **There is currently no official AUR listing for `taskly-bin`.**

```bash
git clone https://github.com/mebsoruhavuzu-boop/taskly.git
cd taskly
makepkg -si
```

The recipe downloads the versioned Linux archive from Taskly Firebase Hosting, verifies its SHA-256 checksum, and installs the app in `/opt/taskly` with a launcher and desktop entry. GTK 3, libepoxy, the Ayatana AppIndicator runtime and libsecret are declared as dependencies.

Alternatively, download the ready-built Arch package from the downloads page and install it with:

```bash
sudo pacman -U taskly-bin-1.0.46-2-x86_64.pkg.tar.zst
```

## Ubuntu, Debian and Fedora (x86_64)

Download `taskly_1.0.46-2_amd64.deb` or `taskly-1.0.46-2.x86_64.rpm` from the [downloads page](https://taskly-notes.web.app/downloads.html) or this repository's Releases, then install it with your package manager so dependencies are resolved:

```bash
sudo apt install ./taskly_1.0.46-2_amd64.deb      # Ubuntu 24.04+, Debian 13+
sudo dnf install ./taskly-1.0.46-2.x86_64.rpm     # Fedora 39+
```

These packages require glibc 2.38 or newer. Ubuntu 22.04 and Debian 12 are not supported. They are not published in an apt/dnf repository: to update, download the new package and install it the same way.

## Other Linux distributions (x86_64)

Download `taskly-1.0.46-x86_64.tar.gz` and compare its checksum with the published `SHA256SUMS`. Extract the complete bundle:

```bash
mkdir -p taskly-1.0.46
tar -xzf taskly-1.0.46-x86_64.tar.gz -C taskly-1.0.46
./taskly-1.0.46/taskly
```

Keep `taskly`, `lib/`, and `data/` together. Requires glibc 2.38+. Install GTK 3, the Ayatana AppIndicator runtime, libsecret and GStreamer using your distribution's package manager. Linux reminders require the app to be running; web reminders are not supported.

## Windows 10 / 11 (x64)

**Recommended — [Microsoft Store (Taskly Notes)](https://apps.microsoft.com/detail/9NZDLMGF9KPC)** (signed MSIX package, automatic updates, **no SmartScreen warning**).

Or install via the official **Windows Package Manager (WinGet 1.0.46)** listing (`Taskly.Taskly`, PR `#523181` merged):

```powershell
winget install Taskly.Taskly
```

Or install via **Scoop** (portable bucket hosted in this repository):

```powershell
scoop bucket add taskly https://github.com/mebsoruhavuzu-boop/taskly
scoop install taskly/taskly
```

Alternatively, download `Taskly-Setup-1.0.46.exe` (user-level installer, no administrator privileges required, TR/EN) or `taskly-1.0.46-windows-x64.zip` (portable archive) from [GitHub Releases (v1.0.46)](https://github.com/mebsoruhavuzu-boop/taskly/releases/tag/v1.0.46) and verify the SHA-256 checksum in PowerShell:

```powershell
Get-FileHash .\Taskly-Setup-1.0.46.exe -Algorithm SHA256
# f5dd0776a6099918774ebe1365bb2349df75971812710be3ba375d10b8a97969

Get-FileHash .\taskly-1.0.46-windows-x64.zip -Algorithm SHA256
# e0d7fb7c1326155df41653c9bc91ae8b9325b4a25f2c90dd05be33b76e6ba6e9
```

Because the installer is not code-signed, Windows SmartScreen may show a warning on first launch — choose **More info → Run anyway** (TR: *Ek bilgi → Yine de çalıştır*). Windows reminders require the app to be running (closing the window minimizes Taskly to the system tray).

## 1.0.46 changes

- **Android & Cross-Platform:** Added 3 ready-to-use inline visual table templates (Weekly Plan, Budget, Checklist) in 10 languages, Android Share Target (`ACTION_SEND` `text/plain` to create tasks directly from any app), improved inline native ad placement in task lists, and privacy-friendly analytics for funnel tracking.
- **Desktop & Web:** Added a one-time, dismissible Android companion QR prompt after first successful cloud sync (with UTM tracking).
- **Windows:** Live on [Microsoft Store (`9NZDLMGF9KPC`)](https://apps.microsoft.com/detail/9NZDLMGF9KPC) (signed, no SmartScreen warning), WinGet (`microsoft/winget-pkgs#523181` merged), Scoop (`scoop bucket add taskly https://github.com/mebsoruhavuzu-boop/taskly`), Setup `.exe`, and portable ZIP (with MSVC runtime DLLs 3/3).
- **Linux checksums (1.0.46-2):**
  - `taskly-1.0.46-x86_64.tar.gz`: `554abc58d6a0113764b7444e2ea1ab39c94985def617e2a6a414338fcbded394`
  - `taskly-bin-1.0.46-2-x86_64.pkg.tar.zst`: `dfb0816f6a1232e975d5f8790ef355de1a0422c107931ec7bff2c037fbe38312`
  - `taskly_1.0.46-2_amd64.deb`: `d5919a9b1d5862a46f855e048621b08577345e701b52e24c09c1a3600a19f47a`
  - `taskly-1.0.46-2.x86_64.rpm`: `98e778fbbe62e71d98b24209f680fd4cb176be46fe5b87fee3aa9087e129fb6d`

## 1.0.45 changes

- **Windows (WinGet):** Official WinGet package merged (`microsoft/winget-pkgs#517468`): `winget install Taskly.Taskly`.
- **Android:** Android 15/16 edge-to-edge status & navigation bar contrast, scrollable task/settings list bottom safe-area spacing, and bottom sheet layout fixes; exponential backoff, per-session retry cap, and background lifecycle pause for ad loading.
- **Linux checksums (1.0.45-2):**
  - `taskly-1.0.45-x86_64.tar.gz`: `ce346a8a8d013bdcbecdf6c227be74e6a687b83cddc049e5c0e800f780cbfd0f`
  - `taskly-bin-1.0.45-2-x86_64.pkg.tar.zst`: `3d479ea07e1a25a86526c58a50dc851f45d7276afd5a560b6ab3e0a3cb300602`
  - `taskly_1.0.45-2_amd64.deb`: `ad894c4b967871831b13309ea48d22ef5212425e1c76c8f8c300a0dbb377de9c`
  - `taskly-1.0.45-2.x86_64.rpm`: `88cb7dcc49310b81ec3ba25fffe749419383ac2d2adb4fff2e41178e6846e5d8`

## 1.0.44 changes

- **Windows:** Bundled MSVC C++ runtime DLLs (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`) directly in the release package and installer for clean Windows environments.
- **Android:** Added native Google Play In-App Review prompt support and a new Remove Ads value overview sheet with a gentle contextual upgrade flow.
- **Desktop & Web:** Added a QR-enabled Android Sync Card to link your phone quickly, plus 4 new English guides on [taskly-notes.web.app](https://taskly-notes.web.app/downloads.html).
- **Linux checksums (1.0.44-2):**
  - `taskly-1.0.44-x86_64.tar.gz`: `c2c9988c214c97b650d3681c88bda12c438e8a0feef1b89e9926b5c237ad3a0c`
  - `taskly-bin-1.0.44-2-x86_64.pkg.tar.zst`: `6922f6a75f6114d56074f7ec477f543d6098aad01e2fac9d2fe90e6b4ee5951a`
  - `taskly_1.0.44-2_amd64.deb`: `30201c8cf1195c40a8a055add6bc343ff32705d3db8ac45e4d203b4562c5ce2e`
  - `taskly-1.0.44-2.x86_64.rpm`: `16cfd917dccac8ce56008f9a69dae1c89cd2bd14479cbc728b77fe0e668edfb2`

## 1.0.43 changes

- **Linux 1.0.43-2:** Compact `720×760` startup window (no empty side margins) with a `420×520` minimum size, and full-width adaptive layout when resized or maximized on Linux desktop.
- Added inline visual tables in Add & Edit Task: insert a table directly from the formatting bar, edit cells inline with full Bold/Italic/Strikethrough and clipboard support, add/remove rows (1–15) and columns (1–6), or delete the table.
- Expanded task cards render clean bordered tables, with a draggable horizontal scrollbar for wide tables on desktop and web; collapsed cards, calendar, notifications, search, and the Android home widget show clean summaries without raw Markdown separators.
- Tables are stored as standard GFM Markdown inside the existing task title field for full cloud sync, JSON backup, and backward compatibility with older versions.

## 1.0.42 changes

- Fixed cloud sync writes: Firebase rejects `print=silent` when combined with the ETag condition (`if-match`), so version 1.0.41 could not upload task changes.
- Kept conditional writes to protect simultaneous edits; unchanged data still skips uploads.

## 1.0.40 changes

- Fixed edits that could be lost when cloud sync ran while a task edit window was open.
- Removed an unnecessary second sync after every save (the app now recognises its own upload echo).
- Removed the subtask feature to simplify the add/edit screens; existing subtask data is no longer shown or synced.
- Linux: the KDE system tray now shows the Taskly icon instead of an unrelated theme icon.

## 1.0.39 changes

- Android: upgraded bottom ad bars to Anchored Adaptive Banners, improved inline native ad placement in long task lists, added smart load delays on secondary screens, and published `app-ads.txt` alongside dedicated GDPR support.
- Linux 1.0.39-1 maintains full parity with all 1.0.38 features, Wayland/EGL fixes, and cloud sync.
- Windows 1.0.39 (x64): official Windows Desktop release (`Taskly-Setup-1.0.39.exe` installer and `taskly-1.0.39-windows-x64.zip` portable bundle) with Google cloud sync, system tray support, single-instance guard, and local reminder notifications with alarm audio (ad-free).

## 1.0.38 changes

- Cleaner top layout: search, saved search filters and sort moved to the top bar; Share moved to Settings; dark mode search text contrast fixed; status header and "+ New Category" combined into one row.
- Added one-tap Today and Overdue quick filter chips when matching tasks exist.
- Tap any incomplete task card to edit directly; subtasks checklists are now active in add/edit forms with live progress badges on task cards and the calendar.
- Long-press multi-select (bulk complete and move) is now available in the "All" tab as well as category tabs, and task list scrolling is smoother.
- Android: upgraded to adaptive bottom banners (including Calendar) and dark/light theme-aware inline native ads; zero empty bottom strip when ad-free or on Linux/Web.

## 1.0.37 changes

- Cut, Copy and Paste are separate buttons in the task text toolbar on Android and Linux. Cut and Copy are disabled until text is selected; Paste reads from the system clipboard.
- Verified the actions in both add and edit task flows on an Android API 36 emulator. Linux clipboard buttons are covered by widget tests.

## 1.0.36 changes

- Android task text selection menus no longer show Share or system text-processing actions such as Read aloud. Cut, Copy, Paste and Select all remain available.
- Linux task text selection menus no longer show Share. Keyboard shortcuts and clipboard controls remain available.

### Included from 1.0.35



- **Linux 1.0.35-2:** Fixes a black window on Wayland with Mesa 26.3+ by falling back to X11/XWayland automatically when GTK 3 cannot acquire a Wayland EGL configuration (explicit `GDK_BACKEND` overrides are still respected).
- Add and edit task screens: the text area now fills all free space, and the category, priority, due date and tag rows sit right above the Save button. With the keyboard open the text area shrinks and the rest scrolls.

### Included from 1.0.34

- Manage your own categories: rename or delete any category except "All" (the four built-in ones included), and create new top-level categories and one-level subcategories.
- Move tasks between categories. When deleting a category that has tasks, choose "Delete with tasks" or "Move and delete"; "Undo" restores everything.
- Tree view: a category shows its own tasks and subfolder rows, and "All" shows every task as a collapsible folder tree. The folder badge also counts tasks in subcategories.
- Category options (long-press, the ⋮ button, or a header in the "All" tree) include "Add a task" and "New subcategory".
- Categories are included in cloud sync and JSON backups.
- Reliability: changes sync correctly even if the device clock is set back, broken or circular category links are repaired, a failing category merge no longer stops task sync, and category errors are reported to the user.
- Compatibility: version 1.0.31 and earlier do not recognise custom categories. Update all devices to 1.0.44.

The current Linux/Arch binaries are distributed through the downloads page. Only the current and the previous GitHub Release are kept; older releases are removed. The Android store version depends on Google Play review and rollout.

## Platform Synchronization Policy / Platform Senkronizasyon Kuralı

Taskly updates are strictly synchronized across all distribution channels:
1. **Google Play Store:** Official Android app releases (AAB/APK) and release notes (TR & EN, ≤500 chars).
2. **Linux (Arch, Ubuntu/Debian, Fedora) & Windows (x64):** Arch package (`taskly-bin`), DEB/RPM/tar.gz Linux packages, Windows installer (`Taskly-Setup-<ver>.exe`) and portable archive (`taskly-<ver>-windows-x64.zip`), `PKGBUILD`, `.SRCINFO`, and download archives on Firebase Hosting and GitHub Releases.
3. **GitHub Repository:** `PKGBUILD`, `.SRCINFO`, **`README.md`** (this file — version number, package names, changelog section, and Turkish description must all be updated in the same commit as PKGBUILD/.SRCINFO).
4. **Web Guide & Privacy Policy:** `https://taskly-notes.web.app/guide_taskly.html` and `privacy_taskly.html` — deployed to Firebase Hosting.

Whenever a new release is prepared, version tags, binaries, build recipes, and this README across all channels must remain in **100% lockstep parity**. No channel may be left on a stale version tag.

## Türkçe kısa bilgi

Güncel Linux (Arch, `.deb`, `.rpm`, `.tar.gz`) ve Windows x64 (`Taskly-Setup-1.0.44.exe` kurulum paketi ve `taskly-1.0.44-windows-x64.zip` taşınabilir arşiv) paketleri yukarıdaki GitHub Releases ve indirme sayfasındadır; DEB ve RPM paketleri Ubuntu 24.04+, Debian 13+ ve Fedora 39+ gerektirir. Bu depo Linux kurulum tarifini ve sürüm dosyalarını içerir; resmî AUR kaydı değildir. Aynı Google hesabıyla Android, Linux, Windows ve web görevleri eşitlenir. Tüm cihazları güncelleyin. Linux ve Windows hatırlatıcıları uygulama açıkken veya sistem tepsisindeyken çalışır; web hatırlatıcıları desteklenmez.

Sürüm 1.0.44: Windows paketine MSVC C++ runtime DLL'leri (`vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`) doğrudan eklendi; Android'e Google Play In-App Review ve yeni reklamsız sürüm değer penceresi, masaüstü/web'e QR kodlu Android senkron kartı ve 4 yeni İngilizce web rehberi eklendi. Sürüm 1.0.43 (Linux `1.0.43-2`: açılışta gereksiz yan boşluk bırakmayan `720×760` pencere ve büyütülünce tam genişlik düzeni), görev ekleme ve düzenleme ekranına satır içi görsel tablo özelliği ekler: biçim çubuğundan tablo ekleyip hücreleri doğrudan düzenleyebilir, satır/sütun artırıp azaltabilirsiniz; görev kartları genişletildiğinde çizgili tablo ve masaüstü/web’de yatay kaydırma çubuğu gösterilir. Sürüm 1.0.42, 1.0.41’de buluta görev yazılmasını engelleyen Firebase koşullu yazma hatasını giderir. Görevler değişmediğinde gereksiz yükleme yapılmaz; değişiklikler ETag koşuluyla güvenle eşitlenir. Sürüm 1.0.40 ile görev düzenlerken eşitleme araya girdiğinde yazılanların kaybolabilmesi giderildi, gereksiz ikinci eşitleme kaldırıldı, alt görev özelliği kaldırılarak ekle/düzenle ekranları sadeleştirildi ve Linux KDE tepsisinde Taskly simgesi düzeltildi. Sürüm 1.0.39 ile Windows x64 masaüstü sürümü eklendi; Linux, Windows ve web sürümleri reklamsızdır. Özel kategoriler 1.0.31 ve öncesinde tanınmaz; tüm cihazları 1.0.44'e güncelleyin.
