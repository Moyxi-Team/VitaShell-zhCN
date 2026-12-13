# VitaShell 2.17 (zhCN by 嘉新)

## What's New in 2.17

基于 2.16 简体中文汉化版，修复上游遗留及汉化引入的触摸与显示问题。

### Touch Fixes
- **Context menu touch close**: Touch handling moved into `contextMenuCtrl()` — the old close logic lived in `fileBrowserMenuCtrl()` and was unreachable dead code while a menu was open. Tapping a menu row now selects/activates it (incl. "More" submenu); tapping outside closes it.
- **Settings menu touch**: `settingsMenuCtrl()` now handles touch — tap the top status bar to close, tap an option row to select and activate it.
- **List scrolling rewritten** (`browser.c`): fixed reversed scroll direction; the release frame no longer early-returns so inertia actually fires; per-frame velocity with exponential smoothing replaces the broken total-duration calculation; fractional remainder accumulation fixes unresponsive slow drags; momentum uses proper damping with bounds checks.

### Display Fix
- **Free-space label truncation**: `storage_string[32]` overflowed on large cards and cut the UTF-8 `可/用` label into a stray dash; buffer enlarged to 64 bytes (`main.c`).
- **Missing CJK glyphs on fresh installs**: `loadSystemFonts()` only configured Korean/Latin/Default system fonts and omitted Chinese, so a fresh device with no custom `font.pgf` fell back to a font without CJK glyphs (dashes). Fixed by enabling the firmware's built-in `SCE_FONT_LANGUAGE_CHINESE` font with a Hanzi-range `in_font_group` callback in `init.c`, so both Simplified and Traditional Chinese render on a brand-new device. The `loadTheme()` custom-font path (`ux0:VitaShell/theme/<theme>/font.pgf`) is unchanged and still takes priority. The VPK intentionally contains **no standalone `font.pgf`**: a VPK with an extra font file (embedded in `eboot.bin` or as a separate file) fails to install with `0xffffffff`, so the package is kept identical in structure to the known-installable build.

### Traditional Chinese Localization
- **Complete traditional table** (`l10n/chinese_t.txt`, `resources/chinese_t.txt`): the upstream/old table had only 180 keys, so switching to Chinese (Trad) fell back to English in most of the UI. Rebuilt on a 763-key community traditional table and filled in the 44 missing v2.15/2.16 keys (simplified→traditional conversion with variant-character fixes). Now **807 keys**, identical key set to the simplified table, no empty entries, no English residue.
- **Auto-deploy** (`init.c`): `chinese_t.txt` `replace` changed from 0 to 1, matching simplified. On launch, `installDefaultFiles()` writes/overwrites `ux0:/VitaShell/language/` for both languages, so anyone who installs just the VPK gets complete Simplified AND Traditional Chinese.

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
- **强制同步**：`init.c` 中 `chinese_s.txt` 的 `replace` 由 0 改为 1，已装过 VitaShell 的设备重启即自动覆盖为完整汉化表。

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
