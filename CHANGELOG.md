# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-04

### Changed

- **Adding a device that already has details opens them.** Choosing a device under **Add device** that Device Info already changes now shows its details, filled in, to edit, instead of stopping with "already has this device".
- **Devices are listed by their current name.** Renaming a device now renames it under Device Info too. Before, it kept the name the device had when you added it.
- **Less work when an integration reloads.** When an integration rewrites many devices at once, Device Info now records what it put back in one write instead of one per device, and no longer re-reads its list of devices for each update.

## [1.0.4] - 2026-11-22

### Fixed

- **Devices that come back get your details again.** When you delete a device and its integration adds it back, Home Assistant gives it the same identity. Device Info now puts your values on it straight away, instead of only after Home Assistant restarts.

### Changed

- **Less work when other devices change.** Device Info now only looks at updates of the devices you changed, and ignores every other device in your home.

## [1.0.3] - 2026-11-21

### Changed

- **Ruff 0.17.6.** Linting uses the current Ruff release. Nothing changes for you.

## [1.0.2] - 2026-11-13

### Changed

- **Set up once.** Home Assistant now knows Device Info is only set up once, and says so if you try to add it a second time.

## [1.0.1] - 2026-11-10

### Changed

- **Install from the Marketplace by searching for Device Info.** Home Assistant 2026.11 renames HACS to the Marketplace, so the install steps start by searching the Marketplace. Searching HACS stays for Home Assistant 2026.10 and older, and adding the repository as a custom repository remains the fallback.
- **Ruff 0.17.4.** Linting uses the current Ruff release.

## [1.0.0] - 2026-10-30

### Added

- **Fill in or correct a device's details.** Add a device under Device Info and type the manufacturer, model, model ID, hardware or firmware version, or serial number it should show, for example when the device list says unknown. Blank fields keep what the device's integration sets.
- **Keep your values, or let the integration win.** By default your values fill in what the integration leaves blank, and the integration's own value wins if it sets one later. Turn on **Keep these** to put your values back whenever the integration changes them.
- **Undo at any time.** Removing a device from Device Info, or clearing a field, puts back what the integration had set. Removing Device Info itself puts back every device.

[1.1.0]: https://github.com/bisman-automations/ha-device-info/compare/v1.0.4...v1.1.0
[1.0.4]: https://github.com/bisman-automations/ha-device-info/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/bisman-automations/ha-device-info/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/bisman-automations/ha-device-info/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/bisman-automations/ha-device-info/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/bisman-automations/ha-device-info/releases/tag/v1.0.0
