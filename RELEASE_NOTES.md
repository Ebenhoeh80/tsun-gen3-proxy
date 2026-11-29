# Release Notes

**Sprache:** Deutsch | [English](RELEASE_NOTES.en.md)

**Stand:** 29.11.2026. Mit diesem Tag wird die Einordnung veröffentlicht; bestehende Tags und Releases bleiben unverändert.

## Finales Release: `v0.17.0-rel`

`v0.17.0-rel` ist das finale Release auf Basis von `v0.17.0-rc1`. Der Stand ist `0.17.0` (`app/.version`). Zusätzlich enthält dieser Stand die folgenden Punkte aus dem Abschnitt "Noch nicht veröffentlicht" (`Unreleased`) der [deutschen CHANGELOG](CHANGELOG.de.md):

- Schließen von Zombie-Verbindungen [#700](https://github.com/s-allius/tsun-gen3-proxy/issues/700)
- Alle 3 Stunden eine erneute Synchronisierung mit der TSUN Cloud [#685](https://github.com/s-allius/tsun-gen3-proxy/issues/685)
- Client Mode: erneute Verbindung zum Gerät nach Zeitüberschreitungen der Verbindung [#692](https://github.com/s-allius/tsun-gen3-proxy/issues/692)
- Client Mode: erneute Verbindung zum Gerät nach Verbindungsabbruch [#688](https://github.com/s-allius/tsun-gen3-proxy/issues/688)
- Unterstützung für TSUN MP3000 [#652](https://github.com/s-allius/tsun-gen3-proxy/issues/652)
- Behebung regelmäßiger CRC-Fehler bei MODBUS-Antworten [#645](https://github.com/s-allius/tsun-gen3-proxy/issues/645)

## Korrektur zur Einordnung von `v0.1.0`

Das vorhandene Release und Tag [`v0.1.0`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/releases/tag/v0.1.0) bleibt aus Gründen der Historie erhalten. Es wurde am 21.11.2026 veröffentlicht, verweist aber auf den historischen Upstream-Commit [`d5561d3`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/commit/d5561d393ac84b2df761accee341c08dcc00990f) vom 06.10.2023. Seine Beschreibung bezieht sich auf eine HACS-Integration unter `custom_components/tsun/`, die in diesem Fork nicht existiert.

`v0.1.0` ist daher **nicht** der aktuelle Stand des Projekts und nicht mit dem finalen `v0.17.0-rel` gleichzusetzen. Maßgeblich sind `0.17.0`, `v0.17.0-rc1` und die oben genannten, im CHANGELOG belegten Änderungen.

## Prüfstand

Diese Veröffentlichung ändert ausschließlich Dokumentation; der Code-Stand bleibt `0.17.0`. `git diff --check` ist sauber. `pytest app` meldete unter Windows neun umgebungsbedingte Fehler (Pfadvergleiche, `ProactorEventLoop`, externer Mosquitto-Test, unveränderbares `nt.DirEntry` unter Python 3.15); keine betroffene Datei ist Python-Code aus dieser Änderung. Ein vollständig grüner Testlauf liegt nicht vor.

## Veröffentlichung und Nebenwirkungen

Der Tag `v0.17.0-rel` wird auf dem Stand `97b3b90` veröffentlicht; bestehende Tags, insbesondere `v0.1.0` und `v0.17.0-rc1`, bleiben unverändert, es gibt kein Force-Push. Laut `.github/workflows/build-sign-addon.yml` löst der Tag einen Image-Build, die Signatur und einen Pull Request in `s-allius/ha-addons` aus. Das ist eine erwartete Folge des Tags, keine Änderung an Upstream-Einstellungen durch diesen Release. Kein HACS-/HA-/Hardware-Write in diesem Projekt.
