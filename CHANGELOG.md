# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

## [Unreleased]

## [0.0.2] - 2026-12-22

- Maintenance release, no functional change.

## [0.0.1] - 2026-11-22

### Added

- First version of the openHASP integration for Gladys Assistant (Gladys 5.3+), over MQTT, local
  only.
- Plates found on the broker (LWT and discovery), each a device: backlight, brightness, page
  shown, screen awake, WiFi signal; transport badge `local` / `unreachable`.
- Screen objects declared in the configuration (`button`, `switch`, `slider`, `text`), or with
  the **Add an object** action; **List the objects touched** to find their ids.
- Scene triggers: object touched, plate online or offline, page changed.
- Scene actions: show a page, write on an object, set the backlight, wake a screen, send any
  openHASP command.
- "openHASP plates" dashboard widget, with **Wake screens** and **Find plates** buttons.
- Configuration actions: **Test the connection**, **Search for plates**, **Identify a plate**.
- English, French, German and Spanish texts and documentation.

[Unreleased]: https://github.com/prohand/gladys-openhasp/compare/v0.0.2...HEAD
[0.0.2]: https://github.com/prohand/gladys-openhasp/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/prohand/gladys-openhasp/releases/tag/v0.0.1
