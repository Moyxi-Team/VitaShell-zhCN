# VitaShell 2.17 (zhCN by Moyxi-Team)

## What's New in 2.17

基于 2.16 简体中文汉化版，修复上游遗留及汉化引入的触摸与显示问题。

### Touch Fixes
- **Context menu touch close**: Touch handling moved into `contextMenuCtrl()` — the old close logic lived in `fileBrowserMenuCtrl()` and was unreachable dead code while a menu was open. Tapping a menu row now selects/activates it (incl. "More" submenu); tapping outside closes it.
- **Settings menu touch**: `settingsMenuCtrl()` now handles touch — tap the top status bar to close, tap an option row to select and activate it.
- **List scrolling rewritten** (`browser.c`): fixed reversed scroll direction; the release frame no longer early-returns so inertia actually fires; per-frame velocity with exponential smoothing replaces the broken total-duration calculation; fractional remainder accumulation fixes unresponsive slow drags; momentum uses proper damping with bounds checks.

### Display Fix
- **Free-space label truncation**: `storage_string[32]` overflowed on large cards and cut the UTF-8 `可/用` label into a stray dash; buffer enlarged to 64 bytes (`main.c`).

### Housekeeping
- Version bumped to 2.17 across `main.h`, `CMakeLists.txt`, LiveArea `template.xml` and `_update_release.sh`.
- Documentation updated to describe the fixes and the upstream 193-key Chinese table limitation.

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
