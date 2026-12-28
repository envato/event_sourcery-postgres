# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

### Fixed

- Correct the README usage examples, and document the configuration options and event ID ordering.
- Correct YARD documentation for `Schema`, `EventStore`, `TableOwner` and `Tracker`.
- Log the configured tracker table name when creating the tracker table.
- Fix the benchmark scripts, which configured the event store through `EventSourcery.configure`, and add the `benchmark` development dependency they need on Rubies that no longer ship it as a default gem.

[Unreleased]: https://github.com/envato/event_sourcery-postgres/compare/v1.0.2...HEAD

## [1.0.2] - 2026-03-01

### Changed

- Constrain `event_sourcery` to version 1 ([#86]).

[1.0.2]: https://github.com/envato/event_sourcery-postgres/compare/v1.0.1...v1.0.2
[#86]: https://github.com/envato/event_sourcery-postgres/pull/86

## [1.0.1] - 2026-01-17

### Changed

- Resolve issues as identified by RuboCop ([#85]).

[1.0.1]: https://github.com/envato/event_sourcery-postgres/compare/v1.0.0...v1.0.1
[#85]: https://github.com/envato/event_sourcery-postgres/pull/85

## [1.0.0] - 2025-12-28

### Changed

- Resolve issues as identified by RuboCop ([#78], [#82], [#83]).
- Minor fixups in gem metadata ([#79]).
- Remove support for older Ruby versions: Ruby 2.6 or greater is now required ([#80]).

[1.0.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.9.1...v1.0.0
[#78]: https://github.com/envato/event_sourcery-postgres/pull/78
[#79]: https://github.com/envato/event_sourcery-postgres/pull/79
[#80]: https://github.com/envato/event_sourcery-postgres/pull/80
[#82]: https://github.com/envato/event_sourcery-postgres/pull/82
[#83]: https://github.com/envato/event_sourcery-postgres/pull/83

## [0.9.1] - 2022-01-20

### Changed

- Removed the use of `**` for the private `EventStore#build_event`
  method signature and places that call it.

## [0.9.0] - 2021-11-18

### Added

- Test against Ruby 3.0 in the CI build ([#67]).

### Changed

- Use GitHub Actions for the CI build instead of Travis CI ([#66]).
- This project now uses `main` as its default branch ([#68]).
  - Documentation updated to refer to `main` and links updated accordingly.

### Removed
- Remove Ruby 2.3, 2.4 and 2.5 from the CI test matrix ([#70]).

[#66]: https://github.com/envato/event_sourcery-postgres/pull/66
[#67]: https://github.com/envato/event_sourcery-postgres/pull/67
[#68]: https://github.com/envato/event_sourcery-postgres/pull/68
[#70]: https://github.com/envato/event_sourcery-postgres/pull/70

## [0.8.1] - 2020-10-02
### Added
- Add Ruby 2.6 and 2.7 to the CI test matrix.

### Removed
- Remove Ruby 2.2 from the CI test matrix.
- Support for Boxen.

### Fixed
- Upgrade development dependency Rake to version 13. This resolves
  [CVE-2020-8130](https://github.com/advisories/GHSA-jppv-gw3r-w3q8).

- Resolve warnings raised when running on Ruby 2.7.

## [0.8.0] - 2018-08-06
### Added
- Add a `on_events_recorded` config option, that defaults to a no-op proc,
  to handle any app specific logic after the events are recorded on `EventStore#sink`

## [0.7.0] - 2018-05-23
### Added
- Add a `projector_transaction_size` config option to control how many events
  are processed before the transaction is committed. The default value is 1 to
  match the existing behaviour.

  We suggest setting this to match the number of events returned from the event
  store subscription. This is [now configurable](https://github.com/envato/event_sourcery/pull/197)
  in event_sourcery by configuring `subscription_batch_size`.

### Removed
- Remove upper bound version restriction on `sequel` gem. Now accepts versions
  5 and higher.

## [0.6.0] - 2018-01-02
### Changed

- Only send info log after processing a group of events

### Removed
- Remove `processes_events` and `projects_events` as these have been [removed
  in event_sourcery](https://github.com/envato/event_sourcery/pull/161).

## [0.5.0] - 2017-07-27
### Added
- First Version of YARD documentation.

### Fixed
- Fix Sequel deprecation by globally loading pg extensions

## [0.4.0] - 2017-06-21
### Changed
- Reactors store the UUID of the event being processed in the `causation_id`
  of any emitted events. This replaces the old behaviour of storing id of the
  event being processed in a `_driven_by_event_id` attribute in the emitted
  event's body.

### Added
- Reactors store the correlation id of the event being processed in the
  `correlation_id` of any emitted events.
- Added index on the `events` table for `correlation_id` and `causation_id`
  columns.

## [0.3.0] - 2017-06-16
### Changed
- The event store persists the event `correlation_id` and `causation_id`.
  To facilitate this `correlation_id` and `causation_id` columns have been
  added to the `events` table and the `write_events` function has been
  altered. Event Sourcery apps will need to ensure these DB changes have
  been applied to use this version of Event Sourcery.
- The emit_events method now accepts typed events instead of symbols
- Remove dynamic emit events methods from reactors (e.g. emit_item_added)

## [0.2.0] - 2017-06-01
### Changed
- Make `EventSourcery::Postgres::OptimisedEventPollWaiter#shutdown` private
- Updated `EventSourcery::Postgres::OptimisedEventPollWaiter#poll` to ensure that `#shutdown!` is run when an error is raised
or when the loop stops

### Added
- Configure projector tracker table name via `EventSourcery::Postgres.configure`

## 0.1.0 - 2017-05-26
### Changed
- Imported code from the [event_sourcery](https://github.com/envato/event_sourcery).
- Postgres related configuration is through `EventSourcery::Postgres.configure`
  instead of `EventSourcery.configure`.

[0.9.1]: https://github.com/envato/event_sourcery-postgres/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/envato/event_sourcery-postgres/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/envato/event_sourcery-postgres/compare/v0.1.0...v0.2.0
