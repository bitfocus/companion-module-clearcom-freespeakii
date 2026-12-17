# Changelog

All notable changes to this module are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [1.0.0] - Unreleased

First stable release.

### Fixed

- When the live connection to the base fails, the module now logs a warning and shows Connection Failure after
  three failed attempts, instead of staying on Connecting with no explanation. ([#9])
- Channel call and port call actions now check that the base is connected and the selected port exists before
  sending. Before this, they could send requests while disconnected. ([#8])
- Mode dropdowns can no longer be switched into expression mode, which broke the Pulse length field. ([#7])
- Pack update messages from the base can no longer write to unexpected places in the module's state. ([#6])
- Number settings that are empty or out of range now fall back to safe values. An empty or zero heartbeat interval
  used to make the heartbeat run almost continuously. ([#5])
- Talk tallies and variables no longer lag behind during constant pack activity. Redraws are now throttled
  instead of debounced. ([#4])
- Replies from the previous base that arrive after the connection settings change are now ignored. Before this, a
  late failure could show Connection Failure on the new connection, and a late heartbeat could write the old
  base's status into the new one.

### Changed

- Updated dependencies, including a security fix in `ws`.

## [0.1.0] - 2026-10-07

Initial release.

[1.0.0]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/releases/tag/v0.1.0
[#4]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/issues/4
[#5]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/issues/5
[#6]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/issues/6
[#7]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/issues/7
[#8]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/issues/8
[#9]: https://github.com/bitfocus/companion-module-clearcom-freespeakii/issues/9
