# Enhanced bedienen

[Übersicht](../../README.md) · [Alle Funktionen und Vergleich](FUNKTIONEN.md) · [Installation](INSTALLATION.md) · [Diagnose](DIAGNOSE.md)

## Wenn das Spiel beim ersten Start wieder verschwindet

Der Starter prüft das Spielarchiv vor dem ersten Bild. Windows-Benutzernamen
mit Umlauten und internationalen Zeichen kannst du beibehalten. Die Prüfung
gilt für Direct3D 11 und Direct3D 9.

- **Datei gesperrt** – Warte, bis die andere Anwendung die Datei freigibt, und wähle **Erneut versuchen**.
- **Zugriff verweigert** – Prüfe die Leserechte für den Forge-Datenordner. Den Pfad findest du im Startmenü unter **Pirate Galaxy Forge - Einstellungen**.
- **Archiv fehlt oder ist beschädigt** – Wähle **Installation reparieren**. Dein Profil, deine Einstellungen und gespeicherten Anmeldedaten bleiben erhalten.

Über **Diagnose speichern** kannst du direkt im Fehlerfenster eine lokale ZIP-Datei
erstellen. Der Bericht hält die Prüfstufe, den Fehlercode und die Information
fest, ob der Pfad Zeichen außerhalb von ASCII enthält. Der Benutzerpfad bleibt
privat. Das Speichern löst keinen Versand aus.

## Forge öffnen und Einstellungen übernehmen

Der **F-/Forge-Knopf** in der oberen Menüleiste öffnet den Dialog.
Unter **Anzeige** findest du acht Bereiche: **Grafik & Leistung**, **HUD & Widgets**,
**Karte & Navigation**, **Komponenten**, **Kampf & Staffel**, **Bossleisten**,
**Spielkomfort** sowie **Meldungen & Discord**. Die Suche durchsucht alle Bereiche,
auch eingeklappte Details. Mehrere Wörter lassen sich kombinieren; beispielsweise
„Remnant Fähigkeiten“ oder „Ultra“. Die Ergebnisliste scrollt, Suche und Fußzeile
bleiben erreichbar. Selten benötigte Details lassen sich mit **+ / −** ausklappen.
Der markierte Bereich links zeigt, wo du bist. Fette Abschnittstitel mit klaren Innenabständen
gliedern die Einstellungen; eine Scrollleiste erscheint nur, wenn der Inhalt nicht
vollständig hineinpasst. **Layout …** am Abschnittstitel öffnet Position und Größe
des zugehörigen Elements. Kleine **Vorschau**-Knöpfe stehen direkt bei der jeweiligen
Einstellung, bei wenig Platz darunter. **Originalansicht · nur diese Sitzung**
wirkt sofort und speichert keine dauerhafte Änderung.

OTB-, Gravitonen- und Discord-Vorschauen verwenden dieselben Spielbuttons und
dieselbe Fußzeile. **Zurück** kehrt zur vorherigen Scrollposition zurück. Die
Discord-Vorschau zeigt ein Beispiel deiner Auswahl; die Einstellungen stehen
einmalig unter **Meldungen & Discord**. Vorschauen selbst speichern keine Werte.

**Übernehmen** und **Verwerfen** gelten gemeinsam für alle Anzeige- und Grafikänderungen.
Die Fußzeile zählt noch nicht übernommene Werte. Ein Bereichswechsel oder eine Suche
behält deinen Entwurf; Schließen verwirft ihn. Abhängige Optionen bleiben sichtbar,
sind bei ausgeschalteter Hauptfunktion aber nicht bedienbar. Ihr gespeicherter Wert
bleibt erhalten. Vorschau- und Layoutknöpfe stehen direkt bei der jeweiligen Funktion.
Layoutänderungen werden weiterhin im Layout-Editor übernommen.

## Bildqualität

**Anzeige → Grafik & Leistung** bündelt Bildschirm, FPS/VSync und Bildqualität.
**Farben und weitere Grafikoptionen** enthält die ausklappbaren Detailregler.
Der Status zeigt, ob der Renderer die Werte übernommen hat; bei einem Fehler
bleibt dieser sichtbar und wird im lokalen Diagnosebericht erfasst.
Spielvorgabe erhält die nativen Einstellungen. Qualitätsprofile setzen MSAA,
Texturfilter, Modelldetails und Schatten gemeinsam; einzelne Werte bleiben anpassbar.
Alle Seiten zeigen Änderungen als ungespeicherte Live-Vorschau, einschließlich
FPS und VSync. **Übernehmen** speichert; **Verwerfen** oder Schließen stellt den
gespeicherten Stand wieder her. Schnelle Reglerbewegungen werden kurz zusammengefasst.
Forge sperrt die von der Vorschau gesteuerten nativen Qualitäts- bzw. Auflösungsfelder.
Andere Spieleinstellungen sowie **OK** und **Abbrechen** bleiben bedienbar.
Der Hinweis auf Forge steht mit Abstand oberhalb der Schaltflächen.
**Spielvorgabe** gibt diese wieder frei. Fensteränderungen müssen innerhalb von
15 Sekunden bestätigt werden, andernfalls wird die vorherige Anzeige wiederhergestellt.
Bei D3D9 kann VSync dafür das Renderfenster kurz neu aufbauen.

Helligkeit, Kontrast, Farbsättigung und Nachschärfung verändern nur das 3D-Bild.
Renderauflösung 150 % berechnet 2,25-mal so viele Bildpunkte,
200 % viermal so viele. Die HUD-Auflösung bleibt erhalten. Höhere Werte benötigen
mehr GPU-Zeit und Grafikspeicher. Wasserreflexionen besitzen eine begrenzte
Aktualisierungsrate; der native Schutz gegen häufigere Berechnungen bleibt bestehen.
Die Dämpfung heller Effekte reduziert helle Bildwerte, sie erkennt keine Blitze.
Schatten benötigen eine Szene mit Schatten; Modelldetails steuern vorhandene
Detailstufen entfernter Modelle. Texturfilter wirken besonders auf schräge Flächen.
Die Diagnose protokolliert die letzten Änderungen und die tatsächlichen Rendererwerte.

Die temporale Glättung ist **experimentell**: begrenzte Historie ohne
Objekt-Bewegungsvektoren, deshalb sind Nachzieheffekte möglich. Bei Kamerabewegung
wird die Historie verworfen. **DLSS und Raytracing sind nicht implementiert**;
die Oberfläche nennt die fehlenden technischen Voraussetzungen. D3D9 kann
MSAA und diese Bildnachbearbeitung nicht kombinieren: MSAA bleibt erhalten,
die Bildnachbearbeitung pausiert mit Hinweis. D3D11 unterstützt die Kombination.
Die Originalansicht neutralisiert Farbkorrektur, Schärfung, temporale Glättung
und Highlight-Dämpfung vorübergehend; die gespeicherten Werte bleiben erhalten.

## Wenn das Bild beim Laden stehen bleibt

Meldet der Windows-Starter **Grafikfehler erkannt**, hat der Spielprozess
die Bildausgabe nach der Anmeldung beendet. Du kannst zuerst **Diagnose
speichern** wählen. Das speichert eine ZIP-Datei auf deinem Rechner.

- **Mit Direct3D 9 starten** steht nach einem Ausfall unter Direct3D 11 zur
  Verfügung. Der Starter beendet dieses Spielfenster und startet dieselbe
  Version einmal mit Direct3D 9. Beim nächsten normalen Start gilt wieder
  deine gespeicherte Grafikauswahl.
- **Normal neu starten** verwendet die bisherige Grafikauswahl.
- **Spiel beenden** schließt nur das betroffene Spiel.

Dein Profil bleibt erhalten. Bei einem längeren Ladevorgang ohne bestätigten
Ausfall kannst du weiterhin warten. Ein einfacher dargestelltes Modell oder
ein fehlender Partikeleffekt kann auf einen abgefangenen Shaderfehler hinweisen.

## Diagnose im Spiel

### Automatische Clientdiagnose

Sobald dein Pilot geladen ist, sendet Enhanced den Clienttyp und eine für diese
Verbindung erzeugte Pilotenkennung über HTTPS an `forge-api.arcenciel.io`.
Die Meldung erfolgt automatisch bei jeder neuen Verbindung. Den Verbindungsstatus
siehst du unter **Übersicht**. Bei einer Störung kannst du weiterspielen.

Der Forge-Entwickler kann den Typ bei der Fehlersuche an sichtbaren Schiffen und
in der Freundesliste zuordnen. Die Kennung entsteht aus Spielserver und Piloten-ID
mit einem neuen Zufallswert. Die Meldung enthält weder den Pilotennamen noch
Chat, Freundesliste oder Zugangsdaten. Der Dienst verarbeitet die IP-Adresse für
die Verbindung und entfernt die Meldung aus dem Arbeitsspeicher, sobald er das
Verbindungsende erkennt. Er führt keinen Verlauf der Sitzungen.

### Weitere Diagnosefunktionen

**Diagnose** steht direkt links neben **Updates**. Die linke Navigation führt zu
**Übersicht**, **Aufnahmen**, **Spielsysteme** und **Berichte**.

- **Übersicht** zeigt die letzten Bildzeitwerte, den Java-Speicher und den
  verfügbaren Ping. **30 s Ruckler aufnehmen** startet die kurze Detailaufnahme.
  Beim Fliegen erfasst sie auch die Wartezeit des FPS-Begrenzers, den Abstand
  zwischen Schiff und Kameraziel sowie lokale Abbrüche von Komponenten.
  Für einen Vergleich dieselbe Strecke mit nahem und weitem Zoom fliegen.
  Bei Flackern oder vielen Gegnern kannst du den Moment mit **Fehler markieren**
  kennzeichnen. Die Datei `scene.csv` im Aufnahmeordner erfasst Explosionsreflexe
  und unter D3D11 auch Licht, Schatten, Partikeleffekte und die Zeichenzeiten
  der Zielvorschauen. Auf Calon lässt sich zusätzlich prüfen, ob das Nachtlicht
  beim Drehen der Kamera sichtbar bleibt. Die Aufnahme enthält keine Bild- oder
  Videodaten.
- **Fehler markieren** setzt bei einer laufenden Aufnahme einen Zeitmarker.
  Ohne Aufnahme sichert Forge die vorhandenen Werte aus bis zu zehn Sekunden.
  Unter **Tasten** lässt sich dafür ein Kürzel festlegen. Die Voreinstellung ist
  unbelegt. Bei aktiver Texteingabe oder einem modalen Dialog bleibt das Kürzel frei.
- **Aufnahmen** bietet zusätzlich **Leistung & Speicher** und **Grafik & Schatten**
  für jeweils 120 Sekunden. Ein Seitenwechsel unterbricht die Messung nicht.
- **Spielsysteme** enthält die OTB- und Gravitonen-Diagnose. Bei Remnant erst
  **Aufnahme beenden** und anschließend **Bericht öffnen** wählen.
- **Berichte** bietet den bereinigten ZIP-Bericht, die letzte Ruckleraufnahme
  und den Diagnoseordner. Der ZIP-Bericht führt Zeitmarken, Version, Renderer und
  den Aufnahmekontext zusammen. Die Dateien bleiben lokal. Darunter stehen die
  installierte Spielbasis, Forge-Version, Java, Renderer und die datierte
  Herstellerreferenz. Die Anzeige prüft lokale Voraussetzungen; sie bestätigt
  keine Verbindung zum Spielserver. Der ZIP-Bericht ergänzt `compatibility.txt`.
  Bei der Gerätekennung wird nur angezeigt, ob eine lokale Datei vorhanden ist;
  Kennungsinhalt, Schlüssel und Fingerprints werden nicht ausgelesen oder exportiert.

Wenn der Einstieg auf einem Planeten oder die Landung hängen bleibt, beendet
Forge die Vorbereitung nach drei Minuten ohne neue Ladestufe, spätestens nach
fünf Minuten in der Warteschleife. Bei einem erkannten Ladefehler kann die
Rückkehr zur Anmeldung früher erfolgen. Im lokalen Bericht steht unter
`scene.json` auch nach einem erneuten Versuch die zuletzt fehlgeschlagene
Ladestufe. Der Bericht enthält keine Namen von Piloten oder Lackierungen.

Für Startprobleme und ein eingefrorenes Spiel ist die Diagnose im Starter
erreichbar. [Diagnoseanleitung](DIAGNOSE.md).

## HUD und Komponentenzeiten

Unter **Anzeige → HUD & Widgets** stehen HUD-Größe und Leistungsanzeige.
FPS und Ping erscheinen unten rechts. Beim Fliegen verwendet die Kamera die
aktualisierte Position deines Schiffs. Die Darstellung reagiert auf die
tatsächliche Bilddauer und begrenzt das Aufholen nach einem verspäteten Bild.
Die ursprünglichen Spieleinstellungen
behalten Sprache, Auflösung, Grafikqualität und Lautstärke.

Unter **Anzeige → Komponenten** lassen sich Aktiv- und Abklingzeiten als Zahlen,
Kreis oder Kreis mit Zahlen darstellen. Eigene Belegungen stehen unter **Forge → Tasten**.
Chat und Texteingaben behalten Vorrang vor Komponententasten.
Halte eine Komponententaste gedrückt, um die Komponente wiederholt zu verwenden.
Das gilt auch für Nummernblock und eigene Tastaturbelegungen. Verfügbarkeit und
Abklingzeit bestimmt weiterhin das Spiel; beim Loslassen endet die Wiederholung.
Gleichzeitiges Fliegen unterbricht das Halten nicht. Außer Reichweite pausiert die
Aktivierung; zurück in Reichweite geht sie bei weiterhin gehaltener Taste weiter.
Chat, Dialoge und Fokusverlust beenden das Halten; danach die Taste neu drücken.
Stirbt das benötigte Gegnerziel oder verschwindet es beim Aufladen, bricht
Forge die noch lokale Aktivierung ab. Andere bereite Komponenten bleiben
benutzbar. Bereits gesendete Aktivierungen und reguläre Abklingzeiten gelten weiter.

### Schiffskomponenten sperren

Klicke kurz mit der rechten Maustaste auf eine Komponente in einem der neun
Schiffsslots. Ein Schloss am Slot zeigt die Sperre an. Weder Mausklick noch
Tastendruck noch Doppelklick auf ein Ziel lösen die Komponente dann aus.
Ein weiterer kurzer Rechtsklick entsperrt sie. Drücke eine gehaltene Taste
danach neu. Leere Slots, Gravitonen und Drohnen sind ausgenommen.

Beim Sperren bricht eine laufende Aufladung dieser Komponente ab. Mit
**Shift + Rechtsklick** brichst du nur die Aufladung ab. Bereits ausgelöste
Effekte und Abklingzeiten laufen weiter.

Beim Verschieben folgt das Schloss der Komponente. Es bleibt auch in der
Originalansicht sichtbar. Alle Sperren enden beim Schiffs- oder Pilotenwechsel,
beim Abmelden oder beim Neustart.

Unter **Forge → Anzeige → Komponenten** ist **Rechtsklick sperrt Komponenten**
standardmäßig eingeschaltet. Schaltest du die Option aus und wählst
**Übernehmen**, werden alle Sperren sofort aufgehoben.

## Quantensprung

Die **Quantensprung-Reichweite** ist bei neuen Profilen und mit diesem Update
eingeschaltet. Wenn du sie unter **Forge → Anzeige → Komponenten** ausschaltest,
bleibt deine Auswahl gespeichert.

Auf Planeten zeigt der Kreis die Reichweite des eingebauten Sprungantriebs.
Bei gleichmäßigem Flug ohne Ziel verschiebt sich der Kreis um den geschätzten
Weiterflug bis zum Sprung. Die kleine Spitze zeigt in Sprungrichtung oder zum
gewählten Ziel. Die umrandete Spitze weicht sichtbaren HUD-Elementen entlang der
Sprungrichtung aus. Fehlt dort Platz, verschwindet sie vorübergehend. Der Punkt
auf der Karte bleibt an der berechneten Position.
Auf der Karte siehst du Kreis, Richtung und geschätzten Landepunkt von oben.

- **Grün** erscheint erst nach wiederholter Prüfung einer freien Landezone.
  Forge prüft die Hinderniskarte, das Gelände und den Platz hinter der Wand.
  Dabei zählt die aktuelle Reichweite inklusive Bonus. Auch hinter breiten
  Wänden oder auf einer anderen Höhe kann die Landezone frei sein.
- **Rot** warnt vor einem blockierten Punkt oder dem Kartenrand.
- **Gelb** kennzeichnet wenig Platz, unsichere Hindernisse, fehlende Daten oder
  eine wechselnde Flugrichtung. Nahe oder bewegliche Ziele können abweichen.
- **Grau** zeigt die Abklingzeit an. Der Server entscheidet über die Landung.

Du kannst Pfeil, Farben und Kartenanzeige einzeln ausschalten.
**Weiterflug bei gehaltenem W** funktioniert unabhängig von der Anzeige, auch
mit deiner eigenen Vorwärtstaste. Der Client aktualisiert das Tastaturflugziel
nach dem bestätigten Positionswechsel. Lässt du los oder steuerst du neu,
hat deine Eingabe Vorrang.

## Clankasse und Sperrfrist

Zuweisungen von Schädeln, Gravitonen und Kryonit bestätigen Empfänger und Menge.
Unter der Mitgliederauswahl erscheint die verbleibende 14-Tage-Sperrfrist, sofern
der Beitrittszeitpunkt vorliegt. „Keine Zeitangabe“ bedeutet, dass dem Client diese
Information fehlt. „Sperrfrist abgelaufen“ ersetzt keine Serverfreigabe; Wochenlimit,
Bestand und Berechtigung gelten weiterhin. Bei unbekanntem Zuweisungsergebnis zuerst
den Bestand prüfen und nicht sofort erneut zuweisen.

## Reisekosten-Vorschau

Während eines interplanetaren Flugs zeigt die zusätzliche Zeile neben dem
Energiepreis den nächsten niedrigeren Hypersprungpreis und die verbleibende
Wartezeit. Gültige Mitgliedschaftsrabatte werden berücksichtigt. Bei kostenlosen
Sprüngen oder fehlender Zeitbasis wird die Zeile ausgeblendet.
**Forge → Anzeige → Karte & Navigation → Reisekosten-Vorschau** schaltet sie ein oder aus.
Der Hypersprung wird weiterhin ausschließlich über den ursprünglichen Knopf ausgelöst.

## Baupläne, Fundorte und CSV

Unter **Forge → Baupläne** kannst du zum Beispiel nach goldenen Bauplänen
suchen, die auf deinem Planeten erhältlich und noch nicht als vollständig
bestätigt sind. Schalte dazu **Gold**,
**Fehlend / ungeklärt** und **Hier erhältlich** ein. Mit **Merkliste**
beschränkst du die Treffer zusätzlich auf deine vorgemerkten Baupläne.

**Suchen und filtern**

- Gib einen Namen oder Typ ein. Mehrere Wörter funktionieren in beliebiger
  Reihenfolge. Die Typen tragen die Originalbezeichnungen des Spiels. Auch
  **Nanitenwolke** und **Angriffsbuff** sowie **Lackierungen** für Farbmuster
  und **Ablenkungsdroide** für Deflexionsdroiden funktionieren als Suchbegriffe.
  Mit **×** löschst du nur den Suchtext.
- **Filter (N)** zeigt die Anzahl aktiver Filter. Ein Klick klappt die Leiste
  ein oder aus. Eingeklappt siehst du die Trefferzahl und eine Zusammenfassung.
  Bei Typ, Fortschritt, Bereich und Variante zeigt die Zahl in Klammern, wie
  viele Treffer die jeweilige Option mit deinen übrigen Filtern ergibt.
  Optionen mit 0 Treffern bleiben sichtbar und erscheinen gedimmt.
- Unter **Alle Varianten** wählst du **Standard**, **Gold**, **Ancient**,
  **Event**, **Remnanten** oder **Unbekannt** für unklare Zuordnungen.
  Gold entspricht „Selten“ im Katalog, Ancient entspricht „Antik“. Auch die
  Suche nach **Standard** schließt Remnanten aus. **Alle Bereiche** enthält
  die Systeme einschließlich **Oort** sowie **Events**, **RDX / Parsec** und
  **Remnant**.
- **Filter zurücksetzen** löscht die Suche, entfernt alle Filter und öffnet
  die erste Seite. Sortierung, Gruppierung und Ansicht bleiben erhalten.
  Beim Markieren oder Aktualisieren bleiben Seite und Auswahl nach Möglichkeit
  erhalten. Eine neue Suche oder Filterauswahl beginnt auf der ersten Seite.

**Fortschritt und Reihenfolge**

- **Fehlend / ungeklärt** zeigt alle Baupläne, deren Vollständigkeit noch
  offen ist. Dazu gehören angefangene Baupläne, bestätigte 0 Teile, ungeklärte
  Sammelstände und Baupläne ohne Profileintrag. **0 / 7** bedeutet, dass dein
  Profil 0 von 7 Teilen bestätigt. Bei **Kein Profileintrag · Teilezahl unbekannt**
  weiß Forge noch nicht, wie viele Teile du gesammelt hast.
- Über der Liste siehst du, wie viele Treffer vollständig oder ungeklärt sind
  und wie vielen der Profileintrag fehlt. Unter der Liste stehen Treffer,
  Gesamtzahl und Seite, zum Beispiel **12 von 80 · Seite 1/2**. Die Pfeile
  sind nur aktiv, wenn du in der jeweiligen Richtung blättern kannst.
- Zur Wahl stehen **Gesamtteile absteigend**, **Name A–Z** und **Wenigste
  fehlende Teile**. Bei der letzten Sortierung stehen Baupläne mit unbekannter
  Teilezahl am Ende. **Nach Bereich gruppieren** wendet die Sortierung innerhalb jedes
  Bereichs an. Lange Namen kürzt Forge mit **…**. Halte den Mauszeiger 450 ms
  über eine Zeile, um den ganzen Namen, den Bereich und den Fortschritt zu sehen.

**Profil und Fundorte**

**Profil laden** aktualisiert deinen Sammelstand. Die Anzeige unterscheidet
zwischen einem laufenden Ladevorgang, einem Fehler und einer Suche ohne Treffer.
Schlägt das Laden fehl, kennzeichnet Forge den letzten verfügbaren Stand.
Fehlt dieser, kannst du das Profil erneut laden.

**Fundorte** zeigt zugeordnete Planeten, Systeme, Gegner und bekannte Level.
Auf dem passenden Planeten lässt sich ein Suchziel auf der Karte vormerken.
Im Orbit oder ohne bekannte Planetenoberfläche liefert **Hier erhältlich**
keine Treffer. Mit **Hier ausschalten** hebst du in **Fundorte** und **Details**
nur die Ortsbeschränkung auf.

Solange du denselben Piloten spielst, bleiben Suche, Filter, Sortierung,
Gruppierung und die Wahl zwischen **Fundorte** und **Details** erhalten.
Das gilt auch beim Schließen des Forge-Fensters, beim Tabwechsel und beim
Ändern der Fenstergröße. Bei aktiven Filtern erscheint beim Wiederöffnen
kurz „Filter dieser Sitzung übernommen“. Beim Pilotwechsel beginnt die
Bauplanliste wieder mit den Grundeinstellungen. Merkliste und Kartenziel
bleiben für den jeweiligen Piloten gespeichert.

Bestätigte vollständige Baupläne werden bei der vorhandenen Profilaktualisierung
automatisch von der Merkliste entfernt. **Anzeige → Spielkomfort → Vollständige BPs
automatisch abhaken** schaltet dies aus oder ein. Ungeklärte Sammelstände bleiben
markiert, der Einkaufsplan bleibt erhalten. Bei wiederholt sammelbaren Bauplänen
zählt der aktuelle vollständige Teilesatz, nicht eine frühere Herstellung.

**CSV exportieren** übernimmt alle gefilterten Treffer über sämtliche Seiten
in derselben Reihenfolge wie in der Liste. Für Variante, Sammelstand, gesammelte,
benötigte und fehlende Teile sowie System und Bereich gibt es eigene Spalten.
Unbekannte Werte bleiben leer. Die Ergebnisanzeige bietet den Exportordner an.
In einer Sandbox bezieht sich dieser Pfad auf deren Dateisicht.

Im Scanfenster erscheinen mögliche blaue/goldene Baupläne mit eigenem Bestand.
Die Anzeige berücksichtigt Sirius-Klassen, lässt Giza, Soris und Amarna aus und
erfindet bei fehlender Zuordnung keine Drops. Die Erweiterung ist unter **Anzeige** abschaltbar.
Nach vorübergehenden Aufbaufehlern wird die Anzeige begrenzt erneut aufgebaut;
bereits ermittelte Drops bleiben für denselben Scan erhalten. Bei einem
anhaltenden Fehler bietet **Erneut versuchen** einen neuen Anzeigeversuch.
Der Spielscan wird dabei nicht erneut ausgelöst. Zähleraktualisierungen erhalten
den gewählten Informationstab und die Scrollposition.
Ein fehlendes oder noch nicht geladenes Bauplan-Icon unterbricht die Liste nicht;
das Symbol wird nach Möglichkeit später ergänzt.

## Kampfrückblicke

Nach deinem Abschuss öffnet **Todesrückblick** über der Rettungsmeldung die
letzten 15 Sekunden deines Schiffs. Die Rettung bleibt unabhängig bedienbar.
**Angreifer** zeigt den tatsächlichen Verlust an Lebenspunkten (LP).
Klicke auf eine Zeile, um die Systeme, Treffer und kritischen Treffer zu sehen.
**Treffer & Heilung** zeigt den zeitlichen Ablauf, **Effekte & CC** die
beobachteten Wirkungen. Die Zeiten sind relativ zum Abschuss. Sich überlappende
Beeinträchtigungen zählen nur einmal. Schildverluste werden nicht als LP gezählt.

Nach einem beobachteten Remnant-Sieg öffnet die Meldung den Kampfbericht.
Klicke auf eine Spaltenüberschrift, um die Piloten zu sortieren. Ein zweiter
Klick kehrt die Reihenfolge um. Der längste Balken entspricht dem höchsten
beobachteten Schaden. Deine Zeile ist grün. Klicke auf einen Piloten für
Systeme, kritische Treffer und erlittenen Schaden.
**Unterstützung** zeigt positive Effekte auf andere Teilnehmer und die beim
jeweiligen Empfänger beobachtete Heilung. Der Client kennt die genaue
Heilmenge des Absenders nicht.
Die Schadensanteile beziehen sich auf alle beobachteten Treffer einschließlich
unbekannter Quellen. Für Schaden pro Sekunde (DPS) zählt die Beobachtungszeit.
Die Staffelansicht verwendet die bekannte eigene Staffel bei der ersten
Zuordnung eines Piloten. Bei mehreren gleichzeitig beobachteten Kämpfen
bleiben Heilung und Unterstützung ohne eindeutigen Bezug offen.

Dein Tod, die Rettung und der Weg über den Orbit löschen den laufenden Kampf
nicht. Bei der Rückkehr zum selben Remnanten zeigt der Bericht die Veränderung
der LP während der Beobachtungspause getrennt. Sie wird niemandem zugerechnet.
Verschwindet der Träger aus der bestätigten Kopfliste oder erscheint ein neuer
mit demselben Namen, endet der vorige Bericht ohne Siegesmeldung.

**Beute** berücksichtigt neue Bodenfunde von kurz vor dem Sieg bis zehn
Sekunden danach. Bereits registrierte Gegenstände können noch nachladen.
Wenn der Client die Daten liefert, siehst du Namen, Varianten und Symbole der
Baupläne. Die Zuordnung im Umkreis ist eine lokale Schätzung. Unklare
Funde bleiben separat. Ein Strich steht für einen noch offenen oder nicht
zuverlässig messbaren Wert.

**Am Boden** zählt beobachtete Funde, auch wenn ein anderer Pilot den
letzten Treffer landet. Für Kryonit mit fehlender Menge bleibt die Zahl der
Stapel sichtbar. **Selbst gesammelt** zählt die Aufnahme durch dein Schiff,
auch nach Ablauf des Zeitfensters in derselben Szene. Gutschriften im Gebiet
während der ersten zehn Sekunden können aus anderen Quellen stammen.
Sie werden getrennt ausgewiesen und gehen nicht in die Bodenmenge ein.

**Forge → Drops → Kampfrückblicke** zeigt die letzten fünf abgeschlossenen
Berichte im Arbeitsspeicher. Mit **<** und **>** wechselst du den Bericht.
Ein laufender Kampf belegt keinen dieser fünf Plätze. Abmelden oder ein
Pilotenwechsel löscht den Verlauf. Unter **Anzeige → Kampf & Staffel** kannst
du Todesrückblick, Remnanten-Kampfbericht und Beute einzeln einstellen.
Alle drei Optionen sind anfangs aktiv. Die manuelle Aufnahme unter
**Diagnose → Spielsysteme** bleibt unabhängig verfügbar.
Der Diagnoseexport enthält in `combat-recap.json` ausschließlich technische Zähler
ohne Pilotennamen, Combat-Log oder Positionsdaten.

## Persönliche Drop-Statistik

Unter **Forge → Drops** wählst du **Sitzung**, **Heute** oder **Gesamt**.
Seit alpha.105 beginnt eine getrennte Messung. **Altstand bis .104** zeigt
die alten Gesamtwerte mit ihren damaligen Einschränkungen. Der Altstand bleibt
unverändert und fließt nicht in neue Quoten ein.

- **Am Boden** zählt aktuell beobachtbare Baupläne im aktiven Gebiet. Auch bei **Heute** und **Gesamt** ist das eine Momentaufnahme.
- **Abschüsse** zählt jeden besiegten Gegner pro Leben einmal. Forge prüft die Quelle, den gemeldeten Schaden und die Lebenspunkte. Zeigt der Treffer schon null Lebenspunkte, kann Forge einen zuvor lebend beobachteten Gegner über denselben Schuss oder im Solospiel über die kurz zuvor beobachtete Zielauswahl zuordnen. Ein Schuss oder das Verschwinden eines Gegners allein reicht nicht.
- **Beim Eintritt** erfasst den beobachteten Anfangsbestand. **Neu gesehen** zählt weitere Sichtungen je Objekt einmal. **BP offen** wird noch geprüft. **Ungeklärt** bleibt als Gebietsfund erhalten, wenn sich keine eindeutige Gegnerzeile bestimmen lässt.
- **Gesammelt** und **Gold gesammelt** zählen bestätigte eigene Aufnahmen auch später und unabhängig vom letzten Treffer.

Planet, Gruppe und BP-Booster filtern die Auswahl. Der Gegnerfilter gilt für
die Tabelle. Über das Scanfenster rufst du den gescannten Gegner direkt auf.
**CSV exportieren** speichert Gebiets- und Gegnerzeilen im lokalen Exportordner
der Bauplanliste. Du siehst dort auch, wie viele Abschüsse noch in Prüfung
sind und wie viele gesammelte Baupläne keinem Gegner zugeordnet sind.
Zwei zusätzliche Spalten zeigen, wie viele Abschüsse Forge bei einem Wechsel
auf null ohne weiteren abgezogenen Schaden und wie viele über den früheren
Zielverlauf erkannt hat. Beide Zahlen sind in der Abschusssumme enthalten.
Die Gegnerzeilen sind Teilmengen der Gebietssummen. Addiere sie getrennt.

**BP** zählt einzelne zugeordnete Baupläne, **Gold** die goldenen darunter.
Die **BP-Quote** zeigt den Anteil auswertbarer eigener Abschüsse mit mindestens
einem Bauplan. **Auswertbar** zeigt, wie viele Abschüsse dafür berücksichtigt
wurden. „—“ steht für fehlende Messwerte oder eine unsichere Nullquote.
Eine positive Quote kann sich auf einen Teil der Abschüsse beziehen.
Die Quote ist eine lokale Schätzung. Die Serverchance ist unbekannt.

Für einen Treffer ohne weiteren Lebenspunktverlust muss der gemeldete
Schaden zum letzten beobachteten Lebenspunktestand passen. Bei konkurrierenden
Angriffen verzichtet Forge auf diese Zuordnung. Für denselben Schuss gilt eine
Grenze von drei Sekunden. Eine alleinige Zielbeobachtung gilt höchstens
1,2 Sekunden und nur im Solospiel. Fehlen die Belege, können Abschüsse fehlen.

Forge prüft die Position vor der Aufnahme mehrfach. Der Suchradius beträgt
**4,0 Kartenkoordinaten** (600 Welteinheiten). Maßgeblich ist die erste Meldung
des Bauplans, auch wenn er erst später sichtbar wird. Forge berücksichtigt
Abschüsse bis zu 1,2 Sekunden davor oder danach. Hat der Beschuss eines Gegners
erst nach der Meldung begonnen, scheidet er aus. Im Solospiel kann eine Meldung
bis drei Sekunden nach dem Abschuss zählen, wenn Gebiet, Gruppe und Booster
gleich geblieben sind. Forge wartet bis zu vier Sekunden auf Sichtbarkeit und
Position. Bereits gezählte Abschüsse bleiben bis zu sieben Sekunden in Prüfung.

Passen mehrere eigene Abschüsse zur **selben Gegnerzeile**, zählt der Bauplan
dort genau einmal. Auch die eigene Aufnahme erscheint in der Zeile. Die
betroffenen Abschüsse bleiben außerhalb der Quote und **Seit BP** bleibt
für diese Zeile im gewählten Zeitraum offen. Bei verschiedenen Gegnerzeilen,
unklarer Herkunft oder unsicherer Position bleibt der Fund ungeklärt.
Die CSV trennt Funde mit eindeutigem Abschuss von Funden nur mit Gegnerzeile
und zeigt die eigenen Aufnahmen aus der zweiten Gruppe separat.

Im lokalen Diagnosebericht enthält **drop-statistics.json** Zähler und bis zu
96 Ereignisse der aktuellen Szene. Eine lokale Nummer je Gegnerleben verbindet
Zielbeobachtung, Beschuss, Treffer und zugeordneten Fund. Die Fundnummer
verbindet die Sichtung mit der Aufnahme. Relative Zeiten, Lebenspunkte, Quellenart,
Entfernungen in Welt- und Karteneinheiten, die Zahl passender Abschüsse und
wegen späteren Beschusses ausgeschlossene Gegner helfen bei der Prüfung.
Die Datei enthält keine Namen, Spielkennungen oder absoluten Koordinaten.
Die Messung verwendet vorhandene Spielereignisse ohne zusätzliche Serveranfragen.

Kryonit stammt aus den erhaltenen Meldungen. Der Energieverbrauch ist aus
Änderungen des Energievorrats geschätzt. Stundensätze erscheinen ab einer
Minute Messzeit. Die Summen bleiben pro Pilot auf diesem Rechner.

## Sirius und Errungenschaften

Beim Öffnen der Sirius-Sternenkarte erscheinen Quarc-Markierungen, Sprungkreis und Prognose erst, wenn die Kamera und die Planeten verfügbar sind. Die Karte selbst öffnet das Spiel wie gewohnt. Beim Schließen der Karte verwirft Forge die Verweise auf die Szene. Gespeicherte Routendaten bleiben erhalten.

Nach einem Abbruch zeigt der Starter an, ob das Spiel bereits beendet ist. Über die Diagnose kannst du den zuletzt erreichten Schritt des Kartenaufbaus lokal sichern. Wenn das Spiel noch hängt, kannst du weiter warten. Vor einem erzwungenen Beenden fragt der Starter gesondert nach.

Öffne mit deinem Clan zunächst die Sirius-Sternkarte. **Forge → Sirius**
zeigt dir anschließend auch außerhalb der Singularität die zuletzt erfasste
Karte mit Zeitstempel. Forge trennt die Daten nach Pilot, Server und Clan.
Beim Wechsel der Enhanced-Sandbox bleiben Karte und Landungen im Profil
erhalten. Ohne gespeicherte Karte oder nach sieben Tagen musst du die
Sirius-Sternkarte wieder öffnen. Neue Planeten kennt Forge erst nach ihrer Beobachtung.

- Ziehe die 3D-Karte zum Drehen. Das Mausrad oder **+** und **−** ändern
  den Zoom. Ein Klick zeigt die Details eines Planeten, ein Doppelklick
  zentriert ihn. **Groß** erweitert die Karte. **Gesamt** kehrt zur zuletzt
  erkannten Ausrichtung der Sternkarte zurück. Fehlt diese, nutzt Forge
  die Standardansicht.
- Der goldene Pfeil markiert das Sprungschiff. Weiß zeigt die Auswahl,
  der grüne Kreis die Sprungreichweite. Wenn das Originalmaterial fehlt,
  verwendet Forge eine Ersatzkugel in der Farbe des Rings.
- Auf Ring 1 bis 4 zeigen grüner Leuchtring und Haken eine abgeschlossene
  Clanmission. Ein fehlender Haken bedeutet, dass kein Abschluss belegt ist.
  Ein blauer Ring kennzeichnet deine eigenen Landungen, ein goldener Kristall
  die Quarc-Freigabe. **Markierungen ausblenden** schaltet die drei Zeichen aus.
  Forge speichert die Historie lokal je Pilot und Server für bis zu 512 Ziele.
  Ein Clanwechsel überträgt keine Clanabschlüsse in deine persönliche Historie.
- Beim Öffnen und mit **Aktualisieren** liest Forge vorhandene Spieldaten.
  Fehlen die Claninformationen, kann einmal pro Minute eine zusätzliche
  Clanabfrage erfolgen. Die Uhrzeit des Kartenstands ändert sich erst mit
  echten Bahndaten. **Berechnet** zeigt die fortgeschriebenen Positionen.
  Nach einer Stunde ist der Stand als alt markiert, nach sieben Tagen verfällt er.
- Verschiebe den Zeitstrahl um bis zu 72 Stunden oder gib eine Ortszeit
  als **TT.MM.JJJJ HH:mm** oder **HH:mm** ein und drücke **Anzeigen**.
  **Jetzt** beendet die Simulation.
- Steht das Sprungschiff im fünften Ring, sucht Forge den frühesten Weg
  über Ring 4 zu einem anderen Ring-5-Planeten mit bekannten Bahndaten.
  **Über Ring 4** und **Ziel Ring 5** zeigen die Stationen der goldenen Route.
  Die Zeiten beschreiben die berechnete Reichweite. Prüfe vor dem Sprung
  zusätzlich Quarc, Schiffsstatus und die Freigabe im Spiel. Der Planer
  löst keine Sprünge aus.

Die Sirius-Karte zeigt bekannte Quarc-Freigaben. Fehlen Daten, bleibt der Status
unbekannt. Gelbe Bauplaneinträge ergänzen bekannte Teilezahlen, etwa **2/6**.
Die Sirius-Erweiterung lässt sich unter **Anzeige → Karte & Navigation** abschalten.

Im **Pilotenprofil → Errungenschaften** stehen Suche, Status-, System- und
Bereichsfilter sowie Sortierung bereit. **Filter** klappt die Auswahlfelder ein und
aus; die Zahl am Knopf zeigt aktive Einschränkungen. Die Listenposition bleibt
dabei erhalten. **Zurücksetzen** entfernt die Filter und stellt die Standardsortierung
her, während Suche und Kategorie bleiben. Die Ansicht wird lokal pro Pilot gemerkt.
Abgeschlossene Einträge behalten die goldene
Medaille. Unter **Forge → Anzeige** lässt sich die Originalansicht wiederherstellen.

### Einzelabschlüsse prüfen

Beim ersten Öffnen der eigenen Errungenschaften gleicht Forge den vorhandenen
Stand mit dem Server ab. **Aktualisieren** wiederholt den Abgleich frühestens
nach 30 Sekunden. Währenddessen kannst du weiter suchen. Bei einer fehlenden
Antwort bleibt der bisherige Stand lesbar.

Öffne das **?** einer Sammlung, um die Einzelziele zu sehen. **Offen** und
**Erledigt** filtern die Liste. **[+]** bedeutet bestätigt, **[–]** offen
und **[?]** unbekannt. Fehlen Einzelwerte, lässt sich aus einem Zähler wie
10 von 15 allein keine Liste der fehlenden Missionen ableiten. Achte auch
auf die Bedingungen für Staffel und Piratenmodus.

Bei widersprüchlichen Zahlen zeigt Forge die Abweichung. **Diagnose kopieren**
übernimmt die Zusammenfassung und die verfügbaren Einträge in die Zwischenablage.
Du entscheidest selbst, ob du sie an den Support weitergibst. Den Fortschritt
schreibt weiterhin das Spiel gut.

## Bossleisten und Staffel

Bossleisten zeigen HP, bekannte Itemklasse und beobachtete Effekte. Ein Klick auf
Name oder Lebensbalken wählt den angezeigten Boss als Ziel; der Hinweis lautet
**Boss anvisieren**. Erneutes Klicken auf denselben ausgewählten Boss behält das Ziel.
Der Wechselknopf **1 / N**, das Ein-/Ausklappen beobachteter Fähigkeiten und die
Effektsymbole behalten ihre eigenen Funktionen. XC und SC können unterschiedliche Farben und eine abschaltbare
Randanimation verwenden; MN/DL erhalten keinen Remnant-Bossauftritt.

Bekannte Schild-/Schutzreserven umhüllen den Lebensbalken blau und nehmen von
rechts nach links ab. Entsprechende Reserven sind auch in der Staffelleiste mit
optionalem Prozentwert sichtbar. Unbekannte Reserven werden nicht als voll ausgegeben.
Die Einstellungen stehen unter **Anzeige → Kampf & Staffel / Bossleisten**.

## Rettung durch andere Piloten

In der eigenen Kapsel zeigt ein grüner Bildschirmrand an, dass Forge die
Materialisierung durch einen anderen Piloten erkannt hat. Bei einem Abbruch
verblasst er. Eine grün-weiße Lichtwelle zeigt die bestätigte Rettung an.
**Anzeige → Kampf & Staffel → Grüner Rand bei Rettung** schaltet die
Rückmeldung unabhängig von der roten Lebenswarnung ein und aus. Die Option
ist anfangs aktiv. Reduzierte Blitze dämpfen den Effekt.

## Schadensvorschau bei Remnant-Orbitalschlägen

Unter **Anzeige → Kampf & Staffel → Warnungen** ist **Schadensvorschau am
Lebensbalken** anfangs eingeschaltet. Sobald du in einer bekannten großen
Remnant-Warnfläche stehst, zeigt dir die untere HUD-Leiste den geschätzten
Verlust. Hellblau pulsiert auf der Schutzspur für Schild und Protektor.
Orange markiert gefährdete LP. Rot warnt vor einer möglichen Zerstörung.
Fängt der Schutz voraussichtlich den gesamten Schaden ab, siehst du nur
die hellblaue Markierung. Kleine Verluste bekommen eine Mindesthöhe,
soweit der gefüllte Balken Platz bietet. Bei reduzierten Blitzen bleiben
beide Markierungen ruhig.

Die Vorschau passt sich an, wenn du aus einem Kreis fliegst, repariert
wirst oder sich deine Schutzreserve ändert. Bei mehreren Kreisen wird
der vorhandene Schutz nur einmal angerechnet. Ohne verlässliche
Schutzwerte rechnet Forge vorsichtshalber ohne Schild.

Unter **Diagnose → Remnant-Aufnahme starten** kannst du den Verlauf lokal
aufzeichnen. Beende die Aufnahme und öffne den Remnant-Bericht. Für jeden
beobachteten großen Schlag siehst du den letzten Stand im Kreis, Schutz und
LP-Prognose sowie den bestätigten LP-Abzug, falls der Client ihn gemeldet
hat. Eine Null bedeutet gemessene null LP, ein Strich einen fehlenden Wert.
Auch bei erneutem Eintritt zählt derselbe Kreis nur einmal. Die Zuordnung
zum Träger bleibt offen, wenn die Quelle nicht eindeutig erkennbar ist.

Der tatsächliche Schaden kann abweichen. Forge nutzt zunächst die gemeldete
Angriffsstärke und lernt lokal aus vergleichbaren eigenen Treffern. Bei
ausgeschalteten Orbitalschlaghinweisen und in der Originalansicht entfällt
die Markierung.

## Reparaturfelder

Unter **Anzeige → Kampf & Staffel** gibt es getrennte Auswahlen für **Spieler**,
**PvE-Gegner** und **PvP-Gegner**. Alle bieten **Original**, **Leicht reduziert**, **Stark reduziert**
und **Nur Kontur**. Stark reduziert entspricht dem früheren Reduziert.

**PvP-Felder rot markieren** färbt Felder feindlicher Spieler optional rot,
auch bei voller Effektstärke mit **Original**. Spieler umfasst die eigenen,
freundlichen und neutralen Felder. Die Einteilung folgt der PG-Spielerbeziehung.

Die neue PvP-Auswahl übernimmt zunächst deine bisherige Spielerstufe; die
Rotmarkierung ist anfangs aus. Neue Profile verwenden Spieler/PvP Original und
PvE Stark reduziert. Bekannte Spielertürme werden ihrem Besitzer zugeordnet.
Bei unbekannter Spielerbeziehung wird kein Rot erzwungen; bei völlig unbekannter
Herkunft bleibt die Darstellung original. Heilung und Reichweite bleiben gleich.

## OTB und Gravitonen

Das OTB-Widget zeigt lokale Aktivitätswerte und einen Warn-Countdown. Die
**Serverwertung bleibt unbekannt**; ein lokaler Aktivitätswert garantiert keine
Belohnung und verhindert keine Sperre. Abschalten und Testvorschau stehen unter
**Anzeige → HUD & Widgets**.

Im sechsten Gravitonen-Slot erscheint ein beobachteter Drop, ein unbekannter
Zustand oder eine geschätzte einzeilige Restzeit. Details stehen im Tooltip.
Ein vor der Beobachtung gesammelter Drop wird nicht rückwirkend erraten.
Einstellung und Vorschau stehen ebenfalls unter **Widgets**.

## Gravitonen-Statistik mit der Ortungsdrohne

Sobald du mit mindestens einer ausgerüsteten **A036** landest, erscheint die
Statistik neben der Locator-Anzeige. Sie zählt jedes Graviton, das dein Schiff
auf der Oberfläche einsammelt. Auch Funde außerhalb eines Geschenkverstecks
zählen. Kaufen, Zuweisen, Verbrauchen und fremde Aufnahmen ändern die Zahlen
nicht. Die Anzahl der ausgerüsteten Drohnen spielt keine Rolle.

- **Heute** zählt die Aufnahmen seit lokaler Mitternacht. Unter den fünf
  Originalsymbolen siehst du die jeweilige Menge. Halte den Mauszeiger über
  eine Sorte, um Namen, Stundenrate, Anteil und letzten Fund zu sehen. Bei
  fehlender Bildzuordnung steht dort zunächst ein Kürzel.
- Die Uhr oben misst die Zeit auf der Oberfläche mit ausgerüsteter A036.
  **Pro Stunde** rechnet die Funde ab einer Minute auf eine Stunde hoch.
  Der Wechsel oder das Ausschalten der Drohne unterbricht die Messung nicht.
  Im Orbit, in der Rettungskapsel oder ohne ausgerüstete A036 pausiert die Uhr.
- Mit **+** öffnest du die tatsächliche Stückzahl der **letzten 60 Minuten**
  und den Verlauf der letzten sieben Kalendertage. Die letzten 60 Minuten
  reichen gegebenenfalls in den Vortag zurück.
- **Start** beginnt die separate Farmmessung. **Pause** hält sie an.
  Mit **Heute** und **Farm** wechselst du die Ansicht. **Farm-Reset** löscht
  nur die Farmmessung. Nach einem Neustart kannst du sie mit **Start** fortsetzen.
- Beim Flug in den Orbit und nach dem Tod bleiben die gewählte Ansicht und
  der aufgeklappte oder geschlossene Verlauf erhalten. Sobald du mit demselben
  Piloten und einer A036 wieder auf der Oberfläche bist, läuft eine gestartete
  Farmmessung automatisch weiter. Eine manuelle Pause bleibt bestehen.
  Beim Piloten- oder Serverwechsel öffnet sich die kompakte Ansicht **Heute**.

Unter **Forge → Anzeige → HUD & Widgets → Gravitonen-Statistik** kannst du
das Widget ausblenden. Die Messung läuft weiter, auch in der Originalansicht
oder bei abgeschalteter Kartenortung. Im Layout-Editor kannst du die Anzeige
verschieben, skalieren und ohne A036 als Vorschau ansehen. Die Werte werden
lokal je Pilot und Server gespeichert. Der geschätzte Dropstatus im sechsten
Gravitonen-Slot bleibt separat.

## Discord-Spielstatus

Unter **Forge → Anzeige → Meldungen & Discord** stehen die Freigaben direkt in der Liste; **Discord-Vorschau** zeigt den Spielstatus.
Wenn **Aktivität und Staffel teilen** aktiv ist, zeigt Discord eine laufende
Mission oder die eigene Teilnahme an einer Orbitalen Schlacht sowie die eigene
Staffel an. **Missionstitel teilen** ergänzt den Namen der aktiven Mission.
**Ort teilen** gibt den aktuellen Aufenthaltsort separat frei. Mit **Ortsbild
anzeigen** kann die Discord-Karte eine Originalvorschau des Planeten oder ein
Systemmotiv zeigen. Ohne
Ortsfreigabe verwendet sie das Pirate-Galaxy-Logo. Die Vorschau verwendet
Beispieldaten. Erst **Übernehmen** speichert und aktiviert die Auswahl.
**Forge → Diagnose → Spielsysteme** zeigt die letzte Rückmeldung der lokalen
Discord-Brücke.

## Meldungen, Statistik und Updates

Forge-Meldungen erscheinen über der Komponentenleiste im PG-Stil. Unter
**Anzeige → Meldungen & Discord** stehen **Alle / Nur wichtige** und eine Testmeldung.
Fehler haben Vorrang; wiederholte Rückmeldungen werden zusammengefasst.

Der KW-Tracker zeigt beobachtete Gutschriften, Kategorien, Verlauf und CSV-Export.
Weitere Widgets bieten Kryonitstatistik, Energiekugelmarkierung und geschätzte
Drohnen-Levelzeiten.

**Updates** steht ganz rechts. Jede Karte zeigt Version, Datum
und eine kurze Beschreibung. **Neuer**, **Älter** und die Auswahl der Versionsreihe
erschließen die gesamte Historie. **Installiert** markiert den aktuellen Client;
**Neu** am Tab verschwindet, sobald der aktuelle Eintrag angezeigt wurde. Historische Daten sind
Veröffentlichungsdaten, **Stand** bezeichnet einen noch vorbereiteten Eintrag.
Die Historie ist im Client enthalten und auch offline lesbar.

### Neue Version während des Spielens

Eine öffentliche Enhanced-Installation prüft bei sichtbarem HUD nach etwa
45 Sekunden und dann alle 15 Minuten den signierten Updatehinweis auf GitHub.
Bei einer neuen Version zeigt **Updates** oben die Versionsnummer an.
Ein Klick auf das leuchtende **F** öffnet diesen Hinweis. Du kannst weiterspielen
und Forge später über den Starter neu starten. Während des Spiels wird kein
Updatepaket geladen. Die Sandbox prüft den öffentlichen Kanal nicht.

Für die Prüfung sendet Forge keine Pilotennamen, Anmeldedaten oder Spielstände.
GitHub erhält bei der HTTPS-Anfrage die übliche Verbindungsinformation einschließlich
der IP-Adresse. **Aus** unter **Anzeige → Meldungen & Discord → Updatehinweise**
unterbindet weitere automatische Prüfungen im Spiel. Die Prüfung im Starter bleibt
davon unabhängig. **Nur Leuchten** lässt die Prüfung aktiv.

### Installierte Neuigkeiten

Bei ungelesenen Neuigkeiten leuchtet und glitzert das **F**. Ein Klick öffnet
direkt den aktuellen Updateeintrag. Zusätzlich erscheint einmal je Version die
native Meldung „Sepp, was steht in den Pirate Galaxy News?“. Unter
**Anzeige → Meldungen & Discord → Updatehinweise** stehen **Leuchten und Meldung**,
**Nur Leuchten** und **Aus** bereit. **Updatehinweis testen** zeigt eine kurze
Vorschau, ohne den Gelesen-Status oder deine Einstellungen zu verändern.
**Nur wichtige** bei Forge-Meldungen unterdrückt die automatische Update-Meldung.

Der frühere Reise-Tab entfällt; gespeicherte Positionsmerker werden nicht gelöscht.
Sirius-Karte, Quarc-Status und Bauplan-Fundorte bleiben separat verfügbar.
Schätzungen und Referenzen sind keine zusätzlichen Serverbestätigungen.

## Hangar durchsuchen

Die Lagerlisten für eigene **Schiffe** und **Drohnen** haben ein Suchfeld. Bei
Schiffen findet es deinen eigenen Namen und die Modellbezeichnung. **Filter**
öffnet Klasse und **Technologiestufe** nach dem aktuell angezeigten Hangarlevel:
Vega, Antares, Gemini, Mizar, Sol (46–55), Sol (56–60), Draconis, Sirius und Tau Ceti.
Die Familiennamen Parsec, RDX und ne0n bleiben über die Suche auffindbar.

Der Stern links neben dem Verkauf markiert bei Schiffen das **gesamte Modell**:
alle Konfigurationen und weitere eigene Exemplare desselben Modells. Bei Drohnen
teilen **derselbe Typ und dasselbe Level** dauerhaft einen Stern, auch nach
Szenenwechsel, erneuter Anmeldung und Updates. Verschiedene Level bleiben getrennt.
Ein im Hangar beobachteter Levelaufstieg übernimmt den Stern für das neue Level;
die bisherige Levelgruppe bleibt erhalten. Favoriten sind nach Pilot getrennt.
Solange die gespeicherten Favoriten noch nicht geladen sind, bleiben Sterne
kurz deaktiviert. Bei einem Speicherfehler erscheint eine Meldung; die bisherige
Markierung bleibt erhalten. Vorhandene zuordenbare Favoriten werden übernommen.
Der Stern neben der Suche zeigt nur Favoriten; **×** leert die Suche.

Drohnen lassen sich nach Wirkung sowie **Noch levelbar** oder **Vollgelevelt**
filtern. **Energie** umfasst Sammelbonus und Kapazität; Mehrfachwirkungen passen
zu jeder betreffenden Kategorie. Unbekannte Level zählen zu keinem der beiden
Levelfilter. Nach dem Installieren bleibt die Liste möglichst beim bisher
sichtbaren Eintrag; am neuen Listenende wird die Position entsprechend begrenzt.

Das **Drohnensymbol zwischen Filter und Stern** blendet die Bestückung ein
und aus. Forge merkt sich die Anzeige. Ausblenden lässt den Filter aktiv.
Die zusätzliche Zeile behält beim Laden ihre Höhe. Forge prüft zuerst die
sichtbaren Schiffe und merkt sich die Daten je Schiffsinstanz bis zum
Pilotenwechsel oder einer neuen Verbindung.

Öffne im **Schiffslager → Filter → Drohnen** die Prüfung der eingelagerten
Schiffe. Wähle einen Zustand und bei Bedarf einen oder mehrere Drohnentypen.
**Anwenden** übernimmt die Auswahl, **Zurücksetzen** leert die Vorauswahl.
Bei mehreren Typen genügt ein passender Typ. Bei **Mit aktiven Drohnen**
muss mindestens eine der gesuchten Drohnen aktiv sein. Die übrigen Hangarfilter
gelten weiterhin.

Der grüne Rahmen kennzeichnet aktive Drohnen. Inaktive Symbole sind abgedunkelt.
Ein Ausrufezeichen kennzeichnet eine leere Drohne. Zeige auf die Symbolreihe
für Name, Stufe und verfügbare Energiedaten. Weitere Symbole fasst Forge bei
Platzmangel zusammen. Der Server liefert Details schrittweise für die jeweilige
Schiffsinstanz. Unbekannte Bestückungen kannst du gesondert filtern und über
**Prüfen** erneut anfragen. Forge wechselt dabei kein Schiff.

Unter **Anzeige → Spielkomfort → Hangar: Suche, Filter und Favoriten** lässt sich
die ursprüngliche Ansicht wiederherstellen. Unbekannte Modelle bleiben in
**Alle** und **Sonstige** sichtbar. Nur die zusätzliche Prüfung der Drohnenbestückung fragt bei Bedarf Schiffsdetails ab.

## Eigene Sounds und Antriebsspuren

Unter **Audio** lassen sich unterstützte eigene Ogg-Vorbis-/WAV-Dateien importieren,
zuschneiden und mit Einzelpegeln verwenden. **Antrieb** bietet lokale Spuren für
das eigene Schiff und zugehörige Drohnen. Diese Vorschauen verändern nicht die
Darstellung bei anderen Spielern. Die originalen Inhalte bleiben Spielbestandteile.

### Eigene Farben für den Antrieb

Unter **Antrieb → Eigene Farben** gestaltest du eine eigene Spur. Die Vorschau
im Fenster zeigt eine Beispielszene mit dem Ingenieur. Das Schiff fliegt,
bremst, hält kurz an und beschleunigt wieder. Wechsle
zwischen heller und dunkler Umgebung, Nah- und Fernansicht sowie zwei Winkeln.
**Vergleich** zeigt die Originalfarbe deiner letzten Katalogauswahl für
die gewählte Form, sonst Blau. Ein weiterer Klick zeigt wieder den Entwurf.

1. Wähle **Uni**, **Zwilling** oder **Tristar** und bei Bedarf eines von acht
   Designs. Der Name bleibt oben sichtbar. Nach Änderungen steht dort zusätzlich
   **angepasst**. Hast du unter **Original** eine der 27 farbigen Spuren ausgewählt,
   kannst du sie mit **Originalfarbe** als Ausgangspunkt übernehmen.
2. Wähle **Düsenfarbe**, **Düsensaum**, **Spuranfang** oder **Spurende**. Ziehe am senkrechten
   Farbstreifen für den Farbton und im Feld für Sättigung und Helligkeit.
   Du kannst auch sechs HEX-Ziffern eingeben, etwa `A855F7` oder `000000`.
   Die beiden Hälften des Verlaufs wählen Anfang und Ende. **Tauschen** kehrt
   den Verlauf um. **Leuchten** regelt den Schein unabhängig von der Düse.
   Änderst du an einer übernommenen Originalfarbe nur Leuchten, Düsenfarbe
   oder Düsensaum, zeichnet das Spiel weiterhin die originale Spur.
   **Feinschliff** öffnet die Regler für Breite, Länge und beide Säume.
   Bei **100 %** übernimmt die Spur die Flugbahn und das Ausklingen der
   Spielspur. Beim Bremsen verblassen ältere Abschnitte mitsamt ihrem Saum.
   Im Stand bleibt das Düsenlicht. Deine Drohne kann noch eine eigene Spur
   ziehen, während sie sich bewegt. Längere Spuren bauen sich im Flug auf.
   Mit **100 %** setzt du Breite oder Länge einzeln zurück.
   Die Vorlage behält deine Feinwerte bei. Klicke neben **Düsensaum** oder
   **Spursaum** auf die Modustaste, um zwischen **Auto**, **Farbe** und
   **Aus** zu wechseln. Auto leitet den Ton aus deinem Design ab. Eine
   Farbänderung lässt einen ausgeschalteten Saum aus. Bei Schwarz hilft
   ein schwacher farbiger Rand, die Spur vor dunklem Hintergrund zu erkennen.
3. **+ Farbe** merkt sich die ausgewählte Farbe. **+ Design** merkt sich
   Spurform, alle Farben, die Reglerwerte und die zugrunde liegende
   Spielspur. So bleibt das Ausklingen beim Laden gleich. Pro Pilot bleiben je sechs
   Favoriten erhalten. Ein siebter verdrängt den ältesten. Klicke auf einen
   Favoriten zum Laden und auf **Entfernen** zum Löschen.
4. **Am Schiff** schaltet die Vorschau am eigenen Schiff ein oder aus.
   **Drohnen** bezieht deine Drohnen ein. Im Flug beeinflussen Geschwindigkeit,
   Perspektive und Hintergrund die sichtbare Länge und Farbe der Spur.
5. **Übernehmen** speichert die aktuelle Form mit ihren Farben und aktiviert
   sie lokal, auch nach einer Landung oder Anmeldung. **Verwerfen** und das
   Verlassen des Editors verwerfen offene Änderungen. Favoriten bleiben
   gespeichert. **Standard** schaltet auf den ausgerüsteten Antrieb zurück.

Bei vermessenen Düsen, etwa am META-SDX Ingenieur oder an der Fußballdrohne,
färbt Forge die Düsenfläche.
Bei anderen Formen setzt Forge das Licht und den weichen Saum direkt an
den jeweiligen Anschluss. Die ursprüngliche Oberfläche bleibt sichtbar.
Andere Spieler sehen weiterhin die echte Ausrüstung.

## Legierungen vergleichen

Unter **Legierungen** neben **Antrieb** stehen 27 originale Varianten aus neun
Familien zur Auswahl. **Familie** und **Farbe** grenzen die Liste ein. Rechts
siehst du die Auswahl am drehbaren Modell deines aktuellen Schiffs. Passende
Schiffsfamilien stehen zuerst; inkompatible Varianten sind deaktiviert. Deine
Lackierung und dein Logo bleiben erhalten. Die Vorschau übernimmt auch die
sichtbaren Waffen deiner aktiven Ausrüstung, sobald die Modelle vorliegen.
Bei manchen Familien ist **Blau** bereits das Grundmaterial. Entspricht
die Auswahl dem aktuellen Aussehen, zeigt die Vorschau einen Hinweis.
Für Gemini Components und Antares Industries / SC gibt es zusätzlich
**Forge-Blau**. Die kräftigere Farbe ist nur auf deinem Gerät sichtbar.
Die ursprünglichen Legierungen bleiben auswählbar.

- **Normal** stellt dein tatsächlich ausgerüstetes Aussehen wieder her.
- **Vorschau** zeigt die Auswahl auch an deinem eigenen Schiff im Orbit oder
  auf dem Planeten. Sie endet beim Schließen oder Verlassen des Tabs.
- **Dauerhaft lokal** speichert die Auswahl pro Pilot und behält sie nach
  Landung und erneutem Login bei. Auf einem Schiff mit anderer Materialfamilie
  bleibt das Original sichtbar; die gespeicherte Auswahl wird nicht verworfen.

Nur du siehst die lokale Änderung. Andere Spieler sehen deine ausgerüstete
Legierung. Die Ansicht kauft oder verbaut nichts und zeigt keinen Besitzstand an.
Die Liste stammt aus den vorhandenen Spielressourcen; zusätzliche Serverabfragen
sind nicht nötig.

## Abbaulizenzen

Prüfe im Bestätigungsdialog den Planeten und die zusätzlich zugewiesenen Lizenzen.
Bis zur Serverantwort bleiben Menge und Zuweisung gesperrt. Ein ungeklärtes Ergebnis
bleibt auch nach einem Neustart gespeichert; Forge wiederholt den Auftrag nicht.
**Status prüfen** zeigt den nächsten Schritt. Eine bewusste Freigabe ist erst möglich,
wenn der empfangene Bestand des betroffenen Planeten die bestätigte Zielhöhe erreicht.
Bei unverändertem Bestand bitte den Support kontaktieren. Eine Klärung weist selbst
keine Lizenzen zu; andere Clanmitglieder und Installationen werden nicht gesperrt.

## Layout von HUD und Fenstern

**Forge → Layout** liegt direkt neben Anzeige. Unterstützt sind das Forge-Fenster,
Kryonit, KW-Tracker, OTB-Aktivität, Leistungsanzeige und Ping sowie sieben native
Standardbereiche: obere Menüleiste, untere HUD-Leiste, Chatverlauf im HUD,
Chatfenster, Staffelansicht, Missionen & Meldungen und Zonenmenü. Die untere
HUD-Leiste bleibt mit Zielanzeige, Aktionsleiste und Minikarte eine Gruppe.
Weitere Fenster und die große Karte folgen später. Funktionsschalter bleiben
unter Anzeige. Ohne eigene Anpassung bleibt das native Layout erhalten.

Die Kategorien **Forge & Widgets**, **Spiel-HUD** und **Spielfenster** grenzen
die scrollbare Liste ein. Chat- und Staffelfenster lassen sich weiterhin an ihrem
nativen Fenstertitel ziehen; die Position wird in derselben Einstellung gespeichert.
Verborgene Fenster werden durch den Editor nicht geöffnet.

**Missionen & Meldungen** und **Zonenmenü** passen jeweils den seitlichen Knopf
und das zugehörige ausgeklappte Panel gemeinsam an. Das Panel folgt dem Knopf
mit festem Abstand. Am Bildschirmrand wird die gesamte Gruppe begrenzt;
Öffnen oder Tabwechsel verschiebt sie nicht. Originale PG-Icons, Rahmen,
Titelzeilen, Tabellen und Klickflächen werden mit der gewählten Größe angepasst.
Geöffnete Auswahllisten folgen dem jeweiligen Fenster. Die Elementliste bleibt
auch bei kleinen Forge-Größen vollständig scrollbar und bedienbar.

**Kurzmeldungen (Spiel & Forge)** fasst die kurz eingeblendeten Meldungskarten
zu einem Stapel zusammen. Standardmäßig folgt er mit Abstand der Chatzeile der
unteren HUD-Leiste. **An HUD-Leiste koppeln** schaltet die Bindung um. Ziehen oder
Ausrichten löst sie automatisch; **Element zurücksetzen** stellt sie wieder her.
Die eigene Größe folgt bei 100 % der globalen Oberflächengröße. Weitere Meldungen
werden oberhalb angeordnet. Im Bildschirmeditor erscheint bei leerem Stapel eine
lokale Vorschau, die keine Spielmeldung auslöst. Native Animationen, Anzeigedauer,
Meldungsdetails und Aktionen bleiben erhalten.

**Bossleiste** umfasst Titel, Lebens-/Schildanzeige, Effekt-Icons und Klickflächen.
Die animierte Boss-Titelkarte folgt derselben Position und Größe; weltgebundene
Effekte und Bildschirmränder bleiben an ihrem vorgesehenen Ort.

**Boss · Weitere Effekte**, **Boss · Effektdetails**, **Staffel · Effektdetails**
und **Remnant · Beutefenster** stehen unter **Spielfenster**. Standardmäßig folgen
sie ihrer Hauptanzeige. Bei eingeschalteter **An Hauptanzeige koppeln** bezieht
sich 100 % auf deren Größe. Ziehen oder Ausrichten löst die Kopplung; dann gilt
die eigene Größe. Zurücksetzen koppelt wieder. Die Platzierung weicht am Rand
auf eine verfügbare Seite aus. Effektzeiten, Scrollen und Beuteseiten bleiben erhalten.
Im Bildschirmeditor erscheint bei fehlendem Inhalt eine ausdrücklich markierte,
lokale Vorschau. Sie erzeugt weder Bossziele noch Spielaktionen oder Serveranfragen.
Die alte separate Missionsanzeige bleibt deaktiviert; dafür gibt es **Missionen & Meldungen**.

Unter **Untere HUD-Leiste → Chat-Hintergrund · Deckkraft** stellst du den
Hintergrund der Eingabezeile von 0 bis 100 % in 5-%-Schritten ein. 50 % entspricht
der bisherigen Darstellung mit etwas dunklerem Eingabefeld. Schrift, Kanalfarben,
Symbole und die geöffnete Kanalauswahl bleiben gut sichtbar. Die Kanalauswahl hat
unabhängig davon einen deckenden Hintergrund. Der Regler gehört zur Vorschau:
**Übernehmen** speichert, **Verwerfen** verwirft die Änderung. Diese Einstellung
betrifft die Chatleiste im HUD, nicht den Chatverlauf oder das separate Chatfenster.

Das **Forge-Fenster lässt sich direkt an seiner Titelzeile verschieben**, ohne den
Bildschirmeditor zu öffnen. Diese normale Fensterbewegung wird sofort gespeichert;
eine noch nicht übernommene Größenvorschau wird dabei nicht mitgespeichert.

Wähle ein Element über Suche/Liste und stelle seine Größe zwischen 50 und 200 %
in 5-%-Schritten ein. 100 % übernimmt die globale Oberflächengröße; bei Platzmangel
begrenzt der Bildschirm die tatsächliche Größe. Links/Rechts/Oben/Unten und
Zentrieren richten das Element aus. Die Vorschau wird erst mit **Übernehmen**
gespeichert. **Verwerfen**, Schließen oder Escape im Bearbeitungsmodus nehmen sie zurück.

**Auf dem Bildschirm bearbeiten** zeigt Auswahlrahmen und eine kleine Werkzeugleiste.
Ziehe den Rahmen zum Verschieben oder den Eckgriff zum Skalieren. Die Auswahl in der
Werkzeugleiste erreicht auch überlappende Elemente. Pfeiltasten verschieben fein;
Einrasten an Kanten/Mitte ist abschaltbar. Fehlende Anzeigen erscheinen als beschriftete
Vorschau. Das Spiel läuft weiter; der Editor fängt Maus- und Tastatureingaben ab.

Die bisherigen Kryonit-/KW-Sperren und gespeicherten Positionen werden weiterverwendet.
**Element zurücksetzen** stellt nur das ausgewählte Element zurück; **Alle Elemente
zurückholen** setzt alle unterstützten Layouts im Entwurf auf erreichbare Standardwerte.
Der bereinigte Diagnosebericht enthält `layout.json` mit Größen, Rahmen und lokalen
Bearbeitungszeiten sowie eine Prüfung der sichtbaren Ausschnitte, ohne Spieler- oder Fenstertexte.

Die untere HUD-Leiste lässt sich mit ihrem sichtbaren Rand bis an den Bildschirmrand
ziehen. Lebens- und Schildbalken sowie Missions- und Remnant-Inhalte werden gemeinsam
angepasst. Auch Drohnenslots, aktive Markierungen und Energiebalken folgen der
Größe, einschließlich des Ein- und Ausklappens. Die Tabs in Missionen/Meldungen und Zonenmenü reagieren auch bei schneller
Klickfolge direkt.

Ein **Rechtsklick auf das Forge-Symbol** oder das **?** neben dem Schließen-Knopf
von Forge öffnet die ursprüngliche Hilfe. Dort kannst du **GM kontaktieren**
oder **Problem melden** wählen. Das Spiel entscheidet, ob ein GM erreichbar ist.
Ist niemand online, zeigt die Spielhilfe den Hinweis zum Support-Ticket.

**Umschalt + Rechtsklick auf das Forge-Symbol** öffnet den Layout-Tab mit einem zentrierten
Forge-Fenster bei 100 % als Vorschau. Damit bleibt die Wiederherstellung auch bei
einer unpraktischen Fenstergröße erreichbar; andere Layouts werden dabei nicht geändert.


## Tasten und Maus belegen

Unter **Forge → Tasten** findest du Spielaktionen mit Suche und Kategorien.
Jede Aktion hat zwei mögliche Belegungen. Klicke eine Belegung an und drücke die
gewünschte Taste, Maustaste oder eine Mausradrichtung. **Esc** bricht die Aufnahme ab.
Der Klick zum Starten der Aufnahme zählt nicht als neue Belegung. **×** entfernt
eine Belegung, **R** stellt die beiden Standardbelegungen dieser Aktion wieder her.

Strg, Umschalt und Alt lassen sich mit Tasten oder Maustasten kombinieren. Eine
allein belegte Modifikatortaste für eine einmalige Aktion löst beim Loslassen aus;
beispielsweise öffnet ein kurzes Strg weiterhin Missionen & Meldungen, eine
Strg-Kombination löst diese Aktion nicht zusätzlich aus. Mausrad eignet sich nur
für einzelne Aktionen, nicht für gehaltene Bewegung oder Kameraaktionen.
Zusätzliche Maustasten stehen zur Verfügung, wenn der Maustreiber sie an das Spiel liefert.

Bei Doppelbelegung kannst du **Ersetzen**, **Tauschen** oder **Abbrechen** wählen.
Tauschen ist nur verfügbar, wenn beide Eingaben zur jeweiligen Aktion passen.
**Übernehmen** speichert alle Änderungen zusammen. **Verwerfen** oder das Schließen
des Forge-Fensters verwirft den Entwurf; beim Wechsel zu einem anderen Tab bleibt
er bis dahin erhalten. **Alle zurücksetzen** stellt zunächst einen Entwurf der
Standardbelegung her. Unbelegte Aktionen sind über ihre bisherigen Menüknöpfe erreichbar.

Die linke und rechte Spielaktion behalten ihre ursprüngliche Bedeutung abhängig
vom Ziel und der Spielszene: Auswahl, Fliegen, Doppelklick und Kamera-Ziehen.
Mausklicks auf Menüs und das Ziehen von Komponenten werden nicht umbelegt.
Chattexte, Dialoge, der Layout-Editor und die Eingabeaufnahme haben Vorrang vor
Spielaktionen. Esc und Betriebssystemkombinationen wie Alt+Tab bleiben reserviert.
Komponententasten wiederholen nur während des Haltens. Es gibt keine Makros,
keinen eingerasteten Dauerfeuermodus und keine zusätzlichen Statusabfragen.

Vorhandene Komponentenbelegungen und die Diagnose-Zeitmarke werden übernommen.
Komponententasten beziehen sich weiterhin auf die sichtbare Position nach dem
Umsortieren. Die HUD-Beschriftung zeigt die aktive Hauptbelegung kompakt an
(M1–M5: Maustasten, C/S/A: Strg/Umschalt/Alt); die vollständige Belegung steht im Editor.
Die ursprünglichen Spielhinweise bleiben ohne zusätzliche Belegungszeile erhalten.
Unter **Anzeige** erläutern Tooltips ergänzende Details, etwa Schätzungen und
unbekannte Werte; selbsterklärende Optionen benötigen keinen zusätzlichen Hinweis.
Bei noch offener Serverantwort wartet dieselbe Komponente auf die Verarbeitung.
Gedrückthalten bleibt aktiv; Wiederholungen werden nicht gesammelt nachgeholt.
Bei ausbleibenden Schüssen trotz Abklinganzeige eine Fehler-Zeitmarke setzen und
unter Diagnose den bereinigten Bericht speichern. Er enthält einen begrenzten
Aktivierungsverlauf mit Aufladungsabbrüchen und Cooldown-Übergängen, ohne
Roh-Tastendrücke oder Spieleridentitäten.

Core verwendet weiterhin seine bisherige Belegung.

## Originalansicht

**F9** schaltet die temporäre Originalansicht um. Alternativ: **Forge → Anzeige → HUD & Widgets → Originalansicht**. Unter **Tasten → Forge & Diagnose** lässt sich die Aktion auf eine andere Taste oder Maustaste legen. Eine bestehende eigene F9-Belegung wird beim Update nicht überschrieben; in diesem Fall bleibt der Knopf verfügbar.

Die Ansicht blendet Zusatzanzeigen aus und stellt native Fenster sowie originale lokale Effekte und Sounds wieder her. HUD-Größen, Positionen, Chat-Deckkraft, Favoriten und andere gespeicherte Einstellungen bleiben erhalten. Eingabe-/Stabilitätsfixes, Diagnose und Discord-Freigaben bleiben aktiv. In der oberen Leiste ersetzt das originale **?** den Forge-Knopf. Linksklick öffnet die Spielhilfe. Mit Rechtsklick auf das **?** kehrst du auch ohne Tastenkürzel zu Forge zurück. Erneutes Umschalten stellt die konfigurierte Ansicht wieder her. Der Modus gilt bis zum Umschalten oder Clientende, auch über Szenenwechsel hinweg. Es bleibt der Enhanced-x64-Client, keine 32-Bit-Emulation.


## Booster am Radar

**Anzeige → HUD & Widgets → Booster anzeigen** ist voreingestellt. Die Symbolreihe
erscheint rechts unten neben dem Radar, bei Platzmangel darüber. Ohne laufende
Booster bleibt sie ausgeblendet. Unter **Layout → Booster** kannst du sie verschieben
und skalieren. Die Symbole lassen Mausklicks durch. Zeige mit der Maus auf ein
Symbol, um Namen, Status und gekaufte Restlaufzeit zu sehen.

- **Aktiv** erscheint in Grün, solange der Booster läuft und Forge keine Sperre erkennt.
- Ein kleines Schloss am Symbol zeigt eine Sperre durch den Spielmodus an.
- Ein abgedunkeltes Symbol mit Countdown zeigt die vorübergehende Sperre des
  Antriebsoptimierers. **~** kennzeichnet eine Schätzung. Beim Wechsel vom
  abgelaufenen Countdown zur aktiven Anzeige leuchtet der Rand kurz grün.
- Ein gelber Rand am aktiven Symbol zeigt die letzten fünf Minuten der Laufzeit.

Forge merkt sich den Ablauf einer laufenden Sperre je Pilot über einen
Szenenwechsel hinweg. Die Zeit läuft während des Ladens weiter. Eine
Zielreparatur allein startet keinen Countdown. Falls der Server seine Wertung
nicht an den Client meldet, kann die Anzeige abweichen.

## Locator-Drohnen und Geschenkortung

Die Schnellansicht erscheint mit einer ausgerüsteten A036. Du findest sie unter
**Anzeige → HUD & Widgets**. Die Kartenortung schaltest du getrennt unter
**Anzeige → Karte & Navigation**. Beide sind für neue Einstellungen aktiv.
Gespeicherte Schalter bleiben erhalten. **Layout → Locator-Drohnen** bietet
Größe, Position und eine Vorschau mit Beispieldaten.

1. Aktiviere eine einzelne Ortungsdrohne. Die blaue Umrandung zeigt die aktive Drohne.
2. Fliege weiter. Der erste Scan zeichnet einen Entfernungskreis auf die Karte.
3. Biege nach dem zweiten Scan ab. Zwei mögliche Ziele tragen ein Fragezeichen.
   Ein kurzes L oder eine Kurve genügt oft. Du kannst die ganze Zeit weiterfliegen.
4. Sobald drei Messungen ein plausibles Ziel ergeben, werden alle drei Häkchen
   und die Kachel grün. Bei einer geraden Strecke oder unklarer Richtung etwas
   seitlich fliegen. Weitere Scans verfeinern die Schätzung.

Mit **Karte an** oder **Karte aus** oben im Widget siehst du die gespeicherte
Einstellung. Ein Klick ändert sie sofort. Die Markierungen sind auf der geöffneten
Planetenkarte sichtbar. Deine Messungen bleiben beim Ausblenden erhalten.

Die Kachel zeigt Slot, Entfernung in DE und Alter der letzten Messung. Die Stufe
steht beim Überfahren mit der Maus unten im Fenster. **Scan ~9-14 s** bedeutet,
dass der nächste Scan in etwa 9 bis 14 Sekunden erwartet wird. Die Spanne passt
sich an die beobachteten Abstände an. Die Zeit läuft auch für inaktive Drohnen
ab der letzten echten Meldung weiter. **Scan möglich** bedeutet, dass der früheste
erwartete Zeitpunkt erreicht ist. Ob und wann die Drohne tatsächlich meldet,
entscheidet das Spiel. **Alt** kennzeichnet die Entfernung in DE aus der letzten
Aktivierung. Diese Anzeige sperrt keine Aktionen.

Bei einer Schätzung steht **~** vor den Zielkoordinaten. Die DE-Zahl daneben
gibt den ungefähren Suchradius an. Die grüne Nummer auf der Karte entspricht
dem Drohnenslot. Am unteren Kartenrand steht sie über dem Ziel. Meldet das
Spiel das Kartenfeld direkt, siehst du **Bestätigt** und drei grüne Häkchen
auch vor dem dritten Scan. Eine unmittelbar wiederholte Bestätigung desselben
Feldes startet den Countdown nicht neu. Im Orbit zeigen die Kacheln für
bekannte Zielplaneten den Namen aus dem Spiel.

Ein Klick auf eine andere Kachel wechselt nach bestätigter Deaktivierung zur
gewählten Ortungsdrohne. Ein Klick auf die aktive Drohne schaltet sie aus.
Ohne Bestätigung bricht der Wechsel ab. Forge wiederholt ihn nicht automatisch.
Bereits empfangene Scans der bisherigen Drohne bleiben erhalten. Meldet die
neue Drohne schon während der Aktivierung eine Entfernung oder ein Ziel, zählt
die Meldung mit der Bestätigung des Wechsels. Du kannst weiterfliegen. Forge
verwendet die Flugposition und Messzeit vom Empfang. Bei **Scan offen · 1 auf 4**
prüft Forge noch, ob die Meldung zu Drohne 1 oder 4 gehört. Eine Meldung ohne
eindeutige Zuordnung bleibt bis zu 30 Sekunden offen. Bei mehreren gleichzeitig
aktiven Ortungsdrohnen ist eine sichere Zuordnung nicht immer möglich.

**Grob** kennzeichnet einen besonders großen Suchbereich. Fliege für die nächste
Messung seitlich weiter. Das verfeinert die Schätzung oft schon beim nächsten Scan.
Deine Markierungen bleiben während der Anmeldung erhalten, auch wenn du die
Drohne ausschaltest, dein Schiff zerstört wird oder du in den Orbit fliegst.
Auf der Karte siehst du immer nur Ziele der aktuellen Oberfläche. Bei der
Rückkehr werden auch angefangene Messreihen fortgesetzt. Einzelne Messpunkte
verfallen nach fünf Minuten. Ein fertiger Zielpunkt bleibt erhalten.

**Erster Scan erwartet** erscheint beim Start der Suche. Vor dem ersten
Zeitwert zeigt eine inaktive Drohne ihr Intervall. Sobald eine Meldung
eintrifft, läuft der Countdown unabhängig von der Auswahl weiter.

**Gelb** bedeutet, dass Forge deinen Abschuss eines Geschenkverstecks eindeutig
zuordnen konnte. Die Markierung verschwindet sofort. Die Kachel bleibt für
mindestens eine Sekunde gelb. Sobald der Countdown abgelaufen ist, wird sie
wieder grau und zeigt **Neue Suche möglich**. Bei überlappenden Zielen lässt Forge
die Markierungen im Zweifel stehen. Weiterfliegen allein löscht kein Ziel.

**Messungen zurücksetzen** löscht die Ortungen auf allen Planeten. Auch ein
Schiffwechsel, ein Pilotwechsel und die Abmeldung beginnen eine neue Suche.
Eine ausgetauschte Drohne oder ein neues Energiemuster betrifft nur den
jeweiligen Slot. Die Originalansicht blendet die Zusatzanzeigen aus.
Forge verwendet bereits empfangene Meldungen ohne neue Abfragen.

## Leere Reiseziele

Unter **Anzeige → Karte & Navigation → Sternkarte** ist **Leere Reiseziele ausblenden**
standardmäßig eingeschaltet. Jupiter, Neptun, Uranus, Bantia und Caliris werden
samt Ortsliste, Auswahl, Umlaufbahn und grünen Verbindungen ausgeblendet.
Armene und andere nutzbare Sonderziele bleiben sichtbar. Dein aktueller Aufenthaltsort
und laufende Erkundungen bleiben erhalten; während einer Reise ist der Filter ausgesetzt.
Unbekannte neue Orte werden angezeigt. **Übernehmen** speichert die Auswahl,
**Verwerfen** setzt den Entwurf zurück. Abschalten oder Originalansicht zeigt alle Orte.
