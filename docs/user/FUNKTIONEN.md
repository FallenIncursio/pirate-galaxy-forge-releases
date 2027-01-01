# Funktionen und Editionen

[Ãœbersicht](../../README.md) Â· [Bedienung](HILFE.md) Â· [Ã„nderungen](../../CHANGELOG.md)

Stand: **Core 0.2.0-alpha.52 Â· Enhanced 0.2.0-alpha.128 Â· Spielversion 1002133**.

Core enthÃ¤lt die gemeinsame 64-Bit-Technik, allgemeine Fehlerkorrekturen und
begrenzten Komfort. Enhanced ergÃ¤nzt dieselbe Grundlage um die Forge-OberflÃ¤chen.
Die Tabelle beschreibt den verÃ¶ffentlichten Umfang, keine verworfenen Versuche.

## Technik und gemeinsamer Komfort

| Bereich | Core und Enhanced | GegenÃ¼ber dem offiziellen 32-Bit-Client |
| --- | --- | --- |
| Architektur | 64-Bit-Java und native Bibliotheken, modernisierte AbhÃ¤ngigkeiten | GrÃ¶ÃŸerer nutzbarer Adressraum; keine pauschale FPS-Zusage |
| Grafik | D3D11 als Standard, D3D9 als auswÃ¤hlbarer Fallback | Portierung mit gezielten Grafik- und Ressourcenfixes |
| Darstellung | FPS-Limit bis 240, VSync, HUD-GrÃ¶ÃŸe, FPS/Ping unten rechts | ZusÃ¤tzliche lokale EinstellmÃ¶glichkeiten |
| Bedienung | Verschiebbare Komponenten, Chat-Uhrzeit, Discord-Spielstatus | Komfort ohne Ã„nderung von Serverregeln |
| Clankasse | Stabile Mitgliedsauswahl, BestÃ¤tigung mit EmpfÃ¤nger/Menge und Schutz vor doppelten Zuweisungen | Korrektur einer Sortierungsregression und Absicherung verzÃ¶gerter Anfragen |
| Abbaulizenzen | BestÃ¤tigung von Planet und zusÃ¤tzlicher Menge, Sperre bis zum geklÃ¤rten Serverergebnis; ungeklÃ¤rte AuftrÃ¤ge bleiben lokal gespeichert | Schutz vor versehentlichen Mehrfachzuweisungen, keine automatischen Wiederholungen |
| Ziele | Remnant-Filter, Sirius-Bauplanfarben, Kryonitmenge | ErgÃ¤nzung vorhandener Zielinformationen |
| Einrichtung | Eigener Starter, geprÃ¼fte Updates, Reparatur, ProfilÃ¼bernahme innerhalb der Edition | Getrennte Spielkopie mit eigenen UpdatekanÃ¤len |
| Speicherpflege | Automatische Bereinigung alter Installationen; aktuelle Version und VorgÃ¤nger bleiben erhalten, ebenso Profile und Anmeldungen | Weniger alte Installationskopien ohne Eingriff wÃ¤hrend des Spielbetriebs |
| Diagnose | Live-Logs, Start-/LaufzeithÃ¤ngerdiagnose, CQ-/OTB-Phasen, erhaltene Messwerte vor Prozessende, gezielter Neustart und freiwilliger Bericht | ZusÃ¤tzliche lokale Fehlersuche |
| Audio | Keine nachgeholten verdrÃ¤ngten Einmaleffekte, begrenzte StartverzÃ¶gerung und prioritÃ¤tsgerechte Kanalvergabe | Gezielte Korrektur bei ausgeschÃ¶pften AudiokanÃ¤len |

Gezielte gemeinsame Korrekturen betreffen unter anderem Komponentenstatus,
Missionsdialoge, schnelle Scans, Drohnenslots, Zielvorschauen, Namen und Statusbalken,
Ranglisten/Divisionswechsel, Shop-Vorschauen, HUD-Skalierung, Eingabefokus,
Calon-Reflexionen, die Sichtbarkeit normaler BlasterschÃ¼sse entlang ihrer Flugbahn, nach Sichtpausen und bei Wiederverwendung
sowie Ressourcen- und Materiallebensdauer. VerzÃ¶gerte CQ-/OTB-Fensteraufbauten und
Historienantworten werden bei geschlossenen oder ersetzten Ansichten verworfen. Die Arbeiten an
Schriftatlas, LOD und Vegetation reduzieren wiederholte Arbeit auf Calon.
Ein Teil betrifft Portierungsregressionen; die Liste behauptet keine entsprechenden
Fehler in jeder Version des 32-Bit-Originals.

## ZusÃ¤tzliche Enhanced-Funktionen

| Bereich | ErgÃ¤nzung | Einstellung / Einstieg |
| --- | --- | --- |
| Anzeige-Einstellungen | Acht Themenbereiche, Suche über alle Optionen, ausklappbare Details und gemeinsame Übernehmen-/Verwerfen-Fußzeile für Grafik und Anzeige; bestehende Werte bleiben erhalten | Forge → Anzeige |
| Originalansicht | Temporäre Core-nahe Darstellung mit nativen Ansichten und Effekten; HUD-Layout, gespeicherte Einstellungen und Eingabefixes bleiben erhalten. Nur für die laufende Sitzung, standardmäßig aus. | F9, frei belegbar; Forge → Anzeige → HUD & Widgets |
| Pinganzeige | Signalbalken und Pingwert ein-/ausblenden; FPS-Anzeige rÃ¼ckt nach, passive Diagnose bleibt aktiv | Forge â†’ Anzeige â†’ HUD & Widgets |
| Automatische Clientdiagnose | Enhanced meldet beim Anmelden den Clienttyp und eine wechselnde Pilotenkennung an forge-api.arcenciel.io. Nur der Forge-Entwickler sieht die Zuordnung für die laufende Sitzung. | Forge → Diagnose → Übersicht |
| Bauplanliste | Mehrwortsuche in beliebiger Reihenfolge, Typ-/Bereichs-/Fortschrittsfilter mit originalen Spielbezeichnungen, eigene Bereiche fÃ¼r Events und RDX/Parsec, optionales automatisches Abhaken vollstÃ¤ndiger BPs; stabile Seiten beim Markieren, Vergleich und Einkaufsplan | Forge â†’ BauplÃ¤ne / AusrÃ¼stung; Anzeige â†’ Spielkomfort |
| Bauplanexport | CSV aller gefilterten Treffer, einschlieÃŸlich Teilezahlen, System und Bereich | Forge â†’ BauplÃ¤ne â†’ CSV exportieren |
| Layout-Editor | Forge-Fenster, fÃ¼nf Forge-Anzeigen und sieben native Standardbereiche und Kurzmeldungen sowie Bossleiste und Boss-/Staffel-/Remnant-Zusatzfenster anordnen; Chatleisten-Deckkraft, Suche/Kategorien, individuelle GrÃ¶ÃŸe mit originalen Icons, gekoppelte SeitenmenÃ¼s, Vorschau, Ãœbernehmen/Verwerfen und bestehende Widget-Sperren | Forge â†’ Layout |
| Karten-Zielmarkierung | GrÃ¼nes originales Missionsziel-Symbol am anvisierten Gegner auf der groÃŸen Planetenkarte; standardmÃ¤ÃŸig ein, abschaltbar; GrÃ¶ÃŸe von 50â€“150 % einstellbar | Forge â†’ Anzeige â†’ Karte & Navigation |
| Bauplan-Fundorte | Planet/System, Gegner, bekannte Level und Kartenbereiche mit Gegnerbildern | Forge â†’ BauplÃ¤ne â†’ Fundorte |
| Scanfenster | MÃ¶gliche blaue/goldene BauplÃ¤ne mit eigenem Bestand, einschlieÃŸlich Sirius-Zuordnung; gemeinsame geprÃ¼fte Dropdaten mit der Fundortsuche; begrenzte Wiederherstellung der Anzeige und manuelle Wiederholung | Forge â†’ Anzeige; Giza/Soris/Amarna ausgeschlossen |
| Sirius | Bekannte Quarc-Freigabe und Teilezahlen gelber BauplÃ¤ne; Sortierung und Merkliste | Forge â†’ Anzeige â†’ Karte & Navigation |
| Spielhilfe | Originalhilfe mit GM-Kontakt und Support | Fragezeichen im Forge-Fenster oder Rechtsklick auf F |
| Errungenschaften | Serverabgleich im eigenen Profil, Einzelziele mit Status und kopierbarer Diagnose, Suche, einklappbare Status-/System-/Bereichsfilter und Sortierung; aktive Filter sichtbar, Scrollposition erhalten, goldene Abschlussanzeige | Pilotenprofil â†’ Errungenschaften; unter Anzeige abschaltbar |
| Hangar | Drohnen nach Typ und Aktivierung filtern. Das Symbol neben Filter schaltet die zwischengespeicherte Bestückung ein und aus. Eigene Schiffe und Drohnen suchen, nach Klasse/Technologiestufe beziehungsweise Wirkung/Level filtern; Modell-Komponenten mit originalen Icons und kombinierbarer Auswahl (ohne Zusatzslot, unabhängig von eingebauter Ausrüstung); Schiffsfavoriten fÃ¼r alle Konfigurationen desselben Modells, dauerhafte Drohnenfavoriten pro Typ und Level | Hangarlager; Forge â†’ Anzeige â†’ Spielkomfort |
| Bossleisten | HP, Effekte, bekannte Itemklasse, Schild-/Schutzreserve, Zielwahl per Klick; KÃ¶nigin auch bei alternativer NamensÃ¼bertragung | Forge â†’ Anzeige â†’ Bossleisten |
| Grafikrettung | Ersatzmaterial für geeignete Modelle bei lokalen Shaderfehlern. Nach einem Ausfall der Bildausgabe unter D3D11 ist ein einmaliger Neustart mit D3D9 möglich. | Windows-Starter → Grafikfehler erkannt |
| Bauplanstatistik | Eigene Abschüsse je Gegnerleben, Bodenbestand, Baupläne je Gegnerzeile, ungeklärte Funde, eigene Aufnahmen, Gold, lokale Quote aus eindeutigen Abschüssen, Filter, CSV-Export, Diagnose und Altstand | Forge → Drops |
| Kampfrückblicke | Letzte Treffer und Effekte beim eigenen Abschuss, sortierbare Beiträge und Unterstützung am Remnanten über Orbitwechsel hinweg, Baupläne, Kryonit und eigene Funde | Forge → Drops → Kampfrückblicke |
| Remnant-Fähigkeiten | Optional gemerkte, eindeutig beobachtete Fähigkeiten als zunächst eingeklappte Iconleiste unter den Lebenspunkten; Namen im Tooltip, keine Zeitangaben | Forge → Anzeige → Bossleisten |
| Bossauftritte | Namen und optionale Musik; Remnants nur XC/SC, auÃŸerdem KÃ¶nigin und Sirius-Bosse | Forge â†’ Anzeige â†’ Bossleisten |
| Staffel | Erweiterte HP-/Effektanzeige und Schild-/Schutzreserve mit optionalen Prozentwerten | Forge â†’ Anzeige â†’ Kampf & Staffel |
| Clan-Sperrfrist | Restzeit fÃ¼r das ausgewÃ¤hlte Mitglied aus bereits bekannten Beitrittsdaten; unbekannte Werte bleiben gekennzeichnet | Clankasse â†’ SchÃ¤del-/Gravitonen-/Kryonit-Zuweisung |
| Reparaturfelder | Spieler, PvE und feindliche Spieler getrennt: Original, leicht/stark reduziert, Kontur; PvP-Felder optional rot | Forge â†’ Anzeige â†’ Kampf & Staffel |
| Komponenten | Eigene Tasten, Reichweitenmarkierungen und Zeitanzeige als Zahl oder Kreis. Ein kurzer Rechtsklick sperrt oder entsperrt eine Schiffskomponente. Ein Schloss markiert den gesperrten Slot. | Forge → Anzeige → Komponenten / Forge → Tasten |
| Quantensprung | Reichweitenkreis, dezente Richtungsspitze und Kartenprognose sind standardmäßig aktiv. Die Spitze weicht dem HUD aus. Forge prüft den Platz und die Steigung am Ziel einschließlich Reichweitenbonus. Weiterflug mit gehaltener Vorwärtstaste separat schaltbar. | Forge → Anzeige → Komponenten |
| Tasten & Maus | Suchbarer Editor, zwei Belegungen pro Aktion, direkte Eingabeaufnahme, KonfliktauflÃ¶sung, ProfilÃ¼bernahme und wiederholbare Komponententasten sowie Schutz bei offenen Aktivierungsanfragen; gehaltene und neu gedrückte Aktionen bleiben beim Bedienen normaler Fenster und Filter aktiv, Texteingaben und modale Dialoge haben Vorrang | Forge â†’ Tasten |
| Kampfansicht | Orbitalschlaghinweise mit geschätztem Schutz- und LP-Verlust bei großen Remnant-Treffern, HP-Warnschwelle, rote BildschirmrÃ¤nder | Forge â†’ Anzeige â†’ Kampf & Staffel |
| Remnants | Beutekarten und VariantenbestÃ¤nde, ergÃ¤nzte Warte-/HP-Anzeigen, lokale Kampfberichte | Remnant-Anzeige / Forge |
| OTB | Lokale AktivitÃ¤tswerte und Warn-Countdown mit Testvorschau | Forge â†’ Anzeige â†’ HUD & Widgets |
| Gravitonen | Beobachteter Drop oder geschÃ¤tzter Countdown im sechsten Slot | Forge â†’ Anzeige â†’ HUD & Widgets |
| Reisekosten | NÃ¤chster niedrigerer Hypersprungpreis mit Countdown und gÃ¼ltigem Mitgliedschaftsrabatt | Reisefenster; Forge â†’ Anzeige â†’ Karte & Navigation |
| Sammeln | GroÃŸe Energiekugel markieren, Kryonitstatistik, Drohnen-LevelzeitschÃ¤tzung | Forge â†’ Anzeige â†’ HUD & Widgets / Spielkomfort |
| Kriegswertung | KW-Tracker, letzte Gutschriften, Kategorien, Verlauf und CSV | Forge â†’ Anzeige â†’ HUD & Widgets |
| Updates | Lokale Historie, Hinweis auf signierte neue Enhanced-Versionen während des Spiels, leuchtendes F und einmalige Meldung | Forge → Updates und Anzeige → Meldungen & Discord |
| Booster | Originalsymbole am Radar mit Status und Restlaufzeit im Tooltip, Modussperren und Countdown für den Antriebsoptimierer | Anzeige → HUD & Widgets und Layout → Booster |
| Discord-AktivitÃ¤t | Aktive Mission, StaffelgrÃ¶ÃŸe, Teilnahme an einer Orbitalen Schlacht und optionales Planeten- oder Systembild mit Vorschau und getrennten Freigaben | Forge â†’ Anzeige â†’ Meldungen & Discord |
| Meldungen | Native PG-Leiste, Alle / Nur wichtige, Testmeldung | Forge â†’ Anzeige â†’ Meldungen & Discord |
| Anpassung | Statusfarben, eigene Sounds/Musik und lokale Antriebsspuren mit Farbverläufen, einstellbarer Länge, getrennten Säumen, 3D-Vorschau mit Bremsmanöver und Designfavoriten | Forge → Anzeige / Audio / Antrieb |
| Legierungen | 27 Legierungen mit Familien-/Farbfilter vergleichen und vorÃ¼bergehend oder dauerhaft nur lokal am eigenen Schiff anzeigen | Forge â†’ Legierungen |
| Gravitonen-Statistik | Eigene Funde mit ausgerüsteter A036, Originalsymbole, Stundenrate, letzte 60 Minuten, Farmmessung und sieben Tage je Pilot. Ansicht und Verlauf bleiben bei Orbitwechsel und Tod erhalten | Forge → Anzeige → HUD & Widgets / Layout → Gravitonen-Statistik |
| Locator-Drohnen | Ortungsdrohnen mit Sofortscans beim Wechsel, Scanzeit pro Kachel und Kartenmarkierungen, die nach Wiederbelebung und Orbitwechsel erhalten bleiben | Forge → Anzeige → HUD & Widgets / Karte & Navigation; Layout → Locator-Drohnen |

Die Originalhilfe bleibt in Core erhalten. Enhanced verwendet den Forge-Einstieg.
Core enthÃ¤lt keine versteckt aktivierbaren Enhanced-Module.

## Was die Anzeigen aussagen

- Bauplan-Fundorte und Drops sind Referenzzuordnungen, keine garantierten Drops oder Live-Spawnmeldungen.
- Unbekannter Bestand bedeutet nicht null. Unbekannte Zeit, Reserve oder Quarc-Freigabe wird nicht erfunden.
- OTB-Warnungen beschreiben lokale Beobachtungen; die Serverwertung bleibt unbekannt.
- Der Gravitonen-Countdown ist eine lokale SchÃ¤tzung und kann frÃ¼here unbeobachtete Drops nicht rekonstruieren.
- Kartenmarkierungen verÃ¤ndern keine Gegner, Reichweiten oder Serverentscheidungen.
- Die verworfene Schiffskonfigurations-/Erstcache-Ansicht und ein automatischer Kryonit-Drohnenwechsel gehÃ¶ren nicht zum verÃ¶ffentlichten Umfang.

KamerabhÃ¤ngige Terrainhelligkeit, einzelne Ruckler sowie weitere native Grafik-/AbsturzfÃ¤lle
bleiben offene Untersuchungen. Wine/macOS, zusÃ¤tzliche GPUs und LangzeitlÃ¤ufe sind
keine vollstÃ¤ndig bestÃ¤tigten Plattformabnahmen. Forge ist ein inoffizieller Alpha-Client.

## Enhanced-Bildqualität

Separate Auflösung/Qualität, FPS/VSync, Hintergrundlimit, MSAA, Texturfilter,
Modelldetails, Schatten, Farben, Renderauflösung, Wasser und Kamerabewegung.
Bei Modelldetails hält **Ultra (Original)** die originalen hohen Detailstufen länger
sichtbar als **Hoch**; dabei kann die Grafiklast steigen. **Spielvorgabe** folgt
weiterhin den Spieleinstellungen. Bestehende Auswahlen bleiben erhalten.
Alle Seiten verwenden eine gemeinsame Live-Vorschau mit Übernehmen/Verwerfen;
der Status prüft aktive Rendererwerte und tatsächlich gezeichnete Bildnachbearbeitung.
Temporale Glättung ist experimentell; DLSS und Raytracing sind nicht verfügbar.
Einzelheiten und Grenzen stehen in der [Enhanced-Hilfe](HILFE.md).

Enhanced sichert die Rettungsmeldung nach Wiederverbindung ab und beendet alte
Folgeaufträge an Dosen-/Wiederbelebungsgrenzen. Rettungskosten, Ziele und
Abklingzeiten bleiben serverseitig bestimmt. Wartende, aktive und ausblendende
Rettungsmeldungen werden gemeinsam abgeglichen: eine gültige Anzeige bleibt erhalten,
Duplikate und alte Löschaufträge werden entfernt. Fehler beim HUD-Abgleich starten
den Todesübergang nicht erneut.

Enhanced gleicht die native Eroberungs-Teamliste beim Aufbau und während der
sichtbaren Ansicht höchstens einmal pro Sekunde mit bereits empfangenen
Teilnehmerdaten ab. Verspätete Teams und einzelne Mitglieder werden ergänzt,
doppelte Zeilen verhindert und fehlgeschlagene Zeilen begrenzt erneut geladen.
Darstellung, Punkte, Sortierung und unveränderte Widgets bleiben erhalten;
zusätzliche Spielserver-Abfragen entstehen nicht.

Enhanced zeigt unter Diagnose → Berichte lokale Kompatibilitätsdaten und eine datierte Herstellerreferenz. Spielbasis, Forge-Version, Java und Renderer werden getrennt ausgewiesen; Gerätekennungen und Schlüssel werden nicht exportiert. Die Anzeige bestätigt keine Spielserver-Verbindung.

Enhanced prüft die Bildqualität pro Frame über wiederverwendete Zahlenpuffer.
Unveränderte Forge-Tabs verwenden ihre bereits ermittelte Schriftanpassung erneut;
häufige Layout-Geometrieabfragen vermeiden temporäre Java-Hilfsobjekte.
Unter **Forge → Diagnose → Aufnahmen** steht eine freiwillige **Langzeitaufnahme · 90 min**
für FPS-, Speicher- und Ressourcenverläufe bereit; kurze Ruckleraufnahmen können
parallel laufen. Der schleichende Erebos-FPS-Abfall bleibt bis zur Langzeitabnahme offen.

Enhanced kann **leere Reiseziele ausblenden**: Jupiter, Neptun, Uranus, Bantia und
Caliris verschwinden aus Sternkarte, Ortsliste und Auswahl samt Umlaufbahnen und
grünen Verbindungen. Die Option unter **Anzeige → Karte & Navigation** ist
standardmäßig aktiv. Aktueller Aufenthaltsort, laufende Reisen, Sonderziele und
unbekannte neue Orte bleiben erhalten; die Reiselogik wird nicht verändert.
