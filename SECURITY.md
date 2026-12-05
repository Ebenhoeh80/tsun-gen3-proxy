# Security Policy

[English](SECURITY.md) · [Deutsch](SECURITY.de.md)

## Supported versions

This fork tracks the `0.17.x` line of `tsun-gen3-proxy`. Security fixes are provided for the
latest release of this fork; older tags are kept for history only.

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

Use GitHub's private vulnerability reporting:

<https://github.com/Ebenhoeh80/tsun-gen3-proxy/security/advisories/new>

Include:

- a description of the issue and its impact,
- the affected component (proxy, web dashboard, Home Assistant app, MQTT handling),
- step-by-step reproduction instructions,
- the version (`app/.version`) and deployment type (Docker Compose or Home Assistant app),
- proof-of-concept code or logs with secrets removed.

Never include MQTT credentials, inverter serial numbers, public IP addresses or tokens in an
issue, pull request or public advisory draft.

## What to expect

- Acknowledgement within 7 days.
- An assessment and, where confirmed, a fix in a patch release.
- Credit in the advisory and changelog if you want to be named.

## Scope

In scope:

- the proxy and its web dashboard in `app/src/`,
- the Home Assistant app definition in `ha_addons/`,
- MQTT, Modbus and AT-command handling,
- the Docker and release configuration in this repository.

Out of scope:

- vulnerabilities in TSUN inverter or battery firmware (report those to the vendor),
- vulnerabilities in upstream `s-allius/tsun-gen3-proxy` that also affect upstream (report them
  upstream; this fork will pick up the fix),
- issues that require an already compromised host or physical access.

## Known exposure

The web dashboard has no authentication of its own. In the Docker setup it is bound to
`127.0.0.1` by default; the Home Assistant app uses ingress. See the "Web dashboard security"
section in [README.md](README.md) before exposing it.
