# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice for Corrently

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-11-15

### Fixed

- A read cycle longer than the interval no longer stops the read loop for good; calls to
  Gladys (states, calendar, status, configuration, devices) are given up after 10 s.
- The hourly tick and a cut `connected` no longer arm timers after the integration stopped; the
  User-Agent version is read from package.json.

## [0.1.1] - 2026-11-12

### Added

- Corrently GrünstromIndex of a German postcode: index now, next hour, best of
  the next 24 hours and the hours until it.
- The Gladys energy calendar `green-power-index-de` (low, medium, high per half
  hour).
- `countries: ["DE"]` in the manifest (German postcodes only), Gladys 5.3.0 or
  later.
- One read per hour at most (Corrently fair use), kept across restarts and
  postcode changes; no token needed.

[Unreleased]: https://github.com/LM1LC3N7/gladys-corrently/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-corrently/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-corrently/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-corrently/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-corrently/releases/tag/v0.1.1
