# Änderungsprotokoll

Alle nennenswerten Änderungen an diesem Projekt werden in dieser Datei dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
und dieses Projekt folgt [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Sprache:** Deutsch | [English](CHANGELOG.md)

## [Klarstellung zum Release-Status] - 29.11.2026

Das vorhandene Release und Tag [`v0.1.0`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/releases/tag/v0.1.0) bleibt aus Gründen der Historie erhalten. Es ist **nicht** der aktuelle Stand dieses Forks: Es wurde am 21.11.2026 veröffentlicht, verweist aber auf den historischen Upstream-Commit [`d5561d3`](https://github.com/Ebenhoeh80/tsun-gen3-proxy/commit/d5561d393ac84b2df761accee341c08dcc00990f) vom 06.10.2023. Seine Beschreibung bezieht sich auf eine Home-Assistant-/HACS-Integration unter `custom_components/tsun/`, die in diesem Fork nicht existiert.

Die aktuelle Version ist `0.17.0` (`app/.version`). Das geplante finale Release ist `v0.17.0-rel`, ausgehend von `v0.17.0-rc1` plus den folgenden Punkten aus den noch nicht veröffentlichten Änderungen:

- Schließen von Zombie-Verbindungen [#700](https://github.com/s-allius/tsun-gen3-proxy/issues/700)
- Alle 3 Stunden eine erneute Synchronisierung mit der TSUN Cloud [#685](https://github.com/s-allius/tsun-gen3-proxy/issues/685)
- Client Mode: erneute Verbindung zum Gerät nach Zeitüberschreitungen der Verbindung [#692](https://github.com/s-allius/tsun-gen3-proxy/issues/692)
- Client Mode: erneute Verbindung zum Gerät nach Verbindungsabbruch [#688](https://github.com/s-allius/tsun-gen3-proxy/issues/688)
- Unterstützung für TSUN MP3000 [#652](https://github.com/s-allius/tsun-gen3-proxy/issues/652)
- Behebung regelmäßiger CRC-Fehler bei MODBUS-Antworten [#645](https://github.com/s-allius/tsun-gen3-proxy/issues/645)

Durch diese Dokumentationsänderung wurden kein Tag und kein Release `v0.17.0-rel` erstellt. Die vorbereiteten Release Notes finden sich in [RELEASE_NOTES.md](RELEASE_NOTES.md).

## [Noch nicht veröffentlicht]

### Sicherheit

- Ungeschütztes Web-Dashboard gehärtet: `docker-compose.yaml` veröffentlicht Port `8127` nur noch auf `127.0.0.1` statt auf allen Schnittstellen. Die Home-Assistant-App nutzt Ingress und ist nicht betroffen.
- Hartkodierten Quart-`secret_key` durch die optionale Umgebungsvariable `TSUN_SECRET_KEY` ersetzt; ohne gesetzte Variable wird pro Start ein zufälliger Schlüssel erzeugt.
- Beim Aufbau von Logdateipfaden `os.path.join()` statt String-Verkettung verwenden.
- Exposition des Dashboards und sichere Fernzugriffsoptionen in `README.md` und `README.de.md` dokumentiert.
- `SECURITY.md` und `SECURITY.de.md` mit vertraulicher Meldung, Geltungsbereich und der bekannten Dashboard-Exposition ergänzt.

### Neu

- Schließen von Zombie-Verbindungen [#700](https://github.com/s-allius/tsun-gen3-proxy/issues/700)
- Alle 3 Stunden eine erneute Synchronisierung mit der TSUN Cloud [#685](https://github.com/s-allius/tsun-gen3-proxy/issues/685)
- Client Mode: erneute Verbindung zum Gerät nach Zeitüberschreitungen der Verbindung -[#692](https://github.com/s-allius/tsun-gen3-proxy/issues/692)
- Seriennummern Y4Z zulassen [#690](https://github.com/s-allius/tsun-gen3-proxy/issues/690)
- Client Mode: erneute Verbindung zum Gerät nach Verbindungsabbruch -[#688](https://github.com/s-allius/tsun-gen3-proxy/issues/688)
- Unterstützung für TSUN MP3000 [#652](https://github.com/s-allius/tsun-gen3-proxy/issues/652)
- Umgebungsvariable zum Einstellen des Log-Levels von trace.log [#640](https://github.com/s-allius/tsun-gen3-proxy/issues/640)

### Geändert

- Docker-Tag ghcr.io/hassio-addons/base auf v21.0.8 aktualisieren
- Abhängigkeit aiohttp auf v3.14.5 aktualisieren
- Abhängigkeit pysonar auf v1.9.0.5762 aktualisieren
- Abhängigkeit python-dotenv auf v1.2.4 aktualisieren
- Weitere SonarQube-Warnungen beheben
- Docker-Tag ghcr.io/hassio-addons/base auf v21.0.6 aktualisieren
- Abhängigkeit coverage auf v7.16.2 aktualisieren
- Abhängigkeit flake8 auf v7.4.1 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v21.0.5 aktualisieren
- Abhängigkeit ubuntu auf v26 aktualisieren
- Abhängigkeit coverage auf v7.16.1 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v21.0.4 aktualisieren
- GitHub Action für Build und Testlauf optimieren
- Unit-Tests beschleunigen
- Client-Mode-Forwarding für Sensorlisten ohne Unterstützung deaktivieren [#676](https://github.com/s-allius/tsun-gen3-proxy/issues/676)
- Abhängigkeit quart auf v0.23.1 aktualisieren
- Abhängigkeit coverage auf v7.16.0 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v21.0.3 aktualisieren
- Sensorlisten-Konfiguration verbessern [#666](https://github.com/s-allius/tsun-gen3-proxy/issues/666)
- Abhängigkeit quart auf v0.22.0 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v21.0.2 aktualisieren
- Abhängigkeit python-dotenv auf v1.2.3 aktualisieren
- Python-Docker-Tag auf v3.14.7 aktualisieren
- Abhängigkeit coverage auf v7.15.4 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v21.0.1 aktualisieren
- Abhängigkeit aiohttp auf v3.14.3 aktualisieren
- Abhängigkeit quart auf v0.21.0 aktualisieren
- Abhängigkeit aiohttp auf v3.14.2 aktualisieren
- Action actions/setup-python auf v7 aktualisieren
- Abhängigkeit coverage auf v7.15.2 aktualisieren

### Behoben

- SonarQube-Warnungen und Code Smells beheben
- MS3000: Messwerte werden in Home Assistant nicht registriert
  [#665](https://github.com/s-allius/tsun-gen3-proxy/issues/665)
- Proxy stürzt beim Empfang von 0xff-Füllbytes in Arrays fester Länge ab [#656](https://github.com/s-allius/tsun-gen3-proxy/issues/656)
- Regelmäßige CRC-Fehler bei MODBUS-Antworten beheben [#645](https://github.com/s-allius/tsun-gen3-proxy/issues/645)

## [0.16.0] - 06.07.2026

### Neu

- MX3000D: Wechselrichterstatus und Alarme hinzufügen
- Sensorlisten-Erkennung für den Client Mode
- MQTT-Wechselrichterwerte beim Start des Client Mode senden
- INSULATION_IMP_RX- und RY-Werte für MX3000D-Wechselrichter hinzufügen
- Autodetektion für MX3000D-Wechselrichter hinzufügen (SNR: „Y00“)

### Behoben

- MX3000D: Der Proxy registriert nur 2 PV-Module in Home Assistant
- MX450: Der Proxy registriert mehr als 1 PV-Modul in Home Assistant
- HA-App: veraltetes bashio-Repository ersetzen
- Agentic Workflows sollten nicht anfällig für Path-Injection-Angriffe sein

### Geändert

- Abhängigkeit coverage auf v7.15.0 aktualisieren
- Abhängigkeit tzlocal auf v5.4.4 aktualisieren
- Abhängigkeit coverage auf v7.14.3 aktualisieren
- Abhängigkeit coverage auf v7.14.2 aktualisieren
- Abhängigkeit pytest auf v9.1.1 aktualisieren
- Action actions/checkout auf v7 aktualisieren
- Abhängigkeit pytest-asyncio auf v1.4.0 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v21 aktualisieren
- Abhängigkeit tzlocal auf v5.4.3 aktualisieren
- Abhängigkeit pytest auf v9.1.0 aktualisieren
- Abhängigkeit coverage auf v7.14.1 aktualisieren
- Python-Docker-Tag auf v3.14.6 aktualisieren
- Abhängigkeit aiohttp auf v3.14.1 aktualisieren [SICHERHEIT]
- Unit-Tests beschleunigen
- MODBUS-Scan mit einer Längenprüfung der Antworten verbessern
- Abhängigkeit coverage auf v7.14.0 aktualisieren
- Abhängigkeit python auf v3.14.5 aktualisieren

## [0.15.0] - 10.05.2026

### Neu

- Changelog zum HA-Add-on-Pull-Request hinzufügen
- Netzwerktests zur Web-Oberfläche hinzufügen [#452](https://github.com/s-allius/tsun-gen3-proxy/issues/452)
- Option zum Deaktivieren des TCP-Listeners, falls er nicht benötigt wird #510
- Seriennummern mit Präfix „Y00“ für Batteriesysteme zulassen #530
- HA-App: Log-Level über die Home-Assistant-Konfiguration festlegen [#539](https://github.com/s-allius/tsun-gen3-proxy/issues/539)
- HA-App: Übersetzungen für die Log-Konfiguration hinzufügen
- HA-App: Aufbewahrungsdauer für Logdateien konfigurieren [#536](https://github.com/s-allius/tsun-gen3-proxy/issues/536)
- HA-App: Mehrere Logdateien in einem Schritt löschen [#534](https://github.com/s-allius/tsun-gen3-proxy/issues/534)
- HA-App: Links zur Konfiguration und zur Logdatei in der Web-Oberfläche hinzufügen

### Geändert

- Bezeichnung „Add-On“ in „App“ ändern
- Action sigstore/cosign-installer auf v4.1.2 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v20.1.1 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v20.1.0 aktualisieren
- Python-Docker-Tag auf v3.14.4 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v20.0.4 aktualisieren
- Python 3.14 in GitHub Action verwenden
- Abhängigkeit pytest auf v9.0.3 aktualisieren
- Abhängigkeit pytest-cov auf v7.1.0 aktualisieren
- Abhängigkeit python-dotenv auf v1.2.2 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v20 aktualisieren
- HA-App: py3-pip auf 25.1.1-r1 anheben
- Abhängigkeit jinja2-cli auf v1 aktualisieren
- Abhängigkeit aiomqtt auf v2.5.1 aktualisieren
- Abhängigkeit coverage auf v7.13.5 aktualisieren
- Docker-Tag ghcr.io/hassio-addons/base auf v18.1.4 aktualisieren
- Abhängigkeit pytest-asyncio auf v1.1.0 aktualisieren
- Abhängigkeit coverage auf v7.9.2 aktualisieren
- HA-App: Basis-Image auf Version 18.0.3 anheben
- Makefile verbessern
- Abhängigkeit pytest-asyncio auf v1 aktualisieren

### Entfernt

- HA-App: Unterstützung für armhf und armv7 entfernen
- Nicht verwendete 32-Bit-Architekturen entfernen

### Behoben

- Links der Web-Oberfläche zur App-Konfiguration und zu den App-Logs korrigieren
- HA-App: mkdir für Logdateien erlauben [#571](https://github.com/s-allius/tsun-gen3-proxy/issues/571)
- Attributfehler bei Exception beheben [#550](https://github.com/s-allius/tsun-gen3-proxy/issues/550)
- Fehlerbehebung für Dateiaufbewahrung von @mime24 [#522](https://github.com/s-allius/tsun-gen3-proxy/issues/522)
- Task-Referenzen speichern, damit ein Task nicht während der Ausführung verschwindet
- socket.gaierror abfangen und mit Info-Level protokollieren
- Einige SonarQube-Warnungen beheben
- Babel erzeugt keine neue PO-Datei, wenn sich nur das Erstellungsdatum der POT-Datei geändert hat

### Sicherheit

- Neue GitHub Action zum Bauen und Signieren des HA-App- und Proxy-Images
- HA-App: AppArmor-Profil korrigieren und verbessern [#555](https://github.com/s-allius/tsun-gen3-proxy/issues/555)

## [0.14.1] - 31.05.2025

### Behoben

- Fehlendes MQTT-Add-on behandeln [#438](https://github.com/s-allius/tsun-gen3-proxy/issues/438)

## [0.14.0] - 29.05.2025

### Neu

- MQTT-Topic `dcu_power` zum Einstellen der Ausgangsleistung bei DCUs hinzufügen
- Dashboard: Notizenseite und Tabelle für wichtige Meldungen hinzufügen
- Dashboard: Seite für Logdateien hinzufügen
- Dashboard: Verbindungsseite hinzufügen
- Web-Oberfläche zum Add-on hinzufügen
- Seriennummern `Y00` für GEN3PLUS-Geräte zulassen

### Geändert

- Add-on: Python auf Version 3.12.10-r1 anheben
- Anzahl der PV-Module für MS800-GEN3PLUS-Wechselrichter festlegen
- Docker-Tag ghcr.io/hassio-addons/base auf v17.2.5 aktualisieren
- Startcode für Quart und den Proxy bereinigen
- Hypercorn-Traces in eine separate Logdatei umleiten
- Dashboard-Trace-Handler über die logging.ini konfigurieren

### Behoben

- Pfade zum Kopieren der config.example.toml beim Proxy-Start korrigieren
- Viele pytest-asyncio-Probleme in den Unit-Tests beheben

## [0.13.0] - 13.04.2025

- Abhängigkeit python auf 3.13 aktualisieren
- Erste Unterstützung für TSUN MS-3000 hinzufügen
- Erste AppArmor-Unterstützung hinzufügen [#293](https://github.com/s-allius/tsun-gen3-proxy/issues/293)
- Modbus-Polling-Modus für DCU1000 hinzufügen [#292](https://github.com/s-allius/tsun-gen3-proxy/issues/292)
- Modbus-Scan-Modus hinzufügen
- Seriennummern `R47` für GEN3-Wechselrichter zulassen
- Watchdog für Add-ons hinzufügen
- Erste AppArmor-Definition für Kunden hinzufügen
- logging.ini beachten, wenn LOG_ENV nicht korrekt gesetzt ist [#288](https://github.com/s-allius/tsun-gen3-proxy/issues/288)
- Nachgestelltes Apostroph in der Logausgabe entfernen [#288](https://github.com/s-allius/tsun-gen3-proxy/issues/288)
- Add-on-Basis-Image auf Version 17.2.1 aktualisieren
- Add-on: Datum und Uhrzeit zur Dev-Container-Version hinzufügen
- Add-on-python3 auf 3.12.9-r0 aktualisieren
- Erste DCU-Unterstützung hinzufügen
- aiohttp auf Version 3.11.12 aktualisieren
- Pfadbehandlung für logging.ini und default_config.toml korrigieren [#180](https://github.com/s-allius/tsun-gen3-proxy/issues/180)

## [0.12.1] - 13.01.2025

- Add-on: Basis-Image-Version auf v17.1.0 anheben
- Add-on: Syntaxprüfung für Konfigurationsparameter hinzufügen
- Add-on: Basis-Image-Version auf v17.0.2 anheben

## [0.12.0] - 22.12.2024

- hadolint-Konfiguration hinzufügen
- Verwendung eines lokalen DNS-Resolvers erkennen [#37](https://github.com/s-allius/tsun-gen3-proxy/issues/37)
- Logpfad ist jetzt über CLI-Argumente konfigurierbar
- Anzahl der aufbewahrten Logdateien über CLI-Argumente konfigurieren
- DOCS.md und CHANGELOG.md für Add-ons hinzufügen
- Bibliotheksversionen pinnen und mit Renovate aktualisieren
- config.yaml für Add-ons aus einer Jinja2-Vorlage bauen
- Proxy und Add-on mit GNU Make bauen
- Konfiguration flexibler machen und CLI-Argumente zu ihrer Steuerung hinzufügen
- Python-Pfad korrigieren, sodass keine speziellen Importpfade für Unit-Tests mehr nötig sind
- Emulator-Modus hinzufügen [#205](https://github.com/s-allius/tsun-gen3-proxy/issues/205)
- Wechselrichter-Replays ignorieren, die älter als 1 Tag sind [#246](https://github.com/s-allius/tsun-gen3-proxy/issues/246)
- Testabdeckung in VSCode unterstützen
- SonarQube-Action auf Version 4 anheben
- GitHub Action auf Ubuntu 24.04 aktualisieren
- Erste Unterstützung für Home-Assistant-Add-ons von @mime24 hinzufügen
- GitHub Action: Ubuntu 24.04 und sonar-scanner-action 4 verwenden [#222](https://github.com/s-allius/tsun-gen3-proxy/issues/222)
- paho.mqtt CallbackAPIVersion auf VERSION2 migrieren [#224](https://github.com/s-allius/tsun-gen3-proxy/issues/224)
- PROD_COMPL_TYPE zum Trace hinzufügen
- SolarmanV5-Nachrichten-Builder hinzufügen
- Wechselrichteralarme und -fehler per MQTT melden [#7](https://github.com/s-allius/tsun-gen3-proxy/issues/7)

## [0.11.1] - 20.11.2024

- pytest-Setup korrigieren, das aus dem Wurzelverzeichnis gestartet werden kann
  - Python-venv-Umgebung unterstützen
  - pytest.ini hinzufügen
  - gemeinsame Einstellungen von .vscode/settings.json nach pytest.ini verschieben
  - fehlende Requirements hinzufügen
  - Importpfade für pytest korrigieren
- [aiohttp](https://github.com/aio-libs/aiohttp) von 3.10.5 auf 3.10.11 anheben

## [0.11.0] - 13.10.2024

- Healthcheck auf Infrastrukturen mit IPv6-Unterstützung korrigieren [#196](https://github.com/s-allius/tsun-gen3-proxy/issues/196)
- Refactoring: sauberere Architektur, höhere Testabdeckung
- Weitere Werte im Server Mode auslesen [#186](https://github.com/s-allius/tsun-gen3-proxy/issues/186)
- GEN3: Unterstützung für neue Nachrichten der Firmware-Version 3 hinzufügen [#182](https://github.com/s-allius/tsun-gen3-proxy/issues/182)
- Unterstützung für Controller-MAC und Seriennummer hinzufügen
- GEN3: nicht abstürzen, wenn eine Nachricht im Empfangspuffer überschrieben wird
- Das Auslesen der Versionszeichenfolge aus dem Image aktualisiert sie auch dann, wenn das Image ohne erneutes Deployment neu bezogen wird

## [0.10.1] - 10.08.2024

- Anzeige der Versionszeichenfolge beim Start und in HA korrigieren [#153](https://github.com/s-allius/tsun-gen3-proxy/issues/153)

## [0.10.0] - 09.08.2024

- aiohttp auf Version 3.10.2 anheben
- SonarQube- und Code-Coverage-Unterstützung hinzufügen
- Keine MODBUS-Anfragen senden, wenn der Zustand nicht „up“ ist; Timeouts anpassen [#141](https://github.com/s-allius/tsun-gen3-proxy/issues/141)
- Multi-Arch-Images mit SBOMs bauen [#144](https://github.com/s-allius/tsun-gen3-proxy/issues/144)
- Zeitstempel zu MQTT-Topics hinzufügen [#138](https://github.com/s-allius/tsun-gen3-proxy/issues/138)
- Nachrichtenverarbeitung verbessern, um Hänger zu vermeiden
- GEN3: lange Timeouts zulassen, bis die ersten Wechselrichterdaten empfangen wurden (nicht nur Gerätedaten)
- aiomqtt auf Version 2.2.0 anheben
- schema auf Version 0.7.7 anheben
- Home Assistant: Texte für den Wechselrichterstatus verbessern
- GEN3: Wechselrichterstatus hinzufügen
- Flackernde Register beheben [#128](https://github.com/s-allius/tsun-gen3-proxy/issues/128)
- OUTPUT_COEFFICIENT in HA registrieren
- GEN3: INVERTER_STATUS
- Konfigurationsoption zum Deaktivieren des MODBUS-Pollings hinzufügen [#120](https://github.com/s-allius/tsun-gen3-proxy/issues/120)
- Maximalen Ausgangskoeffizienten konfigurierbar machen [#123](https://github.com/s-allius/tsun-gen3-proxy/issues/123)
- Shutdown bereinigen
- Preview-Build hinzufügen
- MODBUS: Die letzte Ziffer der Wechselrichterversion ist eine Hexadezimalzahl [#119](https://github.com/s-allius/tsun-gen3-proxy/issues/119)
- GEN3PLUS: client_mode-Verbindung auf Port 8899 hinzufügen [#117](https://github.com/s-allius/tsun-gen3-proxy/issues/117)

## [0.9.0] - 01.07.2024

- Exception im MODBUS-Timeout-Callback beheben

## [0.9.0-RC1] - 29.06.2024

- asyncio-Log und Debug-Modus hinzufügen
- HTTP-Server beim Shutdown sauber stoppen
- Regelmäßige MODBUS-Befehle mit dem Wechselrichterstatus synchronisieren, um Abstürze des Wechselrichters durch unerwartete Pakete zu verhindern [#111](https://github.com/s-allius/tsun-gen3-proxy/issues/111)
- GEN3: keine MODBUS-Befehle an den Wechselrichter senden, während dieser Daten meldet
- GEN3: Verbindungstimeout anhand des Verbindungsstatus bestimmen
- GEN3: weitere Datenkodierungen für DSP-Version V5.0.17 unterstützen [#108](https://github.com/s-allius/tsun-gen3-proxy/issues/108)
- Tote Verbindungen erkennen [#100](https://github.com/s-allius/tsun-gen3-proxy/issues/100)
- Verbindungsprotokoll mit einer eindeutigen Verbindungs-ID verbessern
- Healthcheck-, Readiness- und Liveness-Prüfungen hinzufügen [#91](https://github.com/s-allius/tsun-gen3-proxy/issues/91)
- MODBUS-Close-Handler gibt interne Ressourcen frei [#93](https://github.com/s-allius/tsun-gen3-proxy/issues/93)
- Exception-Behandlung für die Weiterleitung von Nachrichten hinzufügen [#94](https://github.com/s-allius/tsun-gen3-proxy/issues/94)
- GEN3: Zeitstempelverarbeitung zustandslos machen, um Blockierungen bei ausgefallener TSUN Cloud zu vermeiden [#56](https://github.com/s-allius/tsun-gen3-proxy/issues/56)
- GEN3PLUS: ungültige Pakete mit falschem Start- oder Stopp-Byte ausgeben
- Debug-Images als `debug` kennzeichnen
- Image-Build-Zeit beim Proxy-Start ausgeben
- Typanmerkungen hinzufügen
- Asynchrone Unit-Tests verbessern und pytest-Warnungen beheben
- GitHub-Tests auch für Pulls auf Issue-Branches ausführen

## [0.8.1] - 21.06.2024

- Beheben, dass MODBUS-Antworten verworfen und nicht an die TSUN Cloud weitergeleitet werden [#104](https://github.com/s-allius/tsun-gen3-proxy/issues/104)
- GEN3: Verbindungsverluste durch MODBUS-Anfragen beheben [#102](https://github.com/s-allius/tsun-gen3-proxy/issues/102)

## [0.8.0] - 07.06.2024

- Logging verbessern: Protokoll oder node_id in Verbindungslogs aufnehmen
- Logging verbessern: ignorierte AT+- oder MODBUS-Befehle protokollieren
- Trace-Log verbessern: Log-Level hängt von Nachrichtentyp und Quelle ab
- Tippfehler in docker-compose.yaml korrigieren und externe Netzwerkdefinition entfernen
- Heartbeat und reguläre MODBUS-Pakete mit Log-Level DEBUG verfolgen
- GEN3PLUS: ACK-Paket von TSUN nicht an den Wechselrichter weiterleiten
- GEN3PLUS: Allow- und Block-Filter für AT+-Befehle hinzufügen
- Alle OSError-Fehler in der Leseschleife abfangen
- Modbus-Traces mit unterschiedlichen Log-Levels protokollieren
- Modbus-FIFO und Timeout-Handler hinzufügen
- Versionszeichenfolge im gleichen Format wie TSUN für GEN3-Wechselrichter erzeugen
- Sauberes Shutdown hinzufügen
- Modbus-Werte auslesen und in der Datenbank speichern
- Cron-Task zum Anfordern der Ausgangsleistung jede Minute hinzufügen
- GEN3PLUS: MQTT-Topics zum Senden von AT-Befehlen an den Wechselrichter hinzufügen
- MQTT-Topics zum Senden von Modbus-Befehlen an den Wechselrichter hinzufügen
- Datenerfassungsintervall in Minuten umrechnen
- Suffix für RC- und Dev-Versionen zur Versionsnummer hinzufügen
- Log-Level für einige Logs auf DEBUG ändern
- Experimentellen Wert Register.VALUE_1 entfernen
- Register.POWER_ON_TIME als Ganzzahl formatieren
- Nachlaufwerte der Wechselrichter vorerst ignorieren

## [0.7.0] - 20.04.2024

- GEN3PLUS: Temperaturwerte korrigieren
- GEN3PLUS: korrekte Firmware- und Logger-Version auslesen
- GEN3PLUS: Wechselrichterstatus hinzufügen
- GEN3PLUS: Kodierung des Werts `power on time` korrigieren
- GEN3PLUS: Ausreißer in Wechselrichterdaten nach Verbindungsaufbau beheben
  siehe: [#53](https://github.com/s-allius/tsun-gen3-proxy/issues/53)
- Docker-Container-Labels verbessern
- GEN3PLUS: Zeitstempel der Wechselrichterdaten ins Log aufnehmen
- Linter für *.md-Dateien
- Auf aiomqtt-Version 2.0.1 umstellen
- Unit-Tests refaktorieren und Testabdeckung erhöhen
- GEN3PLUS: experimentellen Handler für `ÀT`-Befehle hinzufügen
- GEN3PLUS: autarke Inselbetriebs-Unterstützung implementieren
  siehe: [#42](https://github.com/s-allius/tsun-gen3-proxy/issues/42)
- Fehlermeldungen bei Konfigurationsfehlern verbessern
  siehe: [#46](https://github.com/s-allius/tsun-gen3-proxy/issues/46)
- Unterstützung für Wechselrichter mit 6 MPPTs vorbereiten
- `Daily Generation`-Werte um Mitternacht zurücksetzen
  siehe: [#32](https://github.com/s-allius/tsun-gen3-proxy/issues/32)
- PV-Modul-Details aus der Konfigurationsdatei lesen und für die Home-Assistant-Registrierung verwenden
  siehe: [#43](https://github.com/s-allius/tsun-gen3-proxy/issues/43)
- Auf aiomqtt-Version 2.0.0 migrieren
  siehe: [#44](https://github.com/s-allius/tsun-gen3-proxy/issues/44)

## [0.6.0] - 02.04.2024

- Refactoring zur Unterstützung des Solarman-V5-Protokolls
- Unit-Test für die Solarman-V5-Implementierung hinzufügen
- Prüfsummenfehler behandeln
- Falsche Start- oder Stopp-Bytes behandeln
- AT-Befehle überwachen und ihr Auftreten an HA signalisieren
- Wechselrichtertypnamen für MS-1600 bis MS-2000 erzeugen
- Gerätename für das Solarman-Logger-Modul erzeugen

## [0.5.5] - 31.12.2023

- [#33](https://github.com/s-allius/tsun-gen3-proxy/issues/33) behoben
- Erkennung der verbundenen Eingänge/MPPTs behoben
- Vorbereitung zum Überschreiben empfangener Daten
- Home-Assistant-Verbesserungen:
  - Einheit „W“ zum Wert `Rated Power` für Home Assistant hinzufügen
  - `Collect_Interval`, `Connect_Count` und `Data_Up_Interval` als Diagnosewerte statt als Graph
  - Datenerfassungsintervall hinzufügen
  - Anzahl der Verbindungen hinzufügen
  - Kommunikationstyp hinzufügen
  - Zähler für „Internal SW Exception“ hinzufügen

## [0.5.4] - 22.11.2023

- Härtung: gefährliche Befehle aus BusyBox entfernen
- Zähler für OTA-Startnachrichten hinzufügen
- Nachrichten-Handler für Over-the-Air-Updates hinzufügen
- Unit-Tests für OTA-Nachrichten hinzufügen
- Unit-Test für den int64-Datentyp hinzufügen
- msg_get_time_handler bereinigen
- Python-Pakete setuptools, wheel und pip aus dem finalen Image entfernen, um die Angriffsfläche zu verringern

## [0.5.3] - 12.11.2023

- APK-Paketmanager aus dem finalen Image entfernen
- Bei jedem Client-Verbindungsaufbau Kontaktinformationen senden
- TSUN-Zeitstempel statt lokaler Zeit verwenden, da TSUN auch im Winter Mitteleuropäische Sommerzeit erwartet

## [0.5.2] - 09.11.2023

- int64-Datentyp zum Info-Parser hinzufügen
- Mehrere Aufrufe von Message.close() zulassen
- Race Conditions beim Schließen und Aufbauen von Client-Verbindungen prüfen

## [0.5.1] - 05.11.2023

- f-String von limes007 korrigieren
- Beschreibung der DNS-Einstellungen von limes007 hinzufügen

## [0.5.0] - 04.11.2023

- Problem [#21](https://github.com/s-allius/tsun-gen3-proxy/issues/21) beheben
- Proxy-Dev registrieren, sobald die MQTT-Verbindung steht
- Testabdeckung der Messages-Klasse erhöhen
- Fehlerzähler für unbekannte Steuerbytes hinzufügen
- Code mit flake8 linten

## [0.4.3] - 26.10.2023

- Tippfehler von Lenz Grimmer korrigieren
- MQTT-Fehler abfangen, damit Nachrichten auch bei nicht erreichbarem MQTT-Broker an TSUN weitergeleitet werden können
- Tageserzeugungszähler nicht zurücksetzen, selbst wenn der Wechselrichter nach der Wiederverbindung Nullwerte sendet

## [0.4.2] - 21.10.2023

- Unbekannte Datentypen in empfangenen Nachrichten zählen
- Definitionsfehler in den internen Tabellen zählen
- Testabdeckung der Infos-Klasse auf 100 % erhöhen
- Tageserzeugungszähler nicht zurücksetzen, selbst wenn der Wechselrichter bei Sonnenuntergang Nullwerte sendet

## [0.4.1] - 20.10.2023

- Problem [#18](https://github.com/s-allius/tsun-gen3-proxy/issues/18) beheben
- Proxy-Statistik initialisieren
- Gesamterzeugungszähler nicht zurücksetzen

## [0.4.0] - 16.10.2023

- Problem [#8](https://github.com/s-allius/tsun-gen3-proxy/issues/8) beheben
- [#10](https://github.com/s-allius/tsun-gen3-proxy/issues/10) implementieren
- Fix: ignorierte Nachrichten nicht dispatchieren, damit sie nicht weitergeleitet werden
- Systemtests hinzufügen
- Unit-Tests korrigieren, die seit Version 0.3.0 kaputt waren
- Proxy-Gerät zu Home Assistant hinzufügen
- Statistikzähler zum Proxy-Gerät hinzufügen
- Mehrere Wechselrichterregistrierungen in Home Assistant unterstützen

## [0.3.0] - 10.10.2023

❗Aufgrund der Definition von Diagnosewerten sollten die MQTT-Geräte von Controller und Wechselrichter vor dem Update auf Version „0.3.0“ in Home Assistant gelöscht werden. Nach dem Update werden sie automatisch wieder erstellt. Die Messdaten bleiben erhalten.

### Änderungen

- Logging optimieren und reduzieren
- Auf Python 3.12 umstellen
- Einige Werte als Diagnosewerte klassifizieren

## [0.2.0] - 07.10.2023

Diese Version halbiert die Größe des Docker-Images und verringert die Angriffsfläche für Sicherheitslücken, indem sie nicht benötigten Code weglässt. Der Funktionsumfang ist genau derselbe wie beim vorherigen Release 0.1.0.

### Änderungen in 0.2.0

- Von slim-bookworm auf ein Alpine-Basis-Image wechseln
- Python-Requirements mit pip wheel installieren
- DEBUG-Log für Releases deaktivieren
- Bau von Release-Kandidaten unterstützen

## [0.1.0] - 06.10.2023

- Refactoring der Verbindungs-Klassen
- Benutzer-ID beim Start ändern
- MQTT-Topics bei Home Assistant registrieren, selbst bei mehreren Wechselrichtern

## [0.0.6] - 03.10.2023

- aiomqtt auf Version 1.2.1 anheben
- MQTT-Registrierung erzwingen, wenn Home Assistant den Status wieder auf online gesetzt hat
- Ausgabe des Steuerbytes in der TX-Trace korrigieren
- async_stream-Instanzen beim Beenden der Verbindung freigeben

## [0.0.5] - 01.10.2023

- Entity-Icons aktualisiert
- Version beim Start ausgeben
- Vorbereitung auf MQTT-Komponente ungleich Sensor
- MQTT-Ursprung hinzufügen

## [0.0.4] - 30.09.2023

- Mit diesem Patch ignorieren wir die Einstellung `suggested_area` in config.toml, weil sie bei mehreren Geräten keinen Sinn ergibt. In einer späteren Version suchen wir nach einer besseren Lösung, ohne alle Werte wieder in einem Bereich zusammenzuführen.

❗Durch den Wechsel von einem Gerät zu mehreren Geräten in Home Assistant sollte das bisherige MQTT-Gerät nach dem Update auf die Vorabversion „0.0.4“ in Home Assistant gelöscht werden. Danach muss der Proxy erneut gestartet werden, damit die Untergeräte vollständig erstellt werden.

### Neu in 0.0.4

- Mehrere Geräte statt eines Geräts für alle Messwerte in Home Assistant registrieren.
  Jetzt registrieren wir: einen Controller, den Wechselrichter und bis zu 4 Eingangsgeräte in Home Assistant.

## [0.0.3] - 28.09.2023

### Neu in 0.0.3

- Ausführen des Proxy mit Host-UID und -GUID #2 beheben

## [0.0.2] - 27.09.2023

### Neu in 0.0.2

- OpenContainer-Labels in der Dockerfile
- Spannung und Strom der Eingänge an MQTT senden

## [0.0.1] - 25.09.2023

### Neu in 0.0.1

- Logger für Wechselrichterpakete
- SIGTERM-Handler für schnelle Docker-Neustarts
- Proxy als nicht-root-Docker-Anwendung
- Unit- und Systemtests
- Auto-Konfiguration für Home Assistant
- Autarker Inselbetrieb ohne Internet

## [0.0.0] - 21.08.2023

### Neu

- Erster Check-in, das Projekt wurde geboren
