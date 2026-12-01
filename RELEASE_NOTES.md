# Release Notes

[English](RELEASE_NOTES.md) · [Deutsch](RELEASE_NOTES.de.md)

**As of:** 2026-11-29. This release publishes the assessment; existing tags and releases remain unchanged.

## Final release: `v0.17.0-rel`

`v0.17.0-rel` is the final release based on `v0.17.0-rc1`. The version is `0.17.0` (`app/.version`). This state also contains the following items from the `Unreleased` section of the [English CHANGELOG](CHANGELOG.md):

- Close zombie connections [#700](https://github.com/s-allius/tsun-gen3-proxy/issues/700)
- Initiate a resync every 3 hours to the TSUN cloud [#685](https://github.com/s-allius/tsun-gen3-proxy/issues/685)
- Client Mode: reconnect to the device after connection timeouts [#692](https://github.com/s-allius/tsun-gen3-proxy/issues/692)
- Client Mode: reconnect to the device after connection reset [#688](https://github.com/s-allius/tsun-gen3-proxy/issues/688)
- TSUN MP3000 support [#652](https://github.com/s-allius/tsun-gen3-proxy/issues/652)
- Fix regular CRC errors for MODBUS responses [#645](https://github.com/s-allius/tsun-gen3-proxy/issues/645)

## Correction to the assessment of `v0.1.0`

The existing release and tag [`v0.1.0`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/releases/tag/v0.1.0) is retained for historical reasons. It was published on 2026-11-21 but points to the historical upstream commit [`d5561d3`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/commit/d5561d393ac84b2df761accee341c08dcc00990f) from 2023-10-06. Its description refers to a Home Assistant/HACS integration under `custom_components/tsun/`, which does not exist in this fork.

`v0.1.0` is therefore **not** the current state of the project and must not be equated with the final `v0.17.0-rel`. The relevant references are `0.17.0`, `v0.17.0-rc1` and the changes documented in the changelog above.

## Verification

This release changes documentation only; the code state remains `0.17.0`. `git diff --check` is clean. `pytest app` reported nine environment-related errors on Windows (path comparisons, `ProactorEventLoop`, an external Mosquitto test, immutable `nt.DirEntry` under Python 3.15); none of the affected files is Python code changed here. A fully green test run is not available.

## Publication and side effects

The `v0.17.0-rel` tag is published at commit `97b3b90`; existing tags, especially `v0.1.0` and `v0.17.0-rc1`, remain unchanged and there is no force-push. According to `.github/workflows/build-sign-addon.yml`, the tag triggers an image build, image signing and a pull request in `s-allius/ha-addons`. That is an expected consequence of tagging, not a change to upstream settings made by this release. No HACS/HA/hardware write in this project.
