# Diagnose und Hilfe bei Start- und Spielproblemen

[Übersicht](../../README.md) · [Installation und Reparatur](INSTALLATION.md) · [Datenschutz](DATENSCHUTZ.md)

## Nach längerer Spielzeit sinkt die Bildrate

Starte auf der Oberfläche eine Langzeitaufnahme. Bleibe für einen Vergleich
auf demselben Planeten und wiederhole nach etwa 40 Minuten einen Abschnitt mit
ähnlich vielen Gegnern, gleichem Blickwinkel und denselben Grafikeinstellungen.
Vergleiche ruhige Abschnitte und Gefechte getrennt. Ein Orbitwechsel beginnt
einen neuen Messabschnitt.

Die Aufnahme zählt lebende computergesteuerte Einheiten und für den Piloten
sichtbare Gegner aus bereits vorhandenen Umgebungslisten. Sichtbar bedeutet
hier im Spiel erkennbar. Ein Gegner kann außerhalb des Kamerabilds liegen.
Die Aufnahme trennt außerdem bestätigte Fähigkeiten, Effektwechsel, die
Verarbeitung der Oberfläche und unter Direct3D 11 die Zeit bis zur Bildausgabe.
Fehlende Stichproben sind kein Nachweis für eine leere Szene.

## Spielfenster verschwunden und Prozess läuft weiter

Wenn der Enhanced-Starter unter Windows einen passenden schweren JVM-Fehler
mehrfach erkennt und der Spielprozess weiterläuft, erscheint **JVM-Fehler erkannt**.
Wähle **Diagnose speichern**, bevor du neu startest. Mit **Weiter warten** bleibt
der Prozess geöffnet. Nur ein ausdrücklich gewählter Neustart oder das Beenden
stoppt den betroffenen Prozess. Eine normale Beendigung während der Prüfung
hat Vorrang. Forge übernimmt Fehlercode, Modul und Offset in die Diagnose.
Die Datei `hs_err_pid…log` bleibt lokal und wird nicht automatisch angehängt.

## Ladebildschirm vor der Anmeldung

1. Im Starter **Diagnose** öffnen. Ist er ausgeblendet, Forge erneut öffnen, das Forge-Symbol im Windows-Infobereich doppelklicken oder **Forge – Diagnose** im Startmenü wählen.
2. Bei sichtbarem Hänger **30 Sekunden aufnehmen** wählen und die Aufnahme abwarten.
3. **Diagnose speichern** erstellt einen Bericht. Über **Bericht senden** lässt er sich nach eigener Bestätigung mit einer Problembeschreibung übermitteln.

Bei Problemen mit dem Quantensprung speichere den Bericht kurz nach dem Flug.
Die Datei **quantum-leap.json** enthält bis zu 32 lokale Sprungverläufe dieser
Sitzung. Sie zeigt die Bestätigung, relative Zeitpunkte und die Bewegungsaktionen
bei Auslösung und Landung. Eine gehaltene Vorwärtstaste kann etwa bei gleichzeitiger
Maussteuerung von der Korrektur ausgeschlossen sein. Der Bericht trennt Anflug und
Sprungversatz, Grundreichweite und Modifikatoren sowie angezeigte Farbe und aktuelle
Prognose. Bei vorhandenen Geländedaten enthält er die relativen Hindernisabstände
und die Prüfdauer. **raster** zeigt den Zustand der Hinderniskarte. **legacyBlocked**
und **rgbBlocked** vergleichen die Anzahl der vom ursprünglichen Farbvergleich
und von Forge erkannten Sperrfelder. **bonusSensitive** zeigt an, ob bei erhöhter
Reichweite ein Hindernis bis in den möglichen Landebereich reicht. **heightStatus**
und **heightAgeMs** beschreiben die letzte passende Höhenmessung. Die übrigen
Höhenwerte sind relativ zum Start oder zum vorigen Messpunkt.
**displayReason** bezeichnet den Grund der sichtbaren Farbe beim Auslösen,
**reason** die aktuelle Kartenprüfung. **landing-band** warnt vor wenig Platz,
**side-clearance** vor seitlichen Hindernissen und **height-steep** vor einer
steilen Landefläche. **confirming** wartet auf die zweite Messung. **lastWallGap**
ist der Abstand vom letzten gesperrten Messpunkt zum Ziel in Spieleinheiten.
**landingStep** und **landingSpan** messen Stufen und Höhenunterschiede direkt
an der Landestelle. **hudShifted** zeigt an, ob das HUD die Spitze verdrängt hat.
**shortGreen** markiert eine deutlich zu kurze Landung bei
grüner Anzeige. Die Einträge enthalten weder Namen noch absolute Kartenpositionen.
Ein fehlender Zeitpunkt hat den Wert −1. Eine Prognose ist keine Serverzusage.

Erneutes Öffnen des Starters erzeugt keinen zweiten Spielclient. **Live-Logs** zeigen
den technischen Startverlauf. Eine intern gemeldete Loginbereitschaft beweist nicht,
dass der Ladebildschirm sichtbar verschwunden ist. Die Diagnose bleibt deshalb verfügbar.

Bei länger ausbleibendem Fortschritt bietet der Starter Hilfe an. **Weiter warten**
erhält den laufenden Start. **Neustart** und **Reparieren und neu starten** beenden
den zugehörigen Client; vorher offene Arbeit beziehungsweise eine laufende Spielsitzung beachten.

## Spiel hängt oder Fenster ist verschwunden

Die Starterdiagnose bleibt nach der Anmeldung verfügbar. Ihre Übersicht unterscheidet
einen laufenden, beendeten und nicht ermittelbaren Prozess. **Spiel neu starten**
beendet nach Bestätigung ausschließlich den zu diesem Starter gehörenden Client.
Profile, Einstellungen und gespeicherte Anmeldedaten bleiben erhalten.

Wenn länger als 45 Sekunden keine neuen Render-Lebenszeichen eintreffen, bietet
der Starter Hilfe an. Ein minimiertes Spiel löst diese Hilfe nicht automatisch aus.
Ein beendeter Grafikthread wird auch dann protokolliert, wenn Java noch weiterläuft.
Vor dem Neustart lässt sich die vorhandene Diagnose speichern; eine neue Aufnahme
ist dafür nicht erforderlich. Der Starter beendet einen Hänger nicht eigenmächtig.

## Grafikfehler, Ruckler oder Abstürze

Für eine verwertbare Beschreibung genügen:

- Forge-Version und gewählter Renderer, D3D11 oder D3D9.
- Zeitpunkt und Ort: vor Anmeldung, Serverwahl, Planet oder bestimmte Aktion.
- Was sichtbar passiert und ob es sich wiederholen lässt.
- Der freiwillig exportierte Diagnosebericht; bei Rucklern möglichst eine Aufnahme in der betroffenen Szene.

Enhanced bietet zusätzlich **Forge → Diagnose** im Spiel. Ein einzelner hoher
Heapwert oder ein Java-Fehlereintrag belegt noch keine Ursache für einen FPS-Abfall
oder einen nativen Absturz. Screenshots und Aufnahmen ergänzen den Bericht.

Für einen schleichenden FPS-Abfall bietet Enhanced unter **Diagnose → Aufnahmen**
die **Langzeitaufnahme · 90 min**. Sie erfasst einmal pro Sekunde Leistung und
Speicher. **Fehler markieren** hält den Zeitpunkt fest; **Ruckler · 30 s** kann
parallel Details aufnehmen. **Aufnahme beenden** stoppt beide Aufnahmen. Unter
**Berichte → Bereinigten Bericht speichern** wird der lokale Verlauf exportiert;
die kurzen Rucklerdateien bleiben über **Letzte Ruckleraufnahme öffnen** erreichbar.
Es erfolgt kein automatischer Upload. Für einen Vergleich nach Möglichkeit
dieselben Einstellungen nutzen und anschließend den Wechsel in den Orbit markieren.
Ein hoher Heapwert allein beweist kein Speicherleck.

System- und GPU-Speicher liest Forge im Hintergrund. Bei einer verspäteten
Messung siehst du im Bericht das Alter des letzten verfügbaren Werts.
Die Langzeitaufnahme erfasst unter D3D11 bis zu acht einzelne Bilder pro
Sekunde für Sichtprüfung, Schatten, Partikel und Renderwarteschlangen.
Sie unterscheidet laufende, ruhende und zeitverzögerte Effekte. Herkunft,
Alter und Art des übergeordneten Knotens werden als Gruppen gezählt.
Für 35 bekannte Vorlagen mit Farbtexturen zählt Forge leere Effekte nach
Vorlage. Unbekannte Vorlagen fallen in eine Sammelgruppe. Zusätzlich
unterscheidet die Aufnahme zwischen geladenen und ausstehenden Farbtexturen,
Szenenwechseln von Effektknoten und wiederverwendeten Vorschaubildern.
Bei 3D-Vorschauen zählt sie Kamerawechsel, tatsächlich gezeichnete externe
Bilder und übersprungene Cachezugriffe einschließlich Größenänderungen.
Ein übersprungener Cachezugriff bedeutet keinen Bildausfall.

Der bereinigte Bericht enthält in `scene.json` unter `preview_targets` die
Sitzungszähler für erzeugte und freigegebene Vorschaubindungen, regulär
geschlossene Fenster, ungültige Zuordnungen, abgewiesene Generationen,
Wiederherstellungen, verhinderte Zugriffe und Ausnahmen. Der letzte auffällige
Vorgang nennt die Ansicht, den Arbeitsschritt und den Grund. Bei Ausnahmen
wird nur die Fehlerklasse erfasst. Eine Wiederherstellung zählt die alte
Bindung als freigegeben und die neue als erstellt. Reguläre Schließvorgänge
sind kein Hinweis auf einen Absturz.
Individuelle Objektnamen, Adressen und Positionen werden dabei nicht erfasst.
Die Aufnahme zeigt auch, wie viele Effekte mit festem Zeitschritt pausieren
und weshalb andere weiterlaufen. Sie zählt ungefähr alle 30 Sekunden die
Windows-Handles des eigenen Clients nach Typ, darunter Ereignisse, Dateien
und Threads. Fenster- und Grafikobjekte stehen getrennt daneben. Die Prüfung
läuft im Hintergrund und speichert weder Handlewerte noch Dateinamen.
Bei fehlender Unterstützung steht dort −1. Ein Anstieg allein belegt noch
keinen Ressourcenverlust.
Hinzu kommen Zeiten für Oberfläche, Szenenaufbau und den ersten Hauptdurchgang
der Weltansicht. Die GPU liefert ihre Zeitstempel verzögert. Ohne gültiges
Zeitstempelpaar kann die Aufteilung in drei Teilzeiten entfallen.
Die kurze Ruckleraufnahme hat während ihrer Laufzeit Vorrang.
Ein fehlender GPU-Messwert ist mit -1 gekennzeichnet.
Vergleiche bei gleicher Kamera und ähnlichem Gefecht jeweils zwei Minuten
am Anfang und gegen Ende. Markiere den Übergang in den Orbit getrennt.

In Enhanced enthält die lokale Aufnahme **Ruckler · 30 s** in `scene.csv`
auch die Zeit für HUD, Bossleiste, Staffel, Komponenten, Treffer, Orbitalwarnungen,
Reparaturfelder und die Vorschau der Antriebsspuren. Die Geländeberechnung ist
in der Zeit für Orbitalwarnungen enthalten. Die Werte sind in Nanosekunden
angegeben und können sich überschneiden. Unter D3D11 enthält `gpu_render_ns`
die GPU-Zeit des Renderabschnitts, sofern sie bereits verfügbar ist. Der Wert
`-1` bedeutet, dass keine Messung vorliegt, auch bei D3D9. Für diese zusätzlichen
Werte speichert Forge keine Namen oder Positionen.

In derselben Datei zählen `buddy_icons` und `message_icons` die angeforderten
Symbole. Die jeweiligen `*_icon_hits` zählen bereits passende Texturen.
`buddy_text_hits` erfasst unveränderte Beschriftungen, `stale_icons` verworfene
Ladeantworten und `message_updates` Aktualisierungen der Meldungsliste.
`target_fits`, `target_fallbacks` und `target_fit_ns` beziehen sich auf die
Größenberechnung der Zielanzeige. Das Laden des Layouts wird weiterhin in
`frames.csv` gemessen.

Bei `memory_sample=1` enthält die Zeile eine im Hintergrund erfasste
Speicherstichprobe. `memory_delay_ns` gibt den Abstand zur Anforderung an.
Vergleiche privaten Prozessspeicher, Arbeitssatz, Java-Heap, direkte und
eingeblendete Puffer sowie lokalen und nicht lokalen GPU-Speicher getrennt.
Einige Werte überschneiden sich. Forge fordert höchstens eine Stichprobe pro
Sekunde an. Bei `resource_sample=1` kommen höchstens alle fünf Sekunden
Bestände für Texturen, Meshes und Materialien hinzu. `*_complete=0` kennzeichnet
unvollständige Zählungen. Unverfügbare oder übergelaufene Bytewerte erhalten
`-1`. Die Ressourcenverwaltung liefert Schätzwerte. Für den belegten
Grafikspeicher nutze die gesonderten GPU-Werte, sofern verfügbar.
Für längere Vergleiche empfiehlt sich die Langzeitaufnahme mit wiederholtem
Szenenwechsel und dem Heapwert nach der Speicherbereinigung.

Enhanced ergänzt im Layoutbericht Zähler für Tab-Anpassungen, wiederverwendete
Ergebnisse, Textmessungen, neu erkannte Fenster und Geometrieabfragen. Sie helfen,
UI-Arbeit bei Ruckleraufnahmen einzuordnen; allein belegen sie keine Rucklerursache.

Bei Grafikaufnahmen erfasst die gemeinsame Diagnose begrenzte Zustände aktiver
normaler Blasterschüsse: Größe, Richtung, Sichtbarkeitsgrenzen und letzte Übergabe
an den Renderer. Das belegt noch keine tatsächlich sichtbaren Bildpunkte.
Die Aufnahme erzeugt keine zusätzlichen Renderdurchläufe oder Serveranfragen.

Bei verspäteten oder mehrfach gehörten Schussgeräuschen nimmt die gemeinsame
30-Sekunden-Rucklerdiagnose zusätzlich begrenzte Audiowerte in `audio.json` auf.
Enhanced erfasst dieselben Werte auch in der normalen Diagnoseaufnahme.
Nach einigen Schüssen eine kurze Schusspause einlegen. Gemessen werden belegte
Kanäle, verdrängte oder verworfene Effekte und wartende Fortsetzungen.
Das ist keine Tonaufnahme und kein Beleg dafür, welches Geräusch tatsächlich
zu hören war; es werden keine zusätzlichen Serverabfragen ausgelöst.

Für die Enhanced-Reisekosten-Vorschau enthält der Export zusätzlich eine begrenzte
Historie von Preis, Reisezeit, Mitgliedschaftsfaktor und ausgeblendeten Zuständen.
Es werden dafür keine zusätzlichen Serveranfragen ausgelöst und keine Kontodaten erfasst.

Bei Enhanced-Reparaturfeldern erfasst der Export die drei Darstellungsstufen,
die Rotmarkierung sowie Zähler für Spieler, PvE, PvP und unbekannte Absender.
Damit lässt sich zwischen fehlender Spielerzuordnung und Darstellungsfehlern
unterscheiden. Spielernamen und Spielerkennungen werden dabei nicht gespeichert.

Bei fehlenden Enhanced-Bossleisten den Gegner nach Möglichkeit anvisieren und
den Bericht exportieren. `bossbar.json` enthält bis zu 32 letzte Zustände der
Erkennung, einschließlich Anzeigemodus, Namensquelle und Ablehnungsgrund.
Diese bleiben innerhalb der Sitzung auch nach einem Despawn erhalten. Nur
bekannte interne Spielkennungen werden übernommen, keine Spielernamen,
Objektkennungen oder zusätzlichen Serverabfragen.

Die Bossleisten-Diagnose zählt unter `icon_bindings` erneuerte Bildzuordnungen und
unter `presentation_resets` zurückgesetzte HUD-/Texturzustände. Diese skalaren
Zähler helfen bei fehlenden Symbolen nach erneutem Landen; sie enthalten keine
Widgetadressen, Bossnamen oder Spielerkennungen.

Bei fehlender Zielauswahl nach einem Klick auf Name oder Lebensbalken den Bericht
exportieren. `bossbar.json` (Format 3) enthält unter `selection` begrenzte Zähler:
`requested` zählt abgeschlossene Klicks, `selected` die bestätigte lokale Zielauswahl
und `already_selected` unverändert beibehaltene Ziele. Weitere Zähler unterscheiden
veraltete Klicks, Szenen-/Zielwechsel, nicht mehr wählbare Gegner, gesperrte UI sowie
fehlende oder nicht reagierende Zielwähler. Die Bestätigung prüft Zielmarkierung,
Kampfziel und originales Zielpanel; sie ist keine Serverbestätigung. Keine Namen,
Objektkennungen oder Klickverläufe werden gespeichert.

Bei aktivierter Beobachtung von Remnant-Fähigkeiten ergänzt `remnant-abilities.json`
begrenzte Zähler für Aktivierungen, Schüsse, Löschungen und ungeklärte Zuordnungen.
Bis zu 32 technische Komponenten-/Vorlagensignaturen helfen bei fehlenden Icons.
Der Bericht enthält keine Namen, Boss-IDs oder Zeitverläufe und wird nur beim
manuellen Export geschrieben. Eine fehlende Zuordnung ist kein Einsatznachweis.

Bei aktivierter OTB-Anzeige und OTB-Diagnose zeichnet Enhanced außerdem Phasenwechsel,
die letzten Countdown-Sekunden und das Ende der lokalen Zuordnung auf. Verwendet
werden bereits empfangene Modelle, keine zusätzlichen Serverabfragen. Die
Serverwertung und der Grund eines serverseitigen Abbruchs bleiben unbekannt.

## Grenzen und Daten

Berichte werden nicht allein durch das Aufzeichnen versandt. Der Startbericht
enthält begrenzte technische Zustände; gemeldete interne Fehler werden getrennt
nach Java- und verfügbaren nativen Daten betrachtet. Vor dem freiwilligen Senden
den angebotenen Umfang prüfen. [Weitere Angaben](DATENSCHUTZ.md).

Kamerabhängige Terrainhelligkeit, einzelne Ruckler und weitere native Grafikfehler
bleiben offen. Eine erfolgreiche Prüfung auf einem Rechner ist keine vollständige
GPU-, Wine-/macOS- oder Langzeitabnahme. Die [Versionsberichte](../../CHANGELOG.md)
führen die jeweils bestätigten Prüfungen auf.

Bei Sandboxie sind kurze Boxpfade wichtig: zu lange umgeleitete Socket-Pfade können
einen irreführenden Verbindungs-/Firewallfehler verursachen.

Ressourcen-Downloads melden Weiterleitungen und Fehler als begrenzte Zähler mit
HTTP-Status, Protokoll und festen Hostkategorien. Vollständige URLs und
Abfrageparameter werden dafür nicht in den Diagnosebericht übernommen.

### Ressourcen beim Start und bei Fensterwechseln

In Enhanced enthält `resource-health.json` die Zähler der aktuellen Sitzung.
`buddy_online_hidden` und `buddy_offline_hidden` zählen getrennt, wie oft Forge
einen Online- oder Offline-Hinweis der Freundesliste ausgeblendet hat. Wiederholte
Meldungen desselben Zustands und Gebietswechsel erhöhen diese Zähler nicht.
Sie enthalten keine Namen, Texte oder Zeitpunkte.
`https_upgrades` erfasst die sichere Umstellung bekannter Downloadadressen.
`optional_404` zeigt das reguläre Ende der nummerierten Sprachpakete. Eine fehlende
Pflichtdatei bleibt unter `http_404` sichtbar. HTTP-Zähler zählen einzelne Antworten.

`dictionary` und `assets` fassen abgeschlossene Ladevorgänge zusammen. Sie zeigen
Wiederholungen, Erfolge nach erneutem Versuch (`recovered`), Fehlschläge und die
gesamte sowie die längste Dauer in Mikrosekunden. Bei parallel geladenen Dateien
kann die Summe länger als der Spielstart sein. Bei `assets` zählen auch Cachetreffer.

Der Bericht unterscheidet geschlossene Fenster und den noch fehlenden Ladetitel
von einem nach dem Laden weiterhin fehlenden Titel (`title_missing_after_load`).
Er enthält dafür weder Pfade und Adressen noch Personen- oder Kontodaten.

`closed_windows_skipped` entspricht dem bisherigen Zähler `closed_windows`.
`window_restores_skipped` zählt davon die beim Wiederherstellen ausgelassenen
Fenster. Sie sind registriert, aber im Moment geschlossen.

`window_open_requests` zählt Öffnungsversuche. `window_already_open` erfasst
Fenster, die beim Klick oder nach dem Warten auf das Layout bereits offen waren.
`window_open_success` zählt erfolgreich geladene und geprüfte Fenster.
`window_open_failed` erfasst Ladefehler und fehlende oder falsche Fenster nach
dem Laden. `window_stale_requests` zählt überholte Aufträge, etwa nach einem
Szenenwechsel. `window_open_aborted` fasst verworfene Aufträge und Ladefehler
zusammen. Laufende Aufträge können noch ohne Ergebnis sein.

`window_show_checks` zählt die Sichtprüfungen unmittelbar nach dem Nachladen
von Shop und Ruhmeshalle. `window_hidden_after_show` zählt weiterhin
ausgeblendete Fenster, `window_transparent_after_show` Fenster ohne positive
Deckkraft. Beide Werte können sich überschneiden. Das vorübergehende
Ausblenden während des Ladens zählt nicht mit. Die Prüfung verändert das
Fenster nicht und erfasst keine Inhalte.

`minimap_initialized` zählt eingerichtete Karten. `minimap_skipped_orbit` zählt
Situationen außerhalb einer Planetenoberfläche, `minimap_skipped_mode` die
Kampfmodi ohne Karte. Beides ist regulär. `minimap_missing_required` zeigt an,
dass die erwartete Karte oder ihr Bild fehlte. `minimap_cleanup` erfasst das
Freigeben einer aktiven Karte beim Verlassen der Szene oder des Modus.

`target_observers_registered` und `target_observers_removed` zählen An- und
Abmeldungen der Zielschilde. Solange Ziele angezeigt werden, können die Werte
abweichen. `target_updates_discarded` zählt verworfene Aktualisierungen,
`target_animations_cancelled` die darin enthaltenen abgebrochenen Animationen.
`target_shield_missing_active` und `target_health_missing_active` zeigen, welcher
Balken bei einer aktiven Abfrage fehlte. Das sind keine Zähler eindeutiger Ziele.

Unter `messages` zählt `buffered` während des HUD-Wechsels zwischengespeicherte
Meldungen und `replayed` nachgeholte Anzeigen. Bei mehr als 32 ausstehenden
Meldungen weicht jeweils die älteste (`evicted`). `stale` erfasst überholte
Aufträge und beim Verbindungs- oder Pilotenwechsel verworfene Einträge.
`missing_required` erfasst eine fehlende Nachrichtenliste nach der Registrierung
einmal je HUD. Der Bericht enthält weder Meldungstexte noch Pilotendaten.

Unter `dialogue` stehen Objektregistrierungen (`type_1`) und Antworten auf
Clientanfragen (`type_3`). `bursts` zählt abgeschlossene Intervalle mit mehr als
100 Nachrichten. `peak` ist der höchste dabei beobachtete Zählerstand. Das
nächste Paket schließt das Intervall ab. Die Werte sind daher keine exakten
Nachrichtenraten. Für `max_ms` zählt die längste zusammenhängende Folge
erhöhter Intervalle von jeweils 900 bis 1500 ms. Pausen unterbrechen die Folge.
`warnings` zählt ab dem dritten aufeinanderfolgenden erhöhten Intervall eine
Warnung pro Folge. Eine Spitze allein belegt keinen Paketverlust.

`tracking_configured` zeigt, ob Startangaben zum Spieltracking oder ein
Applet-Kontext vorlagen. Der Wert bestätigt keine erfolgreiche Verbindung.
`tracking_events_skipped` zählt Ereignisse im inaktiven Modus. Die Angaben
selbst werden nicht in den Bericht aufgenommen.

### Abbaulizenzen

Der Enhanced-Export enthält `mining-assignments.txt`: Anzahl bestätigter, erledigter,
abgelehnter und ungeklärter Vorgänge sowie lokaler Sperren und Fehler. Beide Editionen
halten Zustandswechsel in der Laufzeitdiagnose fest. Das lokale Auftragsjournal mit
Identitäten wird nicht exportiert. Zusätzliche Serverabfragen und Wiederholungen: keine.

## Anzeige-Einstellungen (Enhanced)

`display-settings.txt` enthält einen auf dem HUD-Thread erfassten Zustandsauszug:
Anzahl der Kategorien, Einträge, sichtbaren Zeilen, Listenaufbauten und noch nicht
übernommenen Werte sowie aktive Suche/Bildschirmbestätigung. Inhaltshöhe,
Innenhöhe, Innenabstand, Vorschauart und Scrollbedarf helfen bei Layoutfehlern; die Höhen beziehen sich
auf den logischen Aufbau vor der HUD-Skalierung. Suchtexte und
Profilwerte werden nicht aufgenommen. Bei geschlossenem Dialog steht dort nur
`open=false`. `image-quality.txt` bleibt für Rendererwerte und die Grafikvorschau
zuständig. Die neue Menüstruktur erzeugt keine zusätzlichen Serverabfragen.

## Rettungsmeldung (Enhanced)

`rescue.json` enthält höchstens 128 lokale Ereignisse. Schema 2 ergänzt die zuletzt
auf dem Spielthread beobachteten Anzahlen wartender, aktiver und ausblendender
Rettungsmeldungen, deren Zustand sowie Zähler für Erstellung, Bereinigung und
Wiederherstellung. Fehler nennen nur Phase und Ausnahmetyp; ein ausstehender
HUD-Abbau wird separat ausgewiesen. Namen, Kontodaten und Fehlertexte fehlen.
Die bestehenden kurzen Positionsbeobachtungen an Dosen-/Wiederbelebungsgrenzen
bleiben lokale Modellwerte und belegen keine Serverposition. Keine zusätzlichen
Serverabfragen, automatischen Rettungsanfragen oder Uploads.

## Eroberungs-Teamlisten (Enhanced)

`conquest-roster.json` enthält je Team die lokal empfangene Teilnehmerzahl sowie
fertige, wartende und noch nicht eindeutig zuordenbare Einträge. `received: -1`
bedeutet, dass das Teammodell noch fehlt; `0` ist eine empfangene leere Liste.
Zähler zeigen Zeilenerstellungen, Bereinigungen, Fehler und ausgeschöpfte
Wiederholungen. Höchstens 64 Ereignisse bleiben im Speicher. Namen, Pilot- und
Matchkennungen, Rohdaten und Fehlertexte werden nicht exportiert.
Die Werte stammen vom UI-Thread; der Export liest keine nativen Widgets.
Der Bericht unterscheidet lokal fehlende Daten von fehlenden Zeilen, bestätigt
aber nicht, ob der Server weitere Teilnehmer hätte liefern müssen.

## Sternkartenfilter (Enhanced)

`starmap-filter.json` enthält Katalogversion, Optionszustand und aggregierte Zähler
für Ausblendungen, Listenaufbauten, Umwahlen, abgefangene Maus-/Zielauswahl, Hover und Fehlerklassen.
Es werden keine Namen, Kennungen, Routen, Pfade oder Fehlertexte exportiert.
Der lokale Filter erzeugt keine zusätzlichen Spielserverabfragen. Der Bericht
bestätigt keine Landeberechtigungen und ersetzt keine Ingame-Abnahme.

## Gravitonen-Statistik (Enhanced)

Aktiviere die Gravitonen-Diagnose unter **Diagnose → Spielsysteme**.
Sammle mit ausgerüsteter A036 mehrere Gravitonen, wechsle die Drohne und
fliege in den Orbit. Speichere anschließend einen bereinigten Bericht.
In `graviton-drop.json` (Format 2) ergänzt `hunt` den bisherigen Dropstatus.

- `state`, `equipped`, `measured_ms`, `farm_running`, `equipment_changes`
  und `pauses` zeigen Ausrüstung, Messzeit und Unterbrechungen.
- `hunt_suspend` und `hunt_resume` halten die Zählerstände vor der Unterbrechung
  und bei der Rückkehr fest. Vergleiche `measured_ms` (heute) und `farm_ms`
  (Farm) in beiden Ereignissen. Die Zeit im Orbit oder in der Rettungskapsel
  zählt nicht mit. Beim Tageswechsel beginnt die Tageszeit wieder bei null.
- `view` zeigt `farm` oder `today`, `expanded` den Zustand des Verlaufs.
  `farm_armed` bleibt während einer automatischen Unterbrechung wahr,
  `farm_running` wird erst auf der Oberfläche wieder wahr. Nach manueller
  Pause sind beide Werte falsch. `hunt_view` und `hunt_details` protokollieren
  die Auswahl, `hunt_start`, `hunt_pause` und `hunt_reset` die Bedienung.
- `own_by_type` enthält die im aktuellen Beobachtungszeitraum bestätigten Funde
  für Pyrop, Citrin, Beryll, Jod, Micalite und unbekannte Typen. `inventory_gains`
  zeigt positive Änderungen der fünf bekannten Bestände als Vergleich. Kauf,
  Verbrauch und zeitgleiche Änderungen können den Vergleich beeinflussen.
- `foreign`, `duplicates`, `unassigned` und `skipped` betreffen andere Sammler,
  unterdrückte Wiederholungen, fehlende Sammler und nicht gewertete Aufnahmen.
  `storage_error` zeigt einen lokalen Lesefehler oder Schreibfehler.
- Die Ereignisse `hunt_pickup` verwenden die Typen 0 bis 5 in der genannten
  Reihenfolge. Die Werte sind unabhängig vom Bildindex. `hunt_restore`
  kennzeichnet einen geladenen Zählerstand. Die Statistikdatei selbst und
  die Pilotenkennungen bleiben außerhalb des Berichts.

## Ortungsdrohnen (Enhanced)

Fliege mit einer aktiven A036 bis zum zweiten Scan geradeaus, biege ab und
fliege mindestens bis zum dritten Scan weiter. Öffne die Planetenkarte und
warte möglichst eine direkte Zielmeldung ab. Speichere dann unter
**Diagnose → Berichte → Bereinigten Bericht speichern** den Bericht.
Der Eintrag `locator.json` (Format 6) enthält bis zu 256 Ortungsereignisse.
Eine Ruckleraufnahme ist dafür nicht erforderlich.

- `in_flight_accepted` zählt angenommene Flugmessungen. `grouped` und `range_de`
  zeigen Tausendergruppierung und gelesene Entfernung. Ein Kartenfeld misst 150 DE.
- `lag_ms`, `rtt_used`, `interpolated`, `gap_ms`, `shift_de` und `sigma_de`
  beschreiben Verzögerung, Latenzquelle, Interpolation, Frameabstand,
  Positionskorrektur und geschätzte Messunsicherheit.
- `reason` erklärt Zuordnung, Fortschritt, Ablauf oder Ablehnung. `flight_gap`
  bezeichnet eine unsichere Zuordnung bei einem Sprung oder einer Zeitlücke.
  Die Diagnose enthält Slot, Stufe, Scanabstände, Zeitwertänderungen,
  Dreiecksqualität, Restfehler und Suchradius. `target_delta_de` vergleicht die
  Schätzung mit der Mitte des direkt gemeldeten Feldes. −1 bedeutet, dass der
  Vergleich fehlt.
- `map_enabled`, `map_visible` und `map_state` unterscheiden die Einstellung,
  eine geschlossene Karte und tatsächlich gezeichnete Markierungen.
  `fault_phase`, `error_type` und `fault_count` grenzen lokale Fehler ein.
  Ein Fehlerereignis enthält die betroffene Anzeige, den Slot und soweit bekannt
  die Quellzeile. Das Widget und die Karte können unabhängig neu aufgebaut werden.

- `session_reset_reason`, `tracks_preserved` und `tracks_restored` zeigen den
  letzten Szenenwechsel und die Anzahl der gesicherten und wiederhergestellten
  Messreihen. `marker_removed_reason` benennt den letzten Löschgrund.
  `orbit_entries`, `landings` und `confirmed_deaths` unterscheiden Orbit,
  Landung und einen belegten Schiffsverlust. Eine Ladepause allein zählt
  nicht als Abschuss.
- `stash_detected` zählt beobachtete eigene Treffer am Versteck, `stash_destroyed`
  die erkannten tödlichen Treffer. `stash_matched_slot` gibt die Drohnennummer
  an, bei fehlender oder mehrdeutiger Zuordnung steht dort null.
  `stash_reconciled` zählt zusätzlich erkannte eigene Abschüsse aus der
  lokalen Trefferstatistik. Eine Zuordnung erfordert weiterhin genau einen
  passenden Slot.
- `timers` enthält je Drohne `cooldown_remaining_ms`, `cooldown_source` und
  `first_scan_delay_ms`. −1 bedeutet, dass der Zeitwert noch fehlt.
  `early_scan_recovered` zählt nachgeholte Entfernungsmeldungen beim Landen.

Für einen Rückkehrtest mit abgeschalteter Drohne in den Orbit fliegen, erneut
landen und die Karte öffnen. Dasselbe nach einer Wiederbelebung prüfen. Nach
einem eigenen Abschuss eines Geschenkverstecks die gelbe Kachel und den
Wechsel auf Grau beobachten und den Bericht speichern.

Für einen Wechseltest kurz vor dem erwarteten Scan die Drohne wechseln und nach
der nächsten Meldung exportieren. Bei längeren Versuchen zwischendurch speichern.
Der Zeitwert `ms` bezieht sich bei nachträglichen Zuordnungen auf den Eingang.
`delay_ms` gibt die Dauer bis zur Entscheidung an. `switch_ms` ist der Abstand zum
Wechselbeginn und kann bei früher empfangenen Meldungen negativ sein.

- `type` nennt die Meldungsart. `from` und `to` bezeichnen den bisherigen und
  angeforderten Slot, `seen` die letzte bekannte aktive Drohne. Null bedeutet
  keine eindeutige Slotnummer. `route` beschreibt den gewählten Zuordnungsweg.
- `on_sent_ms`, `on_ack_ms` und `confirmed_ms` geben die Zeit vom Klick bis
  zum Aktivierungsauftrag, zur erfolgreichen Antwort und zur Bestätigung des
  aktiven Slots an. −1 bedeutet, dass der Schritt noch fehlt. `native_switch`
  kennzeichnet einen Wechsel über die ursprüngliche Drohnenbedienung.
- `activation_pairs` zählt über den bestätigten Wechsel zugeordnete frühe
  Meldungen mit `route` gleich `activation_pair`. `duplicate_targets` zählt
  unterdrückte Wiederholungen desselben Zielfelds. `switch_unresolved` zählt
  abgelaufene Zuordnungen, `retired_messages` zurückgestellte Meldungen zu
  einem bereits abgelösten Ziel.
- `before_switch` zählt nachgeholte Meldungen des alten Slots vor der Aktivierung.
  `buffered` zählt zurückgestellte Meldungen, `pending` noch offene und `recovered`
  nachträglich angenommene. `unresolved` markiert erfolglose Zuordnungen nach
  Ablauf der Frist. Eine Pufferzeile und ihre spätere Entscheidung sind ein Scan.
- `stale_snapshot` und `overflow` zählen bereits am Eingang fehlende oder zu alte
  Positionsdaten sowie ungültige oder überzählige Nachrichten. Bei Häufungen
  protokolliert der nächste Bericht den letzten dieser Gründe und die Zähler.
  `discarded` betrifft verworfene Einträge nach der Aufnahme in die Warteschlange.

Es werden keine Koordinaten, Energiemuster, Namen, Rohmeldungen oder Zugangsdaten
aufgezeichnet. Die Diagnose bleibt bis zum Export im Arbeitsspeicher.
