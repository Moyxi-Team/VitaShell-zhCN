# VitaShell 2.17 (zhCN by 嘉新)

## What's New in 2.17

基于 2.16 简体中文汉化版，修复上游遗留及汉化引入的触摸与显示问题。

### Touch Fixes
- **Context menu touch close**: Touch handling moved into `contextMenuCtrl()` — the old close logic lived in `fileBrowserMenuCtrl()` and was unreachable dead code while a menu was open. Tapping a menu row now selects/activates it (incl. "More" submenu); tapping outside closes it.
- **Settings menu touch**: `settingsMenuCtrl()` now handles touch — tap the top status bar to close, tap an option row to select and activate it.
- **List scrolling rewritten** (`browser.c`): fixed reversed scroll direction; the release frame no longer early-returns so inertia actually fires; per-frame velocity with exponential smoothing replaces the broken total-duration calculation; fractional remainder accumulation fixes unresponsive slow drags; momentum uses proper damping with bounds checks.

### Display Fix
- **Free-space label truncation**: `storage_string[32]` overflowed on large cards and cut the UTF-8 `可/用` label into a stray dash; buffer enlarged to 64 bytes (`main.c`).
- **Missing CJK glyphs on fresh installs (known limitation)**: `loadTheme()` only reads a custom font from `ux0:VitaShell/theme/<theme>/font.pgf`; without it the system font is used, which lacks many CJK glyphs on non-Chinese systems (dashes). NOTE: the full CJK font is NOT embedded into `eboot.bin` — doing so inflates it from 3.3MB to 8.6MB and makes the VPK installer fail with `0xffffffff`. Instead, place `font.pgf` manually into each theme folder under `ux0:VitaShell/theme/<theme>/`. Language tables are still auto-deployed by the VPK.

### Text / Hex Viewer UTF-8 CJK Support
- **Chinese shown as underscores in the text viewer** (`theme.c`): `font_size_cache[256]` is filled by measuring each single byte, but a byte >= 0x80 alone is not valid UTF-8, so newer libvita2d builds return width 0. `textReadLine()` in `text.c` treats zero-width bytes as invalid characters and replaces them with spaces, breaking every 3-byte CJK sequence into missing-glyph underscores. Older library versions returned a non-zero width, which is why some older builds displayed Chinese fine. Fix: patch **every** zero-width byte in `0x80..0xFF` with a non-zero width (`pgf_text_width("中")/3`, so accumulated wrap width stays close to a real CJK glyph), and in `text.c` `textReadLine()` use an `unsigned char` index and never replace high bytes with spaces. libvita2d returns a non-zero width for SOME isolated high bytes and 0 for others; a mixed-width cache breaks a 3-byte sequence into stray high bytes drawn as multiple underscores, so probing only a single byte (e.g. 0x80) is not sufficient. `hex.c` is unchanged.

### Traditional Chinese Localization
- **Complete traditional table** (`l10n/chinese_t.txt`, `resources/chinese_t.txt`): the upstream/old table had only 180 keys, so switching to Chinese (Trad) fell back to English in most of the UI. Rebuilt on a 763-key community traditional table and filled in the 44 missing v2.15/2.16 keys (simplified→traditional conversion with variant-character fixes). Now **807 keys**, identical key set to the simplified table, no empty entries, no English residue.
- **Auto-deploy** (`init.c`): both Simplified and Traditional are written from the embedded tables only when the file is missing (`replace=0`); existing user language files are never overwritten. Originally this used `replace=1` (size-based forced sync) but that was reverted because it destroyed custom translations.

### Housekeeping
- Version bumped to 2.17 across `main.h`, `CMakeLists.txt`, LiveArea `template.xml` and `_update_release.sh`.
- Documentation updated to describe the fixes and the upstream 193-key Chinese table limitation.

---

# VitaShell 2.16 (zhCN by 嘉新)

简体中文完整汉化版的起始版本，基于 theheroGAC 的非官方 VitaShell 2.16。

### Localization
- **807 键完整简体中文表**：以官方 763 键中文表为基线精修，替换 138 条译文、新增 44 个键，无空项、无英文残留；`resources/chinese_s.txt` 与 `l10n/chinese_s.txt` 保持一致。
- **补齐缺失键**：`language.h` 新增上游没有的 `FREE_SPACE`、`PROCESSING`、`BATTERY_INFO_MSG`、`LOW_BATTERY_WARNING_MSG`、`AUDIO_REPEAT_*` 等键。
- **去硬编码**：`main.c`、`io_process.c`、`settings.c`、`coredump.c` 中写死的英文改为走语言表。
- **语言表部署**：`init.c` 中 `chinese_s.txt` / `chinese_t.txt` 的 `replace` 最终为 0（早期曾设为 1 按大小强制同步，因会覆盖用户自定义翻译而撤销）；现在仅在文件不存在时写入。

---

# VitaShell 2.15 (mod by theheroGAC)

## What's New in 2.15

### Settings & Configuration Changes
- **DISABLED Automatic Updates**: Automatic update checks disabled by default for faster startup
- **Battery Info Relocation**: Moved Battery Information from Power Settings to Main Settings menu
- **Audio Repeat Mode**: Added complete audio repeat functionality with 3 options (None/Repeat One/Repeat All)
- **Enhanced Settings Menu**: Reorganized settings layout for better user experience

### Menu Structure Updates
- **Main Settings Menu**: Added Battery Info and Audio Repeat Mode options
- **Power Settings Menu**: Streamlined to core power functions (Reboot/Power Off/Standby)
- **Improved Navigation**: Better organized settings with logical grouping

### Localization Updates
- **Italian Language Enhancement**: Updated both resources/italian.txt and l10n/italian.txt
- **New Translation Strings**: Added translations for all new settings options
- **Complete Localization**: Full Italian support for all new features

### Technical Improvements
- **Faster Startup**: Disabled automatic network update checks for improved boot time
- **Manual Updates**: Users can still check for updates manually via "Check Updates" option
- **Configuration Persistence**: All new settings properly saved and restored
- **Memory Optimization**: Efficient settings handling and menu navigation
- **Language Restart Fix**: Fixed inverted button logic for language change restart confirmation
- **Smart Scrolling**: Added automatic scrolling that follows navigation for better UX
- **Initial fix for QR code scanner by Isage (RealYoti#8) and then further improvements implemented in the code

---

### Credits & Acknowledgments

- **Original Author**: TheFloW - Creator of VitaShell
- **Core Contributors**: isage and TheRealYoti - Major code and feature contributions
- **Mod Developer**: theheroGAC - Multilingual implementation and enhancements (active development since v2.06, continuously adding new features and fixing issues)
- **Version 2.15 Modifications**:
  - Disabled automatic updates for faster startup
  - Relocated Battery Info to Main Settings menu
  - Added complete Audio Repeat Mode functionality
  - Enhanced Italian language localization
- **Performance Optimization**: Advanced QR scanner optimizations and threading improvements
- **French Translation**: chronoss09 - Complete French localization
- **Japanese Translation**: yyoossk - Enhanced Japanese translation updates
- **Italian Translation**: Enhanced Italian localization for new features
- **Theme Development**: Electron theme improvements and compatibility updates
- **Community**: Beta testers and language contributors
- **Open Source**: Thanks to all contributors and the VitaSDK team
--

This custom build focuses on user experience improvements with faster startup times, better organized settings menus, complete audio repeat functionality, and enhanced localization support!
