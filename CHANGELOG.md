# Changelog

All notable changes to Celer are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0-beta.3-hotfix.1] - 2026-11-27

### Changed

- Improve grammar on some strings in general settings

### Fixed

- Missing resource file for Turkish

[1.0.0-beta.3-hotfix.1]: https://github.com/surfscape/celer/compare/65784fc...05df266

## [1.0.0-beta.3] - 2026-11-27

### Added

- **Process Scheduling** module in Optimisation for changing the Windows CPU
  priority separation between foreground and background processes.
- **Quick Center** actions:
  - Battery status with real time charge and runtime information.
  - Recycle bin size detection and cleaning.
  - Shortcuts to open Settings and close Celer.
- **Internationalisation** with support for Portuguese, French, German, Turkish, and
  Russian languages.
- Translation progress badge in the README and a translator credits field in the
  resource files.
- **Cleaning engine improvements**:
  - Clean items can now contain multiple actions.
  - Support for PowerShell command actions (currently includes `cleanmgr`).
  - User-defined files and folders to clean from the Cleaning settings page.
  - Support for internal cleaning signatures.
  - Preference to prefer internal signatures over downloaded ones.
  - Export of the cleaning log.
- **New Settings shell** with dedicated pages:
  - **General**: start with Windows, close-to-minimize, Quick Center, and
    SurfScape Gateway preferences.
  - **Interface**: language, application theme, stretch content to window,
    rounded values, and sidebar compact state.
  - **Cleaning options**: custom files/folders, log export, and signature source.
  - **Advanced**: polling rate, rendering mode, configuration reset, and debug
    information export.
- **Battery backend rewrite** using CimSession, including support for multiple
  batteries and a reworked battery section in the Power Manager.
- **Secondary DNS server** support in the network module.
- Navigation history with back navigation, including support for the backward
  button on supported mice.
- The clean button is now disabled when no cleaning tasks are selected.
- Single-instance: launching Celer again now brings the existing window to
  the foreground instead of either closing or opening a new instance.
- New `Celer.Infrastructure` project for hardware and system abstractions.
- Improved installer:
  - Installs to Program Files by default.
  - Option to launch Celer when setup finishes.
  - Install size shown in the Windows control panel.
  - Uninstaller removes the startup scheduled task.
- New branding, application icon, and banner.
- Repository tooling: `.editorconfig`, CodeQL workflow, issue templates,
  funding metadata, security policy, and code of conduct.

### Changed

- **NavigationService** rewritten: strongly typed, history-aware, supports
  subview navigation, and manages view lifecycles through `INavigationAware`.
- New `BaseWindow` class with native `WindowChrome`; Main, Settings, and About
  windows now share the same window behaviour.
- Interface restyled to match Fluent 2 and WinUI 3, including new switches,
  expanders, progress bars, and focus outlines.
- Dynamic theming with Windows 10 support.
- Main window now uses a single menu bar and DI-based tab navigation.
- Legacy power plans renamed to power plans and now applied immediately on
  selection instead of requiring a separate button.
- Physical memory information now uses P/Invoke instead of WMI.
- Solution restructured into `Celer.WPF` and `Celer.Infrastructure`.

### Performance

- Memory usage reduced from roughly 360 MB to roughly 120 MB by switching to
  `MahApps.Metro.IconPacks.Core`.
- Celer now uses Windows Efficiency mode when its window is inactive (this includes minimised or not focused).
- Views dispose their resources and stop timers when navigated away from.
- GPU counters are only updated when needed, and recover automatically after
  failures.
- Fully virtualized lists and improved smooth scrolling.
- Reduced element counts, optimised assets, and enabled layout rounding and
  pixel snapping on most supported elements.

### Fixed

- Crashes when GPU counters return null, including after resuming from sleep.
- Battery runtime estimates being wrong right after plugging or unplugging.
- Cleaning:
  - Total freed size displaying the wrong metric.
  - Folder contents always reporting a size of zero.
  - Free disk space not being read before running `cleanmgr`.
  - Space freed being shown before cleaning had started.
  - Explorer not restarting after a task that terminates it finishes.
- Recycle bin action label not updating dynamically.
- Settings navigation logic, closing from the first page, and the window
  appearing in the taskbar.
- Exceptions when opening an already existing window.
- Multiple instances not being prevented because the mutex was released early.
- Network test incorrectly reporting "No Access".
- Missing icon font on Windows 10 causing broken icons.
- Window sizing and layout issues, including drives cards stretching, missing
  width, negative border margins, unclickable caption buttons, and the MaxWidth
  binding.
- Autostart being out of sync when its preference changed.
- Celer starting in silent mode before onboarding was completed.
- Check Disk repair unnecessarily requiring a reboot.
- DirectX diagnostics running more than once.
- Defender result checking logic.
- Memory view timer using the wrong interval.
- Quick Center visibility and toggle behaviour.

### Removed

- Completely remove the Alerts / Alert Monitoring feature and its preferences.
- Crowdin integration, translations now use Codeberg Translate.
- Beta 1 styles, unused converters, and dead code.
- The legacy `BatteryService` has been replaced by `Celer.Infrastructure.Battery`.

### Localisation

- Added German, French, Turkish, Portuguese, and Russian translations alongside English
- Added a translation progress badge to the README.

[1.0.0-beta.3]: https://github.com/surfscape/celer/compare/v1.0.0-beta.2...v1.0.0-beta.3
