# Release Notes

**Language:** English | [Deutsch](RELEASE_NOTES.md)

**As of:** 2026-11-29. This is the prepared release assessment; this documentation change did not create a tag or a GitHub release.

## Planned release: `v0.17.0-rel`

`v0.17.0-rel` is planned as the final release based on `v0.17.0-rc1`. The current version is `0.17.0` (`app/.version`). The following items from the `Unreleased` section of the [English CHANGELOG](CHANGELOG.md) are also intended for the planned final release:

- Close zombie connections [#700](https://github.com/s-allius/tsun-gen3-proxy/issues/700)
- Initiate a resync every 3 hours to the TSUN cloud [#685](https://github.com/s-allius/tsun-gen3-proxy/issues/685)
- Client Mode: reconnect to the device after connection timeouts [#692](https://github.com/s-allius/tsun-gen3-proxy/issues/692)
- Client Mode: reconnect to the device after connection reset [#688](https://github.com/s-allius/tsun-gen3-proxy/issues/688)
- TSUN MP3000 support [#652](https://github.com/s-allius/tsun-gen3-proxy/issues/652)
- Fix regular CRC errors for MODBUS responses [#645](https://github.com/s-allius/tsun-gen3-proxy/issues/645)

## Correction to the assessment of `v0.1.0`

The existing release and tag [`v0.1.0`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/releases/tag/v0.1.0) is retained for historical reasons. It was published on 2026-11-21 but points to the historical upstream commit [`d5561d3`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/commit/d5561d393ac84b2df761accee341c08dcc00990f) from 2023-10-06. Its description refers to a Home Assistant/HACS integration under `custom_components/tsun/`, which does not exist in this fork.

`v0.1.0` is therefore **not** the current state of the project and must not be equated with the planned final `v0.17.0-rel`. The relevant references are `0.17.0`, `v0.17.0-rc1` and the changes documented in the changelog above.

## Status

No `v0.17.0-rel` tag was deliberately created or moved. According to `.github/workflows/build-sign-addon.yml`, such a tag would trigger an image build, image signing and a pull request in `s-allius/ha-addons`. Publishing remains a separate step.
