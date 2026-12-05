# Sicherheitsrichtlinie

[English](SECURITY.md) · [Deutsch](SECURITY.de.md)

## Unterstützte Versionen

Dieser Fork folgt der Linie `0.17.x` von `tsun-gen3-proxy`. Sicherheitskorrekturen erhält das
jeweils letzte Release dieses Forks; ältere Tags bleiben nur aus historischen Gründen erhalten.

## Sicherheitslücke melden

Bitte **kein** öffentliches Issue für ein Sicherheitsproblem anlegen.

Nutze die vertrauliche Meldung über GitHub Security Advisories:

<https://github.com/Ebenhoeh80/tsun-gen3-proxy/security/advisories/new>

Bitte angeben:

- eine Beschreibung des Problems und seiner Auswirkung,
- die betroffene Komponente (Proxy, Web-Dashboard, Home-Assistant-App, MQTT-Verarbeitung),
- eine Schritt-für-Schritt-Anleitung zum Nachstellen,
- Version (`app/.version`) und Betriebsart (Docker Compose oder Home-Assistant-App),
- Proof-of-Concept-Code oder Logs mit entfernten Geheimnissen.

Füge niemals MQTT-Zugangsdaten, Wechselrichter-Seriennummern, öffentliche IP-Adressen oder
Tokens in ein Issue, einen Pull Request oder einen öffentlichen Advisory-Entwurf ein.

## Was du erwarten kannst

- Bestätigung innerhalb von 7 Tagen.
- Eine Bewertung und, falls bestätigt, einen Fix in einem Patch-Release.
- Nennung im Advisory und Changelog, wenn du genannt werden möchtest.

## Geltungsbereich

Im Geltungsbereich:

- der Proxy und sein Web-Dashboard in `app/src/`,
- die Home-Assistant-App-Definition in `ha_addons/`,
- MQTT-, Modbus- und AT-Befehl-Verarbeitung,
- die Docker- und Release-Konfiguration in diesem Repository.

Nicht im Geltungsbereich:

- Schwachstellen in der Firmware von TSUN-Wechselrichtern oder -Speichern (bitte an den Hersteller melden),
- Schwachstellen in Upstream `s-allius/tsun-gen3-proxy`, die auch Upstream betreffen (bitte dort melden;
  dieser Fork übernimmt den Fix),
- Probleme, die einen bereits kompromittierten Host oder physischen Zugriff voraussetzen.

## Bekannte Exposition

Das Web-Dashboard hat keine eigene Authentifizierung. Im Docker-Betrieb ist es standardmäßig an
`127.0.0.1` gebunden; die Home-Assistant-App nutzt Ingress. Lies vor dem Veröffentlichen den
Abschnitt „Sicherheit des Web-Dashboards“ in [README.de.md](README.de.md).
