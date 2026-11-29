# Daten und freiwillige Berichte

[Zurück zur Übersicht](../../README.md)

## Lokale Spieldaten

Forge verwendet eine getrennte Spielkopie. Die Originalinstallation bleibt unverändert; ihre gespeicherten Anmeldedaten werden nicht übernommen.

Bewusst in Forge gespeicherte Anmeldedaten werden lokal mit Windows DPAPI geschützt und an das Windows-Benutzerkonto gebunden. Forge-Einstellungen und der lokale Spielstand der zuletzt verwendeten Forge-Version werden bei Updates übernommen. Gelöschte Anmeldedaten werden nicht aus älteren Versionen wiederhergestellt.

In Enhanced lädt die Bauplanansicht den eigenen Profilstand über die vorhandene Spielabfrage nach. Solange dieser Tab geöffnet ist, erfolgt die nächste Aktualisierung fünf Sekunden nach Abschluss der vorherigen Anfrage. Außerhalb dieses Tabs läuft die automatische Aktualisierung nicht.

Der Remnant-Kampfbericht in Enhanced erfasst erst nach **Remnant-Aufnahme starten** beobachtete Kampfdaten mit lokalen Pilotenkennungen. **Remnant-Aufnahme beenden** speichert den Bericht als `remnant-kampfbericht.html` im Forge-Datenordner. **Remnant-Bericht öffnen** öffnet den gespeicherten Bericht. Die Auswertung bleibt lokal.

## Freiwillige Aktivitätszählung

Die Zählung ist standardmäßig **aus**. Bei Zustimmung sendet Forge während des Spiels alle zwei Minuten eine zufällige Installationskennung und die Version per HTTPS.

Der Zähler speichert eine HMAC-Kennung, die Version und die letzte Aktivität. Er erfasst keine Spielkonten, Spielernamen, Hardware- oder Standortdaten. IP-Adressen werden für die Verbindung benötigt, vom Zähler jedoch nicht protokolliert. Einträge verfallen nach sieben Tagen ohne Meldung.

Die Teilnahme lässt sich jederzeit über **Pirate Galaxy Forge - Einstellungen** ausschalten. Gezählt werden teilnehmende Installationen, nicht alle Spieler.

## Freiwillige Fehlerberichte

**Erst der Klick auf „Bericht senden“ überträgt einen Absturzbericht an das Forge-Team.** Der Bericht kann Fehlercode, Forge-Version, Build-Prüfsumme und die eigene Beschreibung enthalten. Aus einem passenden lokalen Speicherabbild können zusätzlich Bibliotheks- und Buildkennungen sowie relative Fehler- und Aufrufstellen übernommen werden.

Das Speicherabbild selbst ist separat und standardmäßig **abgewählt**. Es kann private Speicherinhalte enthalten.

Rohlogs, lokale Pfade und absolute Speicheradressen werden nicht als Metadaten mitgesendet. Die Serverberichte sind privat und werden nach 14 Tagen gelöscht. Diese Frist löscht keine lokalen Kopien auf dem eigenen Rechner.

Lokale Diagnoseaufnahmen werden nicht allein durch das Aufzeichnen an das Forge-Team übertragen. Die [Diagnoseanleitung](DIAGNOSE.md) beschreibt Live-Logs und lokale Berichte; die mitgelieferte `DIAGNOSE.txt` ergänzt die technischen Aufnahmen.

## Discord-Spielstatus

Enhanced zeigt bei geöffnetem Discord standardmäßig „Pirate Galaxy“ mit Logo und Spielzeit an, sofern Discord deine Aktivitäten teilen darf. Unter **Forge → Anzeige → Meldungen & Discord → Discord-Spielstatus** lässt sich die Anzeige ausschalten. **Aktivität und Staffel** ergänzt die aktive Mission, die Staffelgröße oder die eigene Teilnahme an einer Orbitalen Schlacht. **Missionstitel** und **Ort** sind getrennte Freigaben. **Ortsbild anzeigen** sendet mit der Ortsfreigabe zusätzlich einen Bildschlüssel zum aktuellen Planeten oder System. Bei bestehenden Profilen bleibt die bisherige Freigabe für Spiel und Ort erhalten. Neue Angaben sind zunächst ausgeschaltet.

Core bietet seinen Discord-Spielstatus in der zusätzlichen Anzeigegruppe der Spieleinstellungen an. Dort blendet **Spiel und Ort** das aktuelle Spielgebiet ein. Der Core-Spielstatus ist standardmäßig aus. Die Anbindung überträgt keine Pilotennamen, Chattexte oder Koordinaten.

Die Anbindung verwendet die lokal geöffnete Discord-App; eine zusätzliche Kontoanmeldung in Forge ist nicht nötig. Die Sichtbarkeit steuerst du auch über Discord.
