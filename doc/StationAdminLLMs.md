# Station Admin – Shuffle auf dem Server: Wissensbasis für Chatbots

Dieses Dokument richtet sich an KI-Assistenten (ChatGPT, Gemini, Claude usw.), die Betreibern von laut.fm-Stationen bei der Konfiguration des Verfahrens **„Station Admin - Shuffle“** helfen. Es beschreibt, was der Benutzer in der Oberfläche von Station Admin einstellt, wie daraus die Script-Optionen (`shuffleOpts`) entstehen und was das Script damit macht. Das vollständige Script steht im Anhang.

- Script-Version: StationAdmin v4.6.0 (29.12.2026)
- Station Admin: Version 5.8.0

**Inhalt**

1. Hinweise für den Assistenten
2. Grundprinzip
3. Wo stellt der Benutzer was ein?
4. Grundeinstellungen (Profil) → `shuffleOpts`
5. Shuffle-Optionen der Playlist → `shuffleOpts`
6. Tag-Pattern und Regeln für Titelabfolge
7. Programmelemente → `scheduled`
8. Tags mit Sonderbedeutung: `@` und `=`
9. Ablauf im Script
10. Rezepte
11. Fehlersuche
12. Vollständiges Beispiel
13. Anhang: Script-Quelltext

---

## 1. Hinweise für den Assistenten

- **Antworte in Begriffen der Oberfläche.** Der Benutzer sieht Dialoge, keine `shuffleOpts`. Nenne den Klickpfad und die deutsche Beschriftung, z. B. „Playlists → Grundeinstellungen → Reiter *Werbetrigger* → *Position 1*“. Optionsnamen nur ergänzend oder wenn der Benutzer selbst danach fragt.
- **Erfinde keine Einstellungen.** Was in den Kapiteln 4 bis 8 nicht vorkommt, ist in Station Admin nicht einstellbar. Das Script kennt einige Optionen ohne Bedienelement (Kapitel 5.3).
- **Der Benutzer kann das Script nicht ändern.** Schlage keine Codeänderungen vor, sondern Lösungen über Einstellungen, Tags und Playlist-Inhalt.
- **Bitte bei unklaren Problemen um Fakten.** Hilfreich sind:
  - die `shuffleOpts`: Rechtsklick auf die Playlist in der Playlist-Liste → **Shuffle Opts kopieren** (JSON in der Zwischenablage)
  - Rechtsklick auf die Playlist → **Konfiguration erklären** (Zusammenfassung in Textform)
  - Anzahl und Gesamtlänge der Songs in der Playlist und die Sendedauer laut Sendeplan
  - Reihenfolge der ersten drei bis vier Tracks der Playlist
- **Prüfe zuerst den Playlist-Inhalt.** Der häufigste Fehler: Ein konfigurierter Track (Werbetrigger, Werbetrenner, gebundenes Jingle, Jingle vor einem Programmelement, Nachrichten) ist nicht in der Playlist enthalten. **Das Script kann ausschließlich Tracks verwenden, die in der Playlist stehen.**
- **Versprich keine exakten Zeiten.** Geplantes wird beim nächsten Titelwechsel eingefügt, laufende Songs werden nie unterbrochen. Abweichungen von einigen Minuten sind normal.
- **Unterscheide harte und weiche Regeln** (Kapitel 9.4). Viele Vorgaben werden nur nach Möglichkeit eingehalten.
- Dieses Dokument gilt nur für „Station Admin - Shuffle“. „Vorherige Version“ und „Beta“ haben dieselben Einstellungen, können sich im Detail aber anders verhalten. Andere Verfahren („laut.fm - Shuffle“, „Teilplaylist auswählen“, „Originalreihenfolge mit Fortsetzung“) sowie lokales Shuffeln und Generieren sind **nicht** beschrieben.

---

## 2. Grundprinzip

Die Playlist ist beim Server-Shuffle keine fertige Sendefolge, sondern ein **Vorrat an Tracks**. Kurz vor Sendungsbeginn ruft laut.fm das Script mit drei Eingaben auf:

| Eingabe | Inhalt |
|---|---|
| `tracks` | alle Tracks der Playlist in gespeicherter Reihenfolge, mit Typ, Künstler, Titel, Album, Länge und Tags |
| `opts` | die in Station Admin erzeugten `shuffleOpts`, ergänzt um die Sendedauer `duration` in Sekunden |
| `trackStats` | die zuletzt auf der Station gespielten Tracks |

Das Script liefert daraus die tatsächliche Abspielreihenfolge. Station Admin muss dabei nicht laufen. Folgen:

- Die Reihenfolge der **Songs** in der Playlist ist egal. Die Position von Jingles, Nachrichten und Wortbeiträgen kann dagegen eine Bedeutung haben (Kapitel 4.1, 4.2 und 5.2).
- Ist der Vorrat größer als die Sendedauer, wird **ausgewählt**. Ist er kleiner, werden Titel **wiederholt**.
- Es werden höchstens 18 Stunden geplant.

### Tracktypen

| Oberfläche | `type` im Script |
|---|---|
| Song | `song` |
| Jingle | `jingle` |
| Wortbeitrag | `moderation` |
| Nachrichten | `news` |

Besondere Tracks: ID 0 = Standard-Werbetrigger (Artist und Titel `START_AD_BREAK`), ID 1 = Nachrichten & Wetter, ID 2 = Nachrichten, ID 3 = Wetter.

---

## 3. Wo stellt der Benutzer was ein?

| Bereich | Pfad | Gilt für |
|---|---|---|
| Verfahren wählen | Playlist-Einstellungen → *Einstellungen*: **Titelreihenfolge** = „auf dem Server shuffeln“, **Verfahren** = „Station Admin - Shuffle“, **Grundeinstellungen** = Name des Profils | diese Playlist |
| Shuffle-Optionen | Playlist-Einstellungen → *Shuffle-Optionen* | diese Playlist |
| Tag-Pattern | Playlist-Einstellungen → *Shuffle-Optionen* → *Tag-Pattern* | diese Playlist |
| Regeln für Titelabfolge | Playlist-Einstellungen → *Shuffle-Optionen* → *Regeln für Titelabfolge* | diese Playlist |
| Programmelement einplanen | Playlist-Einstellungen → *Shuffle-Optionen* → *Programmelemente* | diese Playlist |
| Befüllen | Playlist-Einstellungen → *Befüllen* | diese Playlist |
| Grundeinstellungen | Menü **Playlists → Grundeinstellungen**, Reiter *Allgemein*, *Werbetrigger*, *Gebundene Jingles*, *Normalisierung* | alle Playlists mit diesem Profil |
| Programmelement definieren | Menü **Playlists → Programmelemente** | alle Playlists, die es verwenden |
| Tags | Kontextmenü eines Titels → *Taggen* (→ *Neues Tag*) oder Menü **Titel → Tags und Filter verwalten** | die Titel selbst |

Alle `shuffleOpts` liegen in **einem** JSON-Objekt pro Playlist. Es setzt sich zusammen aus:

1. den Werten des zugewiesenen **Profils** aus den Grundeinstellungen. Station Admin kopiert sie in jede Playlist, die das Profil verwendet, und aktualisiert sie beim Speichern des Profils.
2. den **Einstellungen der Playlist** selbst.
3. den **Programmelementen**: Definition (global) und Zeitplan (Playlist) werden zu je einem Eintrag in `scheduled` verschmolzen.

Für das Server-Shuffle wird nur ein Profil vom Typ „Shuffeln auf dem Server mit Station Admin-Verfahren“ angeboten. Eine Playlist hat genau ein Profil. Brauchen Playlists verschiedenes Verhalten, etwa andere Jingle-Abstände, legt man mehrere Profile an.

**Tags und Filter unterscheiden:** Das Script kennt nur echte Tags. *Filter* (dynamische Tags) existieren nur lokal in Station Admin und stehen beim Server-Shuffle nicht zur Verfügung.

---

## 4. Grundeinstellungen (Profil) → `shuffleOpts`

### 4.1 Reiter „Allgemein“: Jingles

| Oberfläche | `shuffleOpts` | Wirkung |
|---|---|---|
| **Jingle am Anfang der Playlist nicht verschieben** | `protectFirstJingle`: 1 / 0 | Ist der **erste** Track der Playlist ein Jingle, wird er als Opener am Sendungsbeginn gespielt und nimmt nicht an der Rotation teil. Startet die Sendung mit Nachrichten, entfällt der Opener. Beginnt die Playlist nicht mit einem Jingle, hat die Option keine Wirkung (Ausnahme: Jingle direkt nach den Nachrichten, Kapitel 5.2). |
| **alle [n] Minuten ein Jingle platzieren** | `jingleInterval`: n | Etwa alle n Minuten ein Jingle. Sind alle Jingles gelaufen, wird neu gemischt und von vorn begonnen. |
| (Option nicht angekreuzt) | `jingleInterval`: 0 | Jingles werden gleichmäßig verteilt: Sendedauer ÷ Anzahl Jingles. Jedes Jingle läuft ungefähr einmal. |
| **Jingles generell nicht verschieben** | `preserveAllJingles`: 1 / 0 | Jingles behalten ihre Position: Ein Jingle nach dem 5. Song der Playlist läuft nach dem 5. Song der Sendung. Schließt die beiden anderen Optionen aus; `jingleInterval`, `jingleOrder` und `protectFirstJingle` entfallen dann. |

`jingleOrder` ist nicht einstellbar und immer `shuffle_repeat` (nach jedem Durchlauf neu mischen). Das gilt auch für Jingles, die über ein Tag-Pattern platziert werden (Kapitel 6.1).

Verhalten im Detail:

- Der Abstand zählt über das Ende der vorigen Sendung hinweg, sofern das letzte Jingle in der Historie steht.
- Steht direkt vor der geplanten Stelle schon ein Jingle, wartet das reguläre Jingle auf den nächsten Titelwechsel. Ist es dann mehr als rund 6 Minuten überfällig, entfällt es.
- Jingles, die mit Nachrichten verbunden sind, zählen mit: Danach beginnt der Abstand neu.

### 4.2 Reiter „Allgemein“: Wortbeiträge

| Oberfläche: **Wortbeiträge** | `wordDistribution` | Wirkung |
|---|---|---|
| zufällig verteilen | `random` | Wortbeiträge werden wie Songs ausgewählt und gemischt und dabei leicht bevorzugt. |
| nicht verschieben | `preserve` | Der Beitrag behält seine Position, gemessen an der Zahl der Songs davor. |
| an vorherigen Titel koppeln | `link_previous` | Der Beitrag läuft direkt **nach** dem Song, hinter dem er in der Playlist steht (Abmoderation). |
| an folgenden Titel koppeln | `link_next` | Der Beitrag läuft direkt **vor** dem Song, vor dem er in der Playlist steht (Anmoderation). |

Verhalten im Detail:

- Bei Kopplung läuft der Beitrag nur, wenn der zugehörige Song ausgewählt wurde.
- Zwischen gekoppeltem Beitrag und Song muss die Verbindung direkt sein. Stehen **zwei gültige Wortbeiträge hintereinander** oder liegt ein Jingle dazwischen, geht ein Beitrag verloren.
- Datumstags gelten auch bei „nicht verschieben“ und bei Kopplung. Ein ausgeschlossener Beitrag unterbricht die Kopplung nicht: Mehrere Tagesvarianten können hintereinander vor bzw. hinter demselben Song stehen, solange nur eine gültig ist.
- Beiträge bleiben auch bei mehreren Durchläufen an Position bzw. Song gebunden. Läuft ein Song ein zweites Mal, läuft sein gekoppelter Beitrag wieder mit.
- Bei „zufällig verteilen“ gilt auch für Wortbeiträge die Begrenzung pro Artist. Haben alle Beiträge denselben Artist, z. B. den Sendernamen, laufen nur wenige davon.

### 4.3 Reiter „Werbetrigger“

Ein Werbetrigger (Ad-Trigger) ist ein Track, der auf dem Server die Werbepause auslöst.

| Oberfläche | `shuffleOpts` | Hinweise |
|---|---|---|
| **Werbetrigger beim Shuffeln oder Generieren einfügen** | aktiviert die folgenden Optionen | Ausgeschaltet fehlen `adTrigger`, `adSeparator`, `adPositions` und `adJingleCollisionStrategy`. |
| **Position 1** / **Position 2** | `adPositions`: [p1, p2] | Minuten innerhalb jeder Stunde, Vorgabe 20 und 50. Position 1 höchstens 30, Position 2 zwischen 30 und 59, Abstand 20 bis 40 Minuten. Die Oberfläche korrigiert unzulässige Werte. |
| **Werbetrenner** | `adSeparator`: Track-ID | Jingle, das direkt vor dem Trigger läuft. „kein Werbetrenner“ = Option fehlt. |
| **Werbetrigger** | `adTrigger`: Track-ID | „Standard“ = 0. Eigene Jingles sind wählbar, wenn Artist oder Titel `AD_BREAK` enthält, z. B. `START_AD_BREAK`. |
| **Wenn an der Position ein Jingle steht…** | `adJingleCollisionStrategy` | siehe folgende Tabelle |

| Auswahl | Wert | Wirkung |
|---|---|---|
| Jingle und Werbetrigger einfügen | `keep_both` | Beide laufen. |
| nur Werbetrigger einfügen | `remove_jingle` | Das Jingle direkt davor entfällt. |
| Werbetrigger einen Song später einfügen | `move_adtrigger` | Der Trigger läuft einen Titel später. Stößt er dort erneut auf ein Jingle, wird er ein zweites Mal verschoben und danach in jedem Fall eingefügt. |

Verhalten im Detail:

- **Trigger und Trenner müssen in der Playlist enthalten sein.** Fehlt der Trigger, setzt das Script keinen; laut.fm fügt Werbung dann nach eigenem Standard ein.
- Die Positionen sind **Uhrzeiten** (Minute 20 = 14:20, 15:20 …) und nicht relativ zum Sendungsbeginn. Eingefügt wird beim nächsten Titelwechsel danach.
- Ist die Option ausgeschaltet, der Standard-Trigger aber trotzdem in der Playlist, setzt das Script ihn um :15 und :45.
- Ist die Option ausgeschaltet und nur der Trenner in der Playlist, läuft er als normales Jingle in der Rotation.
- Es wird nicht bei jedem Trigger Werbung ausgespielt. Ein Trenner mit „Und jetzt Werbung“ kann also ins Leere laufen.

### 4.4 Reiter „Gebundene Jingles“

Bindet ein Jingle oder einen Wortbeitrag an bestimmte Songs: „Vor jedem Song von X läuft Jingle Y“.

**Tabelle „Gruppen“** → `trackRuleGroups` (Objekt, Schlüssel = Gruppenname)

| Spalte | Feld | Bedeutung |
|---|---|---|
| Name | Schlüssel | frei wählbar |
| Mehrfachtreffer | `multiMatchSelection` | Wenn mehrere Regeln der Gruppe auf denselben Song passen: `all` = alle Regeln, `first` = erste Regel (Reihenfolge der Tabelle), `random` = beliebige Regel |
| Abstand | `minDistance` | Mindestabstand in Minuten zwischen zwei Einsätzen **irgendeiner** Regel der Gruppe |

**Tabelle „Regeln“** → `trackRules` (Liste)

| Spalte | Feld | Bedeutung |
|---|---|---|
| Gruppe | `groupName` | Zuordnung zur Gruppe |
| Track | `trackId` | das gebundene Jingle oder der Wortbeitrag |
| Position | `position` | `before` = vor, `after` = nach dem Song |
| Typ | `filterType` | `artist` = Künstler, `artist_title` = Künstler + Titel, `tag` = Tag, `album` = Album |
| Name | `filter` | Suchbegriff oder Tagname |
| Abstand | `minDistance` | Mindestabstand in Minuten für diese Regel |

**Auswahlfelder darunter**

| Oberfläche | `shuffleOpts` | Werte |
|---|---|---|
| Regeln welcher Gruppen sollen angewendet werden wenn Regeln mehrerer Gruppen passen? | `trackRuleGroupCollisionStrategy` | `all` = alle Gruppen, `first` = erste Gruppe, `random` = beliebige Gruppe |
| Wenn ein Jingle an eine Position eingefügt werden soll an der schon ein Standardjingle steht… | `trackRuleJingleCollisionStrategy` | `keep_both` = beide beibehalten, `keep_standard_jingle` = gebundenes Jingle nicht einfügen, `keep_rule_jingle` = Standardjingle entfernen |

So wird verglichen:

| Typ | Vergleich auf dem Server |
|---|---|
| Künstler | Teilstring, ohne Groß-/Kleinschreibung, Leer- und Sonderzeichen. „Foo“ trifft „Foo feat. Bar“, aber auch „Foofighter“. |
| Künstler + Titel | Teilstring in „Künstler Titel“. |
| Tag | exakter Tagname einschließlich Groß-/Kleinschreibung |
| Album | Teilstring im Albumnamen, ohne Groß-/Kleinschreibung, Leer- und Sonderzeichen. Titel ohne Albumangabe treffen nicht. |

Verhalten im Detail:

- **Der gebundene Track muss in der Playlist enthalten sein.** Er läuft dann **nur noch** über seine Regeln und nicht mehr in der normalen Jingle-Rotation. Wer beides möchte, braucht zwei Tracks.
- Für einen Track können mehrere Regeln angelegt werden, z. B. für mehrere Künstler.
- Suchbegriffe ganz ohne lateinische Buchstaben und Ziffern (z. B. kyrillische Namen) treffen **alle** Songs. In diesem Fall Typ „Tag“ verwenden.
- Regeln wirken nur auf Songs aus dem normalen Shuffle, nicht auf Songs, die als Programmelement eingefügt werden.
- Die Auswahl bei Jingle-Kollision wirkt nur für die Position „vor“. Ist das vorhandene Jingle der allererste Track der Sendung, bleibt es immer erhalten.
- Sollen Intro („vor“) und Outro („nach“) am selben Song laufen, müssen sie in verschiedenen Gruppen liegen oder die Gruppe braucht Abstand 0. Sonst sperrt das Intro das Outro.
- Trägt das gebundene Jingle ein Datumstag, das gerade nicht passt, wird es ausgelassen.
- Abstände ab 1440 Minuten (24 Stunden) verhindern den Einsatz am Sendungsbeginn oder ganz.

### 4.5 Reiter „Normalisierung“

Legt fest, welche Schreibweisen als derselbe Künstler gelten. Das ist die Grundlage für Künstlerabstand und „Max. Titel pro Artist“.

| Oberfläche | `shuffleOpts` | Beispiel |
|---|---|---|
| **Schneide Künstlernamen hinter den folgenden Zeichenfolgen ab** (Spalte *Trenner*) | `artistSeparators`: Liste | `" feat"` macht aus „Artist One feat. Xyz“ → „artist one“ |
| **Folgende Künstler sind identisch** (Spalten *Künstler*, *Gleichsetzen mit*) | `artistAliases`: Objekt { Künstler: Gleichsetzen mit } | `"P!nk"` → `"Pink"` |

- Groß-/Kleinschreibung spielt keine Rolle.
- Ohne Trenner gilt ` feat`. Sobald eigene Trenner eingetragen sind, gelten **nur** diese; ` feat` also mit aufführen.
- Trenner mit führendem Leerzeichen eingeben (` feat`, ` ft`, ` vs`, ` & `). Sonst werden Namen zerschnitten, die die Zeichenfolge zufällig enthalten.
- Vorsicht mit ` & ` oder `, `: „Simon & Garfunkel“ wird zu „simon“.
- Ein Titel wird immer nur einem Künstler zugerechnet.

---

## 5. Shuffle-Optionen der Playlist → `shuffleOpts`

### 5.1 Auswahl der Titel

| Oberfläche | `shuffleOpts` | Leer oder 0 bedeutet |
|---|---|---|
| **Max. Titel pro Artist** | `maxTracksPerArtist`: n | Option fehlt; ein Titel pro Artist und Stunde Laufzeit |
| **Blocklänge** … Stunden | `blockLength`: n | Option fehlt; ein Block für die ganze Sendung |
| **Titel die vor dem Start der Playlist gelaufen sind vermeiden: Zeitraum** … Stunden | `avoidRepeat`: n | Option fehlt; das Script verwendet **2 Stunden** (0 schaltet also nicht ab) |
| **ganz ausschließen** | `excludePreviousTracks`: 1 | Option fehlt; kürzlich gespielte Titel werden nur benachteiligt. Ausgeschlossen werden nur Songs, Wortbeiträge werden immer nur benachteiligt |
| **Bevorzugte Titel** (Tabelle Tag / Gewichtung) | `tagWeights`: { Tag: Gewicht } | keine Gewichtung |
| **Vermeide Wiederholungen gleichnamiger Titel innerhalb von** … **Titeln** | `trackNameLimit`: n | Option fehlt; keine Prüfung |
| **Wiederholungen völlig ausschließen** | `trackNameLimit`: 9999 | – |

**Max. Titel pro Artist** ist ein Gesamtlimit pro Sendung bzw. Block, nicht pro Stunde. Werte oberhalb der Stundenzahl werden ignoriert, man kann also nur verschärfen. Beispiel: Bei 4 Stunden sind ohne Angabe 4 Titel möglich, mit 2 nur 2. Reicht der Vorrat nicht, sind über weitere Durchläufe zusätzliche Titel möglich. „Artist“ meint den normalisierten Namen (Kapitel 4.5).

**Bevorzugte Titel** – Stufen:

| Auswahl | Wert | Faktor auf den Score (kleiner = bevorzugt) |
|---|---|---|
| sehr viel häufiger | 3 | × 0,25 |
| viel häufiger | 2 | × 0,5 |
| häufiger | 1 | × 0,75 |
| seltener | -1 | × 1,25 |
| viel seltener | -2 | × 1,5 |
| sehr viel seltener | -3 | × 1,75 |
| gar nicht | -9 | ausgeschlossen |

Hat ein Titel mehrere gewichtete Tags, zählen das höchste positive und das niedrigste negative Gewicht; beide werden addiert. „gar nicht“ gewinnt immer.

> **Wichtig:** Gewichte beeinflussen nur, **welche** Titel aus dem Vorrat ausgewählt werden. Ist der Vorrat nicht größer als die Sendedauer, werden ohnehin alle Titel gespielt und die Gewichtung bewirkt nichts (Ausnahme: „gar nicht“). Abhilfe: mehr Titel oder eine kürzere **Blocklänge**.

**Blocklänge**: Die Sendung wird intern in Durchläufen von n Stunden zusammengestellt. In jedem Durchlauf wird neu aus dem gesamten Vorrat ausgewählt. Dadurch greift die Gewichtung stärker, bevorzugte Titel können sich aber innerhalb der Sendung wiederholen. Der Zeitraum unter „vermeiden“ wirkt auch zwischen den Durchläufen und hält Wiederholungen auf Abstand. Sinnvoll sind 2 bis 3 Stunden bei längeren Sendungen. Eine Blocklänge ab der Sendedauer hat keine Wirkung.

**Zeitraum vermeiden**: Ein vor Kurzem gelaufener Titel bekommt einen Aufschlag, der mit der Zeit von 500 auf 250 Punkte sinkt; der Zufallswert liegt zwischen 100 und 600. Er kann also noch gespielt werden, ist aber deutlich unwahrscheinlicher. Mit **ganz ausschließen** entfällt er. Reicht der Vorrat dann nicht für die Sendung, werden Titel trotzdem wiederholt. Wie weit der Zeitraum wirklich zurückreicht, hängt von der Historie ab, die der Server liefert; sinnvoll sind höchstens 24 Stunden.

**Gleichnamige Titel**: Verglichen werden nur Songs, und zwar allein über den Titelname, ohne Groß-/Kleinschreibung, Leer- und Sonderzeichen. Verschiedene Versionen desselben Songs gelten also nur dann als gleich, wenn der Titel übereinstimmt; „Hurt“ und „Hurt (Live)“ sind verschieden. Dafür gibt es Gleichsetzungstags (Kapitel 8.2). Mit einer Zahl ist die Regel weich, „völlig ausschließen“ wirkt schon bei der Auswahl.

### 5.2 laut.fm-Nachrichten

| Oberfläche | `shuffleOpts` | Vorgabe |
|---|---|---|
| **laut.fm-Nachrichten** (stündlich, alle 2 … 6 Stunden) | `newsInterval`: 60, 120, 180, 240, 300, 360 | 60 |
| **zwischen Minute** a - b | `newsMin`: a, `newsMax`: b | 59 und 15 |

- Die Felder sind nur aktiv, wenn ein Nachrichten-Track in der Playlist ist. Ohne ihn entfernt der Dialog die Optionen wieder.
- Das Zeitfenster darf über die volle Stunde gehen: 59 - 15 heißt von :59 bis :15.
- Die Nachrichten laufen so früh wie möglich im Fenster. Startet eine Sendung um 10:05 mit Fenster 59 - 15, laufen sie sofort und danach ab 10:59.
- „alle 2 Stunden“ zählt ab den ersten Nachrichten der Sendung, nicht nach geraden Stunden.
- In den letzten 15 Minuten der Sendung werden keine Nachrichten mehr eingeplant. Liefen gerade erst welche (vor weniger als etwa 22 Minuten), wird am Sendungsbeginn gewartet.

**Nachrichtenblock mit Jingles:** Steht am **Anfang der Playlist** ein Muster aus Nachrichten und Jingles, wird es bei jeder Ausgabe komplett wiederholt:

```
[Jingle A] Nachrichten [Jingle B] [Wetter] [Jingle C]
```

- Die Teile in Klammern sind optional: höchstens zwei Nachrichten-Tracks und je ein Jingle davor, dazwischen und danach.
- Die Jingles im Block nehmen nicht an der normalen Rotation teil. Das gilt unabhängig von „Jingle am Anfang der Playlist nicht verschieben“.
- Ist diese Option zusätzlich aktiv, dient das Jingle nach den Nachrichten auch als Opener, wenn die Sendung nicht mit Nachrichten beginnt.
- Jingles mit unpassendem Datumstag werden übersprungen. So lassen sich mehrere saisonale Nachrichten-Jingles hintereinander an den Anfang stellen.
- **Opener und Nachrichten:** Folgt auf das erste Jingle der Playlist direkt der Nachrichten-Track, gehört dieses Jingle zum Nachrichtenblock und läuft vor **jeder** Ausgabe. Soll es nur als Opener dienen, muss dahinter ein Song stehen und der Nachrichten-Track weiter hinten.
- Steht der Nachrichten-Track woanders in der Playlist, laufen Nachrichten ohne Jingles.
- Stößt ein Block mit Jingle auf ein reguläres Jingle, entfällt das reguläre.

### 5.3 Optionen ohne Bedienelement

| Option | Verhalten |
|---|---|
| `duration` | Sendedauer, kommt vom Server |
| `jingleOrder` | fest `shuffle_repeat` |
| `firstJingleAfterNews` | nicht gesetzt, das Script verwendet `true` |
| `filterType: "title"` bei Regeln | im Script vorhanden, nicht wählbar |
| `time`, `random`, `debug` | nur zum Testen |

---

## 6. Tag-Pattern und Regeln für Titelabfolge

### 6.1 Tag-Pattern → `tagPattern`

Ein festes, sich wiederholendes Muster („Stundenuhr“). Links stehen die verfügbaren Tags, rechts das Muster; Zusammenstellen per Drag & Drop oder Kopieren und Einfügen. Neben eigenen Tags gibt es `song`, `jingle` und `moderation` für alle Tracks eines Typs.

```json
"tagPattern": ["A", "B", "A", "C"]
```

- Jede Position nimmt den besten verfügbaren Track mit diesem Tag. Findet sich keiner, etwa weil alle Künstler gerade gesperrt sind, wird die Position übersprungen.
- Tracks wandern nach dem Spielen ans Ende des Vorrats und können erneut laufen.
- **Mindestmenge:** Tracks, die zu mindestens einem Tag oder Typ des Musters passen, müssen zusammen mindestens 60 Minuten lang sein. Sonst wird das Muster komplett ignoriert.
- Titel ohne eines der Tags im Muster werden nicht gespielt.
- Die Künstlersperre beträgt mit Muster 60 statt 30 Minuten und ist hart.
- Nachrichten, Werbetrigger, gebundene Jingles und Programmelemente werden zusätzlich zum Muster eingefügt.

**Jingles und Muster:**

| Muster | Jingle-Platzierung |
|---|---|
| enthält `jingle` oder ein Tag, das auch ein Jingle trägt | nur nach Muster. Jingle-Abstand und geschützter Opener aus den Grundeinstellungen entfallen; das Opener-Jingle läuft dann gar nicht. |
| enthält keine Jingles | wie in den Grundeinstellungen |

Sind alle Jingles eines Tags (bzw. bei `jingle` alle Jingles) einmal gelaufen, werden sie neu gemischt. Ein neuer Durchlauf beginnt nie mit dem zuletzt gespielten Jingle, außer es gibt nur eines.

Damit die Position `jingle` funktioniert, darf „Jingles generell nicht verschieben“ nicht aktiv sein. Für die Position `moderation` muss „Wortbeiträge“ auf „zufällig verteilen“ stehen.

### 6.2 Regeln für Titelabfolge → `tagSequences`

Weiche Regeln: „Wenn Titel mit den folgenden Tags vorkommen: X, X – *verwende* / *verwende nicht* Y“.

| Oberfläche | Feld |
|---|---|
| Wenn Titel mit den folgenden Tags vorkommen | `pattern`: Liste aufeinanderfolgender Tags |
| verwende | `not`: false |
| verwende nicht | `not`: true |
| Tag dahinter | `next` |

Beispiel „höchstens zwei ruhige Titel hintereinander“:

```json
"tagSequences": [{ "pattern": ["ruhig", "ruhig"], "not": true, "next": "ruhig" }]
```

Geprüft wird nur, welche Songs aufeinander folgen; Jingles dazwischen stören nicht. Es werden nur wenige Alternativen getestet (6, mit Muster 5). Künstlerabstand und Namensprüfung wiegen schwerer. Je mehr Titel die Regel erfüllen können, desto zuverlässiger wirkt sie.

---

## 7. Programmelemente → `scheduled`

Ein Programmelement spielt einen Track mit einem bestimmten Tag zu einer bestimmten Zeit. Die Konfiguration hat **zwei Schritte**:

1. **Was** wird gespielt? Menü **Playlists → Programmelemente**, einmal für alle Playlists.
2. **Wann** läuft es? Playlist-Einstellungen → *Shuffle-Optionen* → *Programmelemente*, pro Playlist. Mit „Übernehmen“ hinzufügen. Dasselbe Element kann mehrfach eingeplant werden.

Und die Voraussetzung: **Die getaggten Tracks und ein eventuelles Jingle davor müssen in der Playlist enthalten sein.**

### 7.1 Definition

| Oberfläche | Feld in `scheduled` | Bedeutung |
|---|---|---|
| Name | – (nur `id`) | Bezeichnung in Station Admin |
| Spiele einen | `trackType`: `song`, `jingle`, `moderation`, `news` | Nur Tracks dieses Typs kommen infrage. Tracks mit dem Tag, aber anderem Typ, werden normal geshuffelt. |
| mit dem Tag | `tag` | exakter Tagname |
| diese Tracks vom Shuffeln ausschließen | `exclude`: true oder nicht vorhanden | Angekreuzt (Vorgabe): Die Tracks laufen nur als Programmelement. Sonst zusätzlich im normalen Shuffle. |
| und davor | `introJingleId`: Track-ID | Jingle direkt vor dem Track. Es läuft dann in dieser Playlist nur noch hier und nicht in der Rotation. |
| Trackauswahl | `selection` | siehe folgende Tabelle |
| Track Nr. | `index` | nur bei „festgelegter Track“, beginnt bei 1 |

Außerdem setzt Station Admin `version`: 2. Elemente aus älteren Programmversionen haben Version 1 und prüfen den Tracktyp nicht; Speichern des Elements hebt sie auf Version 2.

**Trackauswahl:**

| Auswahl | `selection` | Verhalten |
|---|---|---|
| zufälliger Track | `random` | Zufällig, bei mehreren Terminen reihum ohne vorzeitige Wiederholung. Bei Songs verschiedener Künstler wird erst beim Einbau gewählt, unter Beachtung von Künstlerabstand und Namensgleichheit. |
| rotiere über Liste | `rotate` | Setzt nach dem zuletzt gespielten Track der Liste fort. Benötigt die Spielhistorie, eignet sich also für mindestens tägliche Einsätze. Am Listenende kann der letzte Track zweimal hintereinander kommen. |
| wähle täglich einen anderen Track | `calculatedaily` | Aus dem Datum berechnet: den ganzen Tag derselbe Track, am nächsten Tag der nächste. Läuft auch weiter, wenn an einem Tag nichts gespielt wird. Ändert sich die Anzahl der Tracks, springt die Reihenfolge. |
| Track enthält Datum | `date` | Titel oder Album enthält das heutige Datum als `TT.MM.`, zweistellig und mit Punkt am Ende (`05.12.`). Bei mehreren Treffern zufällig, ohne Treffer wird nichts gespielt. |
| Track enthält Uhrzeit (Stunde) | `time` | Titel oder Album enthält die Stunde als Zahl (0 – 23). Bei mehreren Treffern zufällig, ohne Treffer wird nichts gespielt. |
| festgelegter Track | `index` | der n-te passende Track in Playlist-Reihenfolge |

Bei „Track enthält Uhrzeit“ zählt **jede** Zahl von 0 bis 23 in Titel und Album. „Ansage 10 Uhr, Teil 2“ passt auch um 2 Uhr. Titel und Album sollten außer der Stunde keine kleinen Zahlen enthalten.

### 7.2 Zeitplan

| Oberfläche | Feld | Werte |
|---|---|---|
| Tag | `day` | täglich = Feld fehlt, werktags (Mo – Fr) = -2, Wochenende = -3, Sonntag = 0, Montag = 1 … Samstag = 6 |
| Stunde | `hour` | 0 … 23 = feste Stunde, regelmäßig = Feld fehlt (stattdessen `interval`), zufällig = -2, vor den Nachrichten = -3, nach den Nachrichten = -4 |
| Minute | `minute` | 0 … 59; ohne Bedeutung bei „zufällig“ und bei Nachrichten |
| Wiederholung | `interval` | nur bei „regelmäßig“: einmalig = 0, stündlich = 1, alle n Stunden = n (2 – 12), alle n Minuten = -n (5, 10, 12, 15, 20, 30) |

„Tag“ bedeutet hier **Wochentag**, nicht Titel-Tag. Im Gespräch mit dem Benutzer sauber trennen.

Verhalten im Detail:

- **Feste Stunde**: Die Playlist muss zu dieser Zeit laut Sendeplan laufen. Der Wochentag gilt für das tatsächliche Datum, auch wenn die Sendung über Mitternacht läuft.
- **alle n Stunden** zählt ab der Stunde des Sendungsbeginns, nicht nach der Uhr. Für verlässliche Uhrzeiten das Element mehrfach mit festen Stunden einplanen.
- **alle n Minuten** zählt innerhalb jeder Stunde ab der angegebenen Minute: Minute 5, alle 15 Minuten → :05, :20, :35, :50. Bei Minute 30, alle 20 Minuten → nur :30 und :50.
- **regelmäßig + einmalig** heißt „einmal in der ersten Stunde der Sendung zur angegebenen Minute“. Ist die Minute beim Start schon vorbei, läuft das Element nicht. Weil das Script bereits kurz vor Sendungsbeginn rechnet, ist eine feste Stunde zuverlässiger.
- **zufällig**: einmal pro Sendung zu einer zufälligen Zeit.
- Neben einem Programmelement kann ein reguläres Jingle stehen; meist weicht das reguläre Jingle aus.

**Besonderheiten bei „vor / nach den Nachrichten“:**

- Nachrichten müssen in der Playlist sein, sonst läuft nichts.
- Die Einstellung **Tag** (Wochentag) richtet sich nach der Stunde der Nachrichten. Nachrichten ab :57 zählen schon zur folgenden Stunde, um Mitternacht also zum neuen Tag.
- Das Jingle unter „und davor“ läuft direkt vor dem Track, „nach den Nachrichten“ also zwischen Nachrichten und Track.

### 7.3 Beispiel

Definition: Name „Wetter“, spiele einen *Wortbeitrag* mit dem Tag *Wetter*, vom Shuffeln ausschließen, davor Jingle 4711, *zufälliger Track*. Zeitplan: *werktags*, *regelmäßig*, Minute 30, *stündlich*.

```json
"scheduled": [{
  "id": "0b7c…",
  "tag": "Wetter",
  "trackType": "moderation",
  "selection": "random",
  "version": 2,
  "introJingleId": 4711,
  "exclude": true,
  "interval": 1,
  "day": -2,
  "minute": 30
}]
```

### 7.4 Programmelemente und Datumstags kombinieren

Tracks, deren Datumstag nicht passt, sind auch für Programmelemente nicht verfügbar. Mit **einem** Element und mehreren getaggten Tracks lassen sich so tagesabhängige Inhalte bauen:

| Track | Tags |
|---|---|
| „Willkommen in der Woche“ | `Begrüßung`, `@Montag` |
| „Endlich Wochenende“ | `Begrüßung`, `@Samstag`, `@Sonntag` |
| „Frohe Weihnachten“ | `Begrüßung`, `@Weihnachten -1 +1` |

Das Element „Wortbeitrag mit dem Tag `Begrüßung`“ wählt nur unter den heute gültigen Tracks. Ist kein Track gültig, läuft nichts.

---

## 8. Tags mit Sonderbedeutung

Beide Arten sind normale Titel-Tags und werden allein durch ihren **Namen** erkannt. Eine Einstellung in den `shuffleOpts` ist für Datumstags nicht nötig, für Gleichsetzungstags schon (Kapitel 8.2).

Anlegen: Kontextmenü eines Titels → *Taggen* → *Neues Tag*. Der Dialog bietet die Typen **Standard**, **Datum** (Zeitraum), **Gruppierung** (`=`) und **Wochentag** an. Feiertags- und Einzeldatumstags legt man über **Standard** an und tippt den Namen einschließlich `@` ein.

### 8.1 Datumstags: `@`

Ein Titel mit Datumstag wird **nur** gespielt, wenn das Datum passt. Außerhalb ist er vollständig ausgeschlossen. Innerhalb wird er **nicht bevorzugt**; dafür zusätzlich eine Gewichtung vergeben.

| Form | Beispiel | Gültig |
|---|---|---|
| einzelnes Datum | `@24.12.` | nur am 24. Dezember |
| Zeitraum | `@01.12.-24.12.` | 1. bis 24. Dezember, beide Tage eingeschlossen |
| Zeitraum über Neujahr | `@15.11.-15.01.` | 15. November bis 15. Januar |
| Wochentag | `@Montag` | jeden Montag |
| Feiertag | `@Ostern` | Ostersonntag |
| Feiertag mit Tagen davor und danach | `@Ostern -2 +1` | Karfreitag bis Ostermontag |

Feiertage und ihre Bedeutung:

| Tag | Datum |
|---|---|
| `@Rosenmontag` | 48 Tage vor Ostersonntag |
| `@Ostern` | Ostersonntag |
| `@Christi Himmelfahrt` | 39 Tage nach Ostersonntag |
| `@Pfingsten` | Pfingstsonntag |
| `@Fronleichnam` | 60 Tage nach Ostersonntag |
| `@Muttertag` | zweiter Sonntag im Mai |
| `@Halloween` | 31.10. |
| `@Allerheiligen` | 01.11. |
| `@Nikolaus` | 06.12. |
| `@Weihnachten` | 25.12. |
| `@Silvester` | 31.12. |

`-n` verlängert um n Tage davor, `+n` um n Tage danach. Beides ist optional und darf über Neujahr reichen. Weitere Beispiele: `@Weihnachten -24 +1` = 1. bis 26. Dezember, `@Silvester +1` = 31.12. und 01.01., `@Rosenmontag -4 +1` = Weiberfastnacht bis Fastnachtsdienstag.

**Beschreibung anhängen:** Nach dem Datum, Wochentag oder Feiertag darf mit Leerzeichen getrennter Text folgen: `@01.12.-24.12. Advent`, `@Freitag Partyhits`. Bei Feiertagen mit Tagesangabe steht der Text am Ende: `@Ostern -2 +1 Osterspecial`.

**Mehrere Datumstags sind ODER-verknüpft:** Es genügt, wenn eines passt. `@Samstag` + `@Sonntag` = Wochenende. „Montags, aber nur im Dezember“ lässt sich damit **nicht** ausdrücken.

**Stichtag ist der Sendungsbeginn.** Er gilt für die ganze Sendung. Läuft eine Sendung über Mitternacht, wechselt die Auswahl nicht. Soll der Wechsel um 0 Uhr erfolgen, muss dort laut Sendeplan eine neue Sendung beginnen.

**Typische Schreibfehler:**

| Tag | Tatsächliche Wirkung | Richtig |
|---|---|---|
| `@24.12` | nicht erkannt, Titel läuft **immer** | `@24.12.` |
| `@01.12.-24.12` | nur am 1. Dezember | `@01.12.-24.12.` |
| `@01.12.–24.12.` (langer Gedankenstrich) | nur am 1. Dezember | einfaches Minuszeichen |
| `@01.12.2026-24.12.2026` | nur am 1. Dezember, jedes Jahr | ohne Jahreszahl |
| `@24.12.2026` | jedes Jahr am 24.12. | Jahreszahlen werden nicht unterstützt |
| `@ 24.12.` | nicht erkannt, Titel läuft immer | kein Leerzeichen nach `@` |
| `@Montag-Freitag` | nur montags | fünf einzelne Wochentagstags |
| `@Weihnachtslieder`, `@Montagsshow` | nicht erkannt, Titel läuft immer | `@Weihnachten …`, `@Montag Show` |
| `@Karfreitag`, `@Neujahr`, `@Heiligabend`, `@Advent` | nicht erkannt, Titel läuft immer | `@Ostern -2` (bis Ostersonntag), `@01.01.`, `@24.12.`, Zeitraum |
| `@Monday`, `@Easter` | nicht erkannt | nur deutsche Namen |

Für Tags, die nicht zeitlich gemeint sind, kein `@` am Anfang verwenden. Ein nicht erkanntes `@`-Tag kann ein gültiges Datumstag am selben Titel aushebeln.

**Worauf Datumstags wirken:**

| Track | Wirkung |
|---|---|
| Song | ausgeschlossen, wenn das Datum nicht passt |
| Jingle | ausgeschlossen, auch als Opener und im Nachrichtenblock |
| Wortbeitrag bei „zufällig verteilen“ | ausgeschlossen |
| Wortbeitrag bei „nicht verschieben“ oder Kopplung | ausgeschlossen |
| gebundenes Jingle | Regel ruht |
| Track eines Programmelements | steht nicht zur Auswahl |
| Jingle „und davor“ | wird weggelassen, der Track selbst läuft |
| Werbetrigger mit `START_AD_BREAK` und Nachrichten | keine Wirkung |

### 8.2 Gleichsetzungstags: `=`

Titel mit demselben `=`-Tag werden wie **gleichnamige Titel** behandelt. Station Admin nennt sie auch Gruppierungstags.

> **Sie wirken nur, wenn in den Shuffle-Optionen „Vermeide Wiederholungen gleichnamiger Titel“ eine Zahl größer 0 enthält oder „Wiederholungen völlig ausschließen“ aktiv ist.** Sonst sind sie wirkungslos.

| Tag auf den Titeln | Zweck |
|---|---|
| `=Hallelujah` | Original, Coverversionen und Liveversion mit abweichendem Titel gelten als derselbe Song |
| `=Last Christmas` | „Last Christmas“, „Last Christmas (Remix)“, „Letzte Weihnacht“ |
| `=Queen` | Titel verschiedener Künstler (Queen, Freddie Mercury) auf Abstand halten |
| `=Ballade` | Titel gleicher Art nicht zu dicht aufeinander |

Verhalten:

- **Mit Zahl n:** Unter den letzten n Songs soll kein Titel mit demselben Tag sein. Die Regel ist weich. Sind zu viele Titel gleich getaggt, kann sie nicht eingehalten werden. Faustregel: Der Anteil der so getaggten Songs sollte unter 1/n liegen.
- **Mit „völlig ausschließen“:** Pro Durchlauf wird höchstens **ein** Titel je `=`-Tag ausgewählt. Bei `=Hallelujah` ist das gewünscht. Bei breiten Gruppen wie `=Ballade` bliebe von 20 Balladen nur eine übrig. Breite Gruppen deshalb nur mit einer Zahl verwenden.
- Die Einstellung gilt gemeinsam für gleiche Titelnamen und alle `=`-Tags der Playlist. Unterschiedliche Abstände je Gruppe sind nicht möglich.
- Ein Titel darf mehrere `=`-Tags haben. Eine Übereinstimmung genügt.
- Verglichen wird der exakte Tagname. Ein `=`-Tag wird nur mit anderen `=`-Tags verglichen, nicht mit Titelnamen. Es müssen also **alle** betroffenen Titel getaggt werden.
- Für die Obergrenze „kein Künstler zu oft“ ist die Normalisierung (Kapitel 4.5) das passende Mittel, nicht das `=`-Tag.

### 8.3 Sondertags in anderen Einstellungen

`@`- und `=`-Tags sind auch in Gewichtung, Tag-Pattern, Titelabfolge und Programmelementen auswählbar. Besonders nützlich ist die Gewichtung eines Datumstags: `@01.12.-24.12. Advent` mit „viel häufiger“ bevorzugt die Titel im Dezember; außerhalb sind sie ohnehin ausgeschlossen.

---

## 9. Ablauf im Script

### 9.1 Vorrat aufbauen (`TrackPool`)

1. Nachrichtenblock am Anfang der Playlist erkennen. Werbetrigger, Trenner, Jingles, gebundene Tracks und Tracks von Programmelementen aussortieren.
2. Jeden übrigen Titel bewerten: Zufallswert 100 – 600, mal Gewichtung, plus Aufschlag für kürzlich gespielte Titel. Niedriger ist besser. Titel mit unpassendem Datumstag oder „gar nicht“ entfallen.
3. Je Artist höchstens „Max. Titel pro Artist“ behalten, dann die besten Titel nehmen, bis der Block gefüllt ist.
4. Titel eines Artists gleichmäßig auf Abschnitte verteilen. Gerade gelaufene Artists beginnen nicht im ersten Abschnitt. Innerhalb der Abschnitte mischen.
5. Ist die Sendedauer nicht erreicht, folgt ein weiterer Durchlauf (höchstens 20).

### 9.2 Termine planen (`Scheduler`)

Nachrichten, Jingles, Werbetrigger und Programmelemente bekommen Wunschzeiten.

### 9.3 Zusammenbauen

Titel für Titel: fällige Termine einfügen, dann den besten nächsten Song, dazu gebundene und gekoppelte Tracks. Ohne Muster werden bis zu 6 Kandidaten verglichen; Strafpunkte: Künstler gesperrt 3, gleicher Name oder gleiches `=`-Tag 3, verletzte Titelabfolge 1. Der Kandidat mit den wenigsten Punkten gewinnt.

### 9.4 Harte und weiche Regeln

| Hart | Weich |
|---|---|
| Datumstags | Künstlerabstand 30 Minuten (ohne Muster) |
| Gewichtung „gar nicht“ | Namensgleichheit innerhalb von n Titeln |
| Max. Titel pro Artist je Durchlauf | Regeln für Titelabfolge |
| „völlig ausschließen“ je Durchlauf | übrige Gewichtungen |
| Künstlersperre 60 Minuten mit Muster | „ganz ausschließen“, wenn der Vorrat nicht reicht |
| Mindestabstände gebundener Jingles | alle Uhrzeiten |

---

## 10. Rezepte

**Weihnachtsmusik nur in der Saison, dann aber oft**
Titel mit `@01.12.-26.12. Weihnachten` taggen. Shuffle-Optionen → *Bevorzugte Titel*: dieses Tag auf „viel häufiger“. Voraussetzung: Der Vorrat ist deutlich größer als die Sendedauer, sonst Blocklänge 2 – 3 Stunden setzen.

**Alle 20 Minuten ein Jingle, zum Start ein Opener**
Opener an den Anfang der Playlist, danach ein Song. Grundeinstellungen → *Allgemein*: „Jingle am Anfang der Playlist nicht verschieben“ und „alle 20 Minuten ein Jingle platzieren“. Kein Tag-Pattern mit Jingles verwenden.

**Zwischen je zwei Songs ein Jingle nach Muster**
Tag-Pattern `song`, `song`, `jingle`.

**Nachrichten mit Jingle davor und danach**
Playlist-Anfang: Jingle, Nachrichten, Jingle. Shuffle-Optionen: stündlich, zwischen Minute 59 und 15.

**Werbung um 20 und 50 mit Trenner**
Grundeinstellungen → *Werbetrigger* aktivieren, Position 1 = 20, Position 2 = 50, Trenner wählen, Kollision „nur Werbetrigger einfügen“. Trigger und Trenner in die Playlist aufnehmen, am einfachsten über *Befüllen* mit „Ad-Trigger hinzufügen“.

**Künstler-Ident vor Songs einer Band, höchstens alle 60 Minuten**
Grundeinstellungen → *Gebundene Jingles*: Regel mit Track = Ident, Position „vor“, Typ „Künstler“, Name der Band, Abstand 60. Ident in die Playlist aufnehmen.

**Zeitansage zur vollen Stunde**
Ansagen als Wortbeitrag hochladen, Titel „0 Uhr“ bis „23 Uhr“, Tag `Zeitansage`. Programmelement: Wortbeitrag, Tag `Zeitansage`, Trackauswahl „Track enthält Uhrzeit (Stunde)“. Zeitplan: regelmäßig, Minute 0, stündlich. Den Hinweis geben, dass die Ansage einige Minuten nach der vollen Stunde laufen kann.

**Adventskalender**
24 Beiträge mit `01.12.` bis `24.12.` im Titel, Tag `Kalender`. Programmelement mit Trackauswahl „Track enthält Datum“, feste Stunde.

**Coverversionen auf Abstand**
Alle Versionen mit demselben `=`-Tag versehen, „Vermeide Wiederholungen gleichnamiger Titel“ auf z. B. 30 setzen.

**Höchstens zwei ruhige Titel hintereinander**
Regeln für Titelabfolge: Wenn `ruhig`, `ruhig` → „verwende nicht“ → `ruhig`.

**Neue Titel häufiger spielen**
Tag `Neu` vergeben und unter *Bevorzugte Titel* auf „viel häufiger“ setzen. Das Tag muss später von Hand entfernt werden.

---

## 11. Fehlersuche

| Beobachtung | Wahrscheinliche Ursache und Abhilfe |
|---|---|
| Einstellung wirkt gar nicht | Titelreihenfolge steht nicht auf „auf dem Server shuffeln“ oder es ist ein anderes Verfahren gewählt. Prüfen, ob die Option in den kopierten Shuffle Opts steht. |
| Titel wird nie gespielt | Datumstag passt nicht; Gewichtung „gar nicht“; Titel gehört zu einem Programmelement mit „vom Shuffeln ausschließen“; Tag-Pattern enthält keines seiner Tags; viele Titel desselben Artists |
| Titel läuft trotz Datumstag immer | Schreibfehler im Tag (Kapitel 8.1) |
| Gewichtung ohne Wirkung | Vorrat nicht größer als die Sendedauer; mehr Titel oder Blocklänge setzen |
| Titel wiederholen sich in einer Sendung | Vorrat zu klein oder Blocklänge sehr kurz |
| Zu wenige Titel eines Artists | Normal: höchstens einer pro Stunde Sendezeit |
| Artist läuft zu dicht hintereinander | Schreibweisen über *Normalisierung* gleichsetzen; zu wenige verschiedene Artists |
| Keine Jingles | keine Jingles in der Playlist; alle gebunden oder „und davor“ |
| Jingle-Abstand wird nicht eingehalten | Tag-Pattern enthält Jingles; Kollision mit anderen Jingles oder Nachrichten |
| Opener läuft jede Stunde vor den Nachrichten | Nachrichten-Track steht direkt hinter dem Opener (Kapitel 5.2) |
| Opener fehlt | Jingle steht nicht an erster Stelle; Option aus; Tag-Pattern enthält Jingles; Sendung beginnt mit Nachrichten |
| Werbetrigger fehlen | Trigger nicht in der Playlist |
| Werbetrigger um :15 und :45 statt an der gewünschten Position | Option „Werbetrigger … einfügen“ im Profil ausgeschaltet, Trigger aber in der Playlist |
| Gebundenes Jingle läuft nicht | Jingle nicht in der Playlist; Mindestabstand der Regel oder Gruppe |
| Gebundenes Jingle läuft bei allen Songs | Suchbegriff ohne lateinische Buchstaben oder Ziffern oder sehr kurz |
| Programmelement läuft nicht | Tracks nicht in der Playlist; falscher Typ unter „Spiele einen“; Datumstag; Sendung läuft zur Zeit nicht; „regelmäßig + einmalig“ mit verstrichener Minute |
| Element-Tracks laufen auch im normalen Programm | „vom Shuffeln ausschließen“ nicht aktiv oder Tracktyp passt nicht |
| `=`-Tag ohne Wirkung | „Vermeide Wiederholungen gleichnamiger Titel“ steht auf 0 |
| Von einer Gruppe läuft nur noch ein Titel | „Wiederholungen völlig ausschließen“ mit breitem `=`-Tag |
| Tag-Pattern wird ignoriert | weniger als 60 Minuten passende Titel |

---

## 12. Vollständiges Beispiel

Ein Benutzer hat eingestellt:

- **Profil:** Opener geschützt, alle 20 Minuten ein Jingle, Wortbeiträge an folgenden Titel gekoppelt, Werbetrigger bei 20 / 50 mit Trenner 5001, nur Trigger bei Kollision, ein gebundenes Jingle 5002 vor Songs mit dem Tag `Top 10` im Abstand von 60 Minuten, Trenner ` feat` und ` ft`, P!nk = Pink
- **Playlist:** höchstens 2 Titel pro Artist, Blocklänge 3, die letzten 6 Stunden vermeiden, `Neu` viel häufiger, `Party` gar nicht, gleichnamige Titel innerhalb von 30 vermeiden, Nachrichten stündlich zwischen 59 und 15, höchstens zwei ruhige Titel hintereinander, eine Begrüßung täglich um 8:05 Uhr

„Shuffle Opts kopieren“ liefert (Reihenfolge der Einträge kann abweichen):

```json
{
  "preserveAllJingles": 0,
  "jingleInterval": 20,
  "jingleOrder": "shuffle_repeat",
  "protectFirstJingle": 1,
  "wordDistribution": "link_next",
  "artistSeparators": [" feat", " ft"],
  "artistAliases": { "P!nk": "Pink" },
  "adTrigger": 0,
  "adSeparator": 5001,
  "adPositions": [20, 50],
  "adJingleCollisionStrategy": "remove_jingle",
  "trackRuleJingleCollisionStrategy": "keep_both",
  "trackRuleGroupCollisionStrategy": "all",
  "trackRuleGroups": {
    "Standard": { "minDistance": 0, "multiMatchSelection": "all" }
  },
  "trackRules": [
    {
      "groupName": "Standard",
      "trackId": 5002,
      "filter": "Top 10",
      "filterType": "tag",
      "position": "before",
      "minDistance": 60
    }
  ],
  "maxTracksPerArtist": 2,
  "blockLength": 3,
  "avoidRepeat": 6,
  "tagWeights": { "Neu": 2, "Party": -9 },
  "trackNameLimit": 30,
  "newsInterval": 60,
  "newsMin": 59,
  "newsMax": 15,
  "tagSequences": [
    { "pattern": ["ruhig", "ruhig"], "not": true, "next": "ruhig" }
  ],
  "scheduled": [
    {
      "id": "6f1d3c1e-0000-0000-0000-000000000000",
      "tag": "Begrüßung",
      "trackType": "moderation",
      "selection": "calculatedaily",
      "version": 2,
      "exclude": true,
      "hour": 8,
      "minute": 5
    }
  ]
}
```

In der Playlist müssen dafür stehen: der Opener an erster Stelle, dahinter Songs, weitere Jingles, Standard-Werbetrigger, Jingles 5001 und 5002, der Nachrichten-Track (nicht direkt hinter dem Opener) und die mit `Begrüßung` getaggten Wortbeiträge.

---

## 13. Anhang: Script-Quelltext

Maßgeblich bei Detailfragen. `StationAdmin.ts`, v4.6.0:

```typescript
// StationAdmin v4.6.0
// 29.12.2026

// Type definitions

interface Track {
  id: number;
  title: string | null;
  artist: string | null;
  album?: string;
  type: string;
  duration: number;
  tags: string[];
  // runtime-assigned fields
  score?: number;
  penalty?: number;
  use?: boolean;
  plays?: number;
  normTitle?: string;
  groupTags?: string[];
  artistNormalized?: string;
  boundTo?: number[];
  linked?: boolean;
  position?: number;
}

interface TrackStat {
  id: number;
  artist: { name: string } | null;
  started_at: string;
  ends_at: string;
  type: string;
}

interface Artist {
  name: string;
  tracks: Track[];
  score: number;
}

interface TagWeight {
  [tag: string]: number;
}

interface TrackRule {
  active?: boolean;
  filter: string;
  filterType: 'tag' | 'artist' | 'title' | 'artist_title' | 'album';
  groupName: string;
  minDistance: number;
  trackId: number;
  position: 'before' | 'after';
  lastPlay?: number;
  term?: string;
}

interface TrackRuleGroup {
  minDistance: number;
  multiMatchSelection?: 'all' | 'first' | 'any';
  lastPlay?: number;
}

interface TagSequenceRule {
  pattern: string[] | null;
  index: number;
  next?: string;
  not?: boolean;
}

interface ScheduledRule {
  tag: string;
  selection: string;
  trackType?: string;
  version?: number;
  index?: number;
  exclude?: boolean;
  interval?: number;
  minute: number;
  hour?: number;
  day?: number;
  introJingleId?: number;
  tracks?: Track[];
  trackIdxs?: number[];
  timeTracks?: Track[];
  groupName?: string;
  lastPlay?: number;
  minDistance?: number;
}

interface ScheduledElement {
  tracks?: Track[];
  trackCandidates?: Track[];
  introTracks?: Track[];
  minTime: number;
  maxTime: number;
  jingleCollision: string;
  type: string;
  // news blocks: songs to be selected during assembly, each replacing its placeholder in tracks
  lateSelections?: Array<{ placeholder: Track; candidates: Track[] }>;
  preBlockArtist?: string;
}

interface BoundTrackMap {
  [trackId: number]: Track & { rules?: TrackRule[] };
}

interface BoundResult {
  before: Array<{ track: Track; rule: TrackRule; replaceLast?: boolean }>;
  after: Array<{ track: Track; rule: TrackRule; skipNext?: boolean }>;
}

interface ShuffleOptions {
  duration?: number;
  blockLength?: number;
  maxTracksPerArtist?: number;
  tagWeights?: TagWeight;
  artistSeparators?: string[];
  artistAliases?: { [key: string]: string };
  wordDistribution?: string;
  preserveAllJingles?: number;
  avoidRepeat?: number;
  excludePreviousTracks?: number;
  trackNameLimit?: number;
  adPositions?: number[];
  adJingleCollisionStrategy?: string;
  trackRules?: TrackRule[];
  trackRuleGroups?: { [groupName: string]: TrackRuleGroup };
  trackRuleJingleCollisionStrategy?: string;
  trackRuleGroupCollisionStrategy?: string;
  scheduled?: ScheduledRule[];
  newsInterval?: number;
  newsMin?: number;
  newsMax?: number;
  firstJingleAfterNews?: boolean;
  tagSequences?: TagSequenceRule[];
  tagPattern?: string[];
  random?: () => number;
  debug?: boolean;
  time?: string;
  jingleOrder?: string;
  jingleInterval?: number;
  adTrigger?: number;
  adSeparator?: number;
  protectFirstJingle?: boolean;
}

// Main shuffle function

(function (tracks: Track[], opts: ShuffleOptions, trackStats: TrackStat[] | null) {
  const SONG = "song";
  const JINGLE = "jingle";
  const MODERATION = "moderation";
  const NEWS = "news";

  // Time setup
  if ('time' in opts) {
    let ts = Date.parse(opts.time!);
    Date.now = () => ts;
  }
  var executionTime: number = Date.now();
  const MIN = 60000;
  const HOUR = 3600000;
  var startTime: number = executionTime + 1000 * 120; // best guess - will try to refine with track stats
  var duration: number = (opts.duration ?? 64800) < 64800 ? opts.duration! : 64800;
  var trackNameLimit: number = opts.trackNameLimit ?? 0;
  var trackRulesEnabled: boolean = 'trackRules' in opts;
  var schedulingRulesEnabled: boolean = 'scheduled' in opts;
  var firstJingleAfterNews: boolean = opts.firstJingleAfterNews ?? true;
  var tagPattern: string[] = opts.tagPattern ?? [];

  class TrackRuleEngine {
    boundTracks: BoundTrackMap = {};
    trackRules: TrackRule[] = opts.trackRules;
    trackRuleGroups: { [groupName: string]: TrackRuleGroup } = opts.trackRuleGroups;
    trackRuleJingleCollisionStrategy: string = opts.trackRuleJingleCollisionStrategy;
    trackRuleGroupCollisionStrategy: string = opts.trackRuleGroupCollisionStrategy;
    scheduled: ScheduledRule[] | undefined = opts.scheduled;

    initialize(): void {
      if (trackRulesEnabled) {
        for (var i = 0; i < this.trackRules!.length; i++) {
          var trackId = this.trackRules![i].trackId;
          this.boundTracks[trackId] = {} as Track & { rules?: TrackRule[] };
          this.trackRules![i].lastPlay = startTime - HOUR * 24;
          if (!('rules' in this.boundTracks[trackId])) {
            this.boundTracks[trackId].rules = [];
          }
          this.boundTracks[trackId].rules!.push(this.trackRules![i]);
        }
      }
    }

    initializeSchedulingBoundTracks(): void {
      if (schedulingRulesEnabled) {
        for (var i = 0; i < this.scheduled!.length; i++) {
          if ('introJingleId' in this.scheduled![i]) {
            this.boundTracks[this.scheduled![i].introJingleId!] = {} as Track & { rules?: TrackRule[] };
          }
        }
      }
    }

    activateRules(): void {
      if (trackRulesEnabled) {
        for (var i = 0; i < this.trackRules!.length; i++) {
          this.trackRules![i].active = 'type' in this.boundTracks[this.trackRules![i].trackId];
        }
      }
    }

    processTrackStats(trackStats: TrackStat[]): void {
      if (trackRulesEnabled) {
        for (var i = 0; i < trackStats.length; i++) {
          if (trackStats[i].id in this.boundTracks && 'rules' in this.boundTracks[trackStats[i].id]) {
            for (var r = 0; r < this.boundTracks[trackStats[i].id].rules!.length; r++) {
              this.markRuleApplied(this.boundTracks[trackStats[i].id].rules![r], Date.parse(trackStats[i].started_at));
            }
          }
        }
      }
    }

    normalizeTerm(term: string): string {
      if (term) {
        term = term.toLowerCase();
        return term.replace(/\W/g, "");
      }
      else {
        return "";
      }
    }

    isBoundTo(track: Track, rule: TrackRule): boolean {
      if (rule.filterType == 'tag') {
        return track.tags.includes(rule.filter);
      }
      if (!('term' in rule)) {
        rule.term = this.normalizeTerm(rule.filter);
      }

      switch (rule.filterType) {
        case 'artist':
          return this.normalizeTerm(track.artist).includes(rule.term!);
        case 'title':
          return this.normalizeTerm(track.title).includes(rule.term!);
        case 'album':
          return this.normalizeTerm(track.album).includes(rule.term!);
        case 'artist_title':
          return this.normalizeTerm((track.artist) + " " + (track.title)).includes(rule.term!);
        default:
          return false;
      }
    }

    filterApplicableRules(rules: TrackRule[]): TrackRule[] {
      var rulesByGroup: { [groupName: string]: TrackRule[] } = {};
      var groupNames: string[] = [];
      for (var i = 0; i < rules.length; i++) {
        var rule = rules[i];
        var groupName = rule.groupName != null ? rule.groupName : "-";
        if (!(groupName in rulesByGroup)) {
          rulesByGroup[groupName] = [];
          groupNames.push(groupName);
        }
        rulesByGroup[groupName].push(rule);
      }
      if (groupNames.length > 1 && this.trackRuleGroupCollisionStrategy != 'all') {
        var idx = this.trackRuleGroupCollisionStrategy == 'first' ? 0 : Math.floor(random() * groupNames.length);
        var selectedGroupName = groupNames[idx];
        groupNames = [];
        groupNames.push(selectedGroupName);
      }

      var filtered: TrackRule[] = [];
      for (var g = 0; g < groupNames.length; g++) {
        var group = this.trackRuleGroups![groupNames[g]];
        if (group == null || group.multiMatchSelection == 'all' || rulesByGroup[groupNames[g]].length == 1) {
          filtered = filtered.concat(rulesByGroup[groupNames[g]]);
        } else if (group.multiMatchSelection == 'first') {
          filtered.push(rulesByGroup[groupNames[g]][0]);
        } else {
          var idx = Math.floor(random() * rulesByGroup[groupNames[g]].length);
          filtered.push(rulesByGroup[groupNames[g]][idx]);
        }
      }
      return filtered;
    }

    markRuleApplied(rule: TrackRule, time: number): number {
      rule.lastPlay = time;
      if (rule.groupName in this.trackRuleGroups!) {
        this.trackRuleGroups![rule.groupName].lastPlay = time;
      }
      return time + this.boundTracks[rule.trackId].duration * 1000;
    }

    getBoundTracksForSong(song: Track, currentTime: number, lastTrack: Track | null, nextTrack: Track | null): BoundResult {
      var result: BoundResult = { before: [], after: [] };
      if (!trackRulesEnabled) return result;

      if (!('boundTo' in song)) {
        song.boundTo = [];
        for (var r = 0; r < this.trackRules!.length; r++) {
          if (this.trackRules![r].active && this.isBoundTo(song, this.trackRules![r])) {
            song.boundTo.push(r);
          }
        }
      }

      if (song.boundTo!.length == 0) return result;

      var applicableRules: TrackRule[] = [];
      for (var r = 0; r < song.boundTo!.length; r++) {
        var rIdx = song.boundTo![r];
        var group = this.trackRuleGroups![this.trackRules![rIdx].groupName];
        var ruleTimeMatch = currentTime - this.trackRules![rIdx].lastPlay! > this.trackRules![rIdx].minDistance * 60000;
        var groupTimeMatch = group == null || !('lastPlay' in group) || currentTime - group.lastPlay! > group.minDistance * 60000;
        if (ruleTimeMatch && groupTimeMatch) {
          applicableRules.push(this.trackRules![rIdx]);
        }
      }

      if (applicableRules.length > 1) {
        applicableRules = this.filterApplicableRules(applicableRules);
      }

      if (applicableRules.length > 0) {
        var lastIsJingle = lastTrack != null && lastTrack.type == JINGLE;
        var nextIsJingle = nextTrack != null && nextTrack.type == JINGLE;
        for (var r = 0; r < applicableRules.length; r++) {
          var rule = applicableRules[r];
          var isJingle = this.boundTracks[rule.trackId].type == JINGLE;
          if (rule.position == 'before') {
            if (isJingle && lastIsJingle) {
              switch (this.trackRuleJingleCollisionStrategy) {
                case 'keep_both':
                  result.before.push({ track: this.boundTracks[rule.trackId], rule: rule });
                  break;
                case 'keep_rule_jingle':
                  result.before.push({ track: this.boundTracks[rule.trackId], rule: rule, replaceLast: true });
                  break;
                case 'keep_standard_jingle':
                  break;
              }
            }
            else {
              result.before.push({ track: this.boundTracks[rule.trackId], rule: rule });
            }
          }
          else {
            if (isJingle && nextIsJingle) {
              switch (this.trackRuleJingleCollisionStrategy) {
                case 'keep_both':
                  result.after.push({ track: this.boundTracks[rule.trackId], rule: rule });
                  break;
                case 'keep_rule_jingle':
                  result.after.push({ track: this.boundTracks[rule.trackId], rule: rule, skipNext: true });
                  break;
                case 'keep_standard_jingle':
                  break;
              }
            }
            else {
              result.after.push({ track: this.boundTracks[rule.trackId], rule: rule });
            }
          }
        }
      }

      return result;
    }
  }

  class Scheduler {
    scheduledTracks: ScheduledElement[] = [];
    selectorTags: { [tag: string]: ScheduledRule[] } = {};
    newsTracks: Track[] = [];
    firstJingle: Track | undefined;
    jingles: Track[] = [];
    adTrigger: Track | undefined;
    adSeparator: Track | undefined;
    lastJinglePlay: number = -1;
    lastNewsStarted: number = 0;
    startsWithNews: boolean = false;
    lastStartedAt: { [id: number]: number } = {};
    private trackRuleEngine: TrackRuleEngine;
    jingleOrder: string = opts.jingleOrder ?? 'shuffle_repeat';
    jingleInterval: number = opts.jingleInterval;
    adJingleCollisionStrategy: string = opts.adJingleCollisionStrategy ?? 'keep_both';
    adPositions: number[] = opts.adPositions != null && opts.adPositions.length > 1 ? opts.adPositions : [15, 45];
    newsInterval: number = opts.newsInterval ?? 60;
    newsMin: number = opts.newsMin ?? 59;
    newsMax: number = opts.newsMax ?? 15;

    constructor(trackRuleEngine: TrackRuleEngine) {
      this.trackRuleEngine = trackRuleEngine;
    }

    initializeSelectorTags(): void {
      if (schedulingRulesEnabled) {
        var scheduled = this.trackRuleEngine.scheduled;
        for (var i = 0; i < scheduled!.length; i++) {
          if (!(scheduled![i].tag in this.selectorTags)) {
            this.selectorTags[scheduled![i].tag] = [];
          }
          this.selectorTags[scheduled![i].tag].push(scheduled![i]);
        }
      }
    }

    processTrackStats(trackStats: TrackStat[]): void {
      for (var i = 0; i < trackStats.length; i++) {
        var started = Date.parse(trackStats[i].started_at);
        this.lastStartedAt[trackStats[i].id] = started;
        if (trackStats[i].type == JINGLE) {
          var diff = Math.floor((executionTime - started) / MIN);
          this.lastJinglePlay = diff;
        }
        if (trackStats[i].id == 1) {
          this.lastNewsStarted = started;
        }
      }
    }

    private pushScheduledJingle(track: Track, minTime: number): void {
      this.scheduledTracks.push({
        tracks: [track],
        minTime: minTime - 30000,
        maxTime: minTime + MIN * 6,
        jingleCollision: 'skip_scheduled',
        type: JINGLE
      });
    }

    scheduleJingles(): void {
      var addFirstJingle = this.firstJingle != null && !this.startsWithNews;
      if (!addFirstJingle && this.jingles.length == 0) return;
      if (addFirstJingle && this.jingles.length == 0) {
        this.pushScheduledJingle(this.firstJingle!, startTime);
        return;
      }

      if (this.jingleOrder != 'preserve') {
        shuffle(this.jingles);
      }

      var jingleIntervalMin = 0;
      if (this.jingleInterval !== undefined) {
        jingleIntervalMin = this.jingleInterval;
      }
      if (jingleIntervalMin == 0) {
        var numJingles = addFirstJingle ? this.jingles.length + 1 : this.jingles.length;
        // at least 1 minute - an interval of 0 would never advance the scheduling loop below
        jingleIntervalMin = Math.max(1, Math.floor((duration / numJingles) / 60));
      }
      var jingleIntervalMs = jingleIntervalMin * 60 * 1000;

      var newsJingleTimes: number[] = [];
      for (var n = 0; n < this.scheduledTracks.length; n++) {
        if (this.scheduledTracks[n].type == NEWS && this.scheduledTracks[n].tracks) {
          var trackTime = this.scheduledTracks[n].minTime;
          for (var nt = 0; nt < this.scheduledTracks[n].tracks!.length; nt++) {
            if (this.scheduledTracks[n].tracks![nt].type == JINGLE) {
              newsJingleTimes.push(trackTime);
              log("News jingle at " + new Date(trackTime).toLocaleTimeString());
            }
            trackTime += this.scheduledTracks[n].tracks![nt].duration * 1000;
          }
        }
      }

      var jingleOffset = 0;
      var jingleIdx = 0;
      var time = startTime;

      if (addFirstJingle) {
        this.pushScheduledJingle(this.firstJingle!, startTime);
        jingleOffset = jingleIntervalMs;
        time = startTime + jingleOffset;
      }
      else {
        if (this.lastJinglePlay > -1) {
          jingleOffset = Math.max(0, jingleIntervalMin - this.lastJinglePlay) * MIN;
        }
        else {
          jingleOffset = Math.floor((random() * jingleIntervalMs));
        }
        time = startTime + jingleOffset;
      }

      if(newsJingleTimes.length > 0 && this.startsWithNews) {
        time = newsJingleTimes[0];
      }

      var endTime = startTime + duration * 1000;
      var jingleCnt = 0;
      var newsJingleIdx = 0;
      while (time < endTime) {
        while (newsJingleIdx < newsJingleTimes.length && time >= newsJingleTimes[newsJingleIdx] + jingleIntervalMs) {
          newsJingleIdx++;
        }
        var resetBase = -1;
        if (newsJingleIdx < newsJingleTimes.length
            && time >= newsJingleTimes[newsJingleIdx] - (jingleIntervalMs / 3)
            && time < newsJingleTimes[newsJingleIdx] + jingleIntervalMs) {
          resetBase = newsJingleTimes[newsJingleIdx];
        }
        if (resetBase > -1) {
          jingleOffset = resetBase + jingleIntervalMs - startTime;
          jingleCnt = 0;
          time = startTime + jingleOffset;
          continue;
        }

        this.pushScheduledJingle(this.jingles[jingleIdx], time);
        log("jingle at " + new Date(time).toLocaleTimeString());

        jingleIdx++;
        if (jingleIdx == this.jingles.length) {
          jingleIdx = 0;
          if (this.jingleOrder == 'shuffle_repeat') {
            shuffle(this.jingles);
          }
        }

        jingleCnt++;
        time = startTime + jingleOffset + jingleCnt * jingleIntervalMs;
      }
    }

    private isInNewsTimeframe(minutes: number): boolean {
      if (this.newsMax > this.newsMin) {
        return minutes >= this.newsMin && minutes <= this.newsMax;
      }
      else {
        var diff = 60 - this.newsMin;
        var m = (minutes + diff) % 60;
        return m >= 0 && m <= this.newsMax + diff;
      }
    }

    scheduleNews(): void {
      var scheduledTracks: Track[] = this.newsTracks.slice();
      var jingleCollision = 'keep_both';
      if (scheduledTracks.some(t => t.type === JINGLE)) {
        jingleCollision = 'remove_jingle';
      }

      
      // Adjust length
      for (var i = 0; i < this.newsTracks.length; i++) {
        switch (this.newsTracks[i].id) {
          case 1: // Nachrichten und Wetter
            this.newsTracks[i].duration = 165;
            break;
          case 2: // Nachrichten
            this.newsTracks[i].duration = 140;
            break;
          case 3: // Wetter
            this.newsTracks[i].duration = 30;
            break;
        }
      }

      var ts = new Date();
      var time = startTime;
      var endTime = startTime + duration * 1000;
      var noNewsAfter = endTime - MIN * 15;

      while (time < noNewsAfter) {
        ts.setTime(time);
        ts.setSeconds(0);
        if (this.isInNewsTimeframe(ts.getMinutes()) && ts.getTime() - this.lastNewsStarted > 1000 * 30 * 45) {
          if (time == startTime) this.startsWithNews = true;
          var diff = ts.getMinutes() < this.newsMax ? this.newsMax - ts.getMinutes() : this.newsMax + 60 - ts.getMinutes();
          var scheduledNews: ScheduledElement = {
            tracks: scheduledTracks,
            minTime: ts.getTime(),
            maxTime: ts.getTime() + MIN * diff,
            jingleCollision: jingleCollision,
            type: NEWS
          } as ScheduledElement;
          this.scheduledTracks.push(scheduledNews);
          log("schedule news: " + ts.toLocaleString() + ", max = " + new Date(scheduledNews.maxTime).toLocaleString());

          time += this.newsInterval * MIN;
          if (ts.getMinutes() != this.newsMin) time -= MIN * 15;
        }
        else {
          time += MIN;
        }
      }
    }

    private scheduleAdTriggerAt(adTracks: Track[], time: number): void {
      this.scheduledTracks.push({
        tracks: adTracks,
        minTime: time,
        maxTime: time + MIN * 25,
        jingleCollision: this.adJingleCollisionStrategy == 'move_adtrigger' ? 'move' : this.adJingleCollisionStrategy,
        type: 'adTrigger'
      });
    }

    scheduleAdTriggers(): void {
      var adTracks: Track[] = [];
      if (this.adSeparator != null) {
        adTracks.push(this.adSeparator);
      }
      adTracks.push(this.adTrigger!);

      var position1 = this.adPositions[0];
      var position2 = this.adPositions[1];

      var diff = position2 - position1;
      if (diff < 20 || diff > 40) {
        if (position1 > 30) {
          position1 = 30;
        }
        if (diff < 20) {
          position2 = position1 + 20;
        } else if (diff > 40) {
          position2 = position1 + 40;
        }
      }

      var ts = new Date();
      ts.setTime(startTime);
      ts.setSeconds(0);
      var startHour = ts.getHours();
      var endTime = startTime + duration * 1000;
      var endHour = startHour + (duration / 3600);

      ts.setSeconds(0);
      ts.setMilliseconds(0);

      for (var h = startHour; h <= endHour; h++) {
        ts.setMinutes(position1);
        if (ts.getTime() > startTime && ts.getTime() < endTime) {
          this.scheduleAdTriggerAt(adTracks, ts.getTime());
        }
        ts.setMinutes(position2);
        if (ts.getTime() > startTime && ts.getTime() < endTime) {
          this.scheduleAdTriggerAt(adTracks, ts.getTime());
        }
        ts.setMinutes(0);
        ts.setTime(ts.getTime() + 3600000);
      }
    }

    private scheduleByRule(rule: ScheduledRule): void {
      log("schedule " + rule.tag);

      var ts = new Date();
      ts.setTime(startTime);
      var startHour = ts.getHours();
      var endTime = startTime + duration * 1000;
      var endHour = startHour + (duration / 3600);
      var dayFilter = 'day' in rule ? rule.day! : -1;

      var trackIdx = 0;
      var trackIdxInc = 1;
      var boundToNews = false;
      var useLateSelection = false;
      var acceptsDay = (day: number): boolean => dayFilter == -1 || dayFilter == day ||
        (dayFilter == -2 && day > 0 && day < 6) ||
        (dayFilter == -3 && (day == 0 || day == 6));
      var introTracks: Track[] = [];
      if ('introJingleId' in rule && rule.introJingleId! in this.trackRuleEngine.boundTracks && 'type' in this.trackRuleEngine.boundTracks[rule.introJingleId!]) {
        introTracks.push(this.trackRuleEngine.boundTracks[rule.introJingleId!]);
      }
      var dateMatches: Track[] = [];
      var timeMatches: Track[][] = [];
      var pickTrack = (hour: number): Track | null => {
        if (trackIdx > -1) return rule.tracks![trackIdx];
        var pool = trackIdx == -2 ? timeMatches[hour] : (trackIdx == -3 ? dateMatches : null);
        if (!pool || pool.length == 0) return null;
        return pool.length == 1 ? pool[0] : pool[Math.floor(random() * pool.length)];
      };

      if (rule.selection == 'rotate') {
        var maxTime = 0;
        for (var t = 0; t < rule.tracks!.length - 1; t++) {
          if (rule.tracks![t].id in this.lastStartedAt && this.lastStartedAt[rule.tracks![t].id] > maxTime) {
            trackIdx = (t + 1) % rule.tracks!.length;
            maxTime = this.lastStartedAt[rule.tracks![t].id];
          }
        }
      }
      else if (rule.selection == 'calculatedaily') {
        trackIdx = Math.floor(startTime / (HOUR * 24)) % rule.tracks!.length;
        trackIdxInc = 0;
      }
      else if (rule.selection == 'date') {
        var day = ts.getDate() < 10 ? "0" + ts.getDate() : "" + ts.getDate();
        var mon = ts.getMonth() < 9 ?"0" + (ts.getMonth() + 1) : "" + (ts.getMonth() + 1);
        var dateStr = day + "." + mon + ".";
        trackIdx = -1;
        for (var t = 0; t < rule.tracks!.length; t++) {
          if ((rule.tracks![t].title || "").includes(dateStr) || (rule.tracks![t].album || "").includes(dateStr)) {
            dateMatches.push(rule.tracks![t]);
          }
        }
        if (dateMatches.length > 0) trackIdx = -3;
        trackIdxInc = 0;
      }
      else if (rule.selection == 'time') {
        timeMatches = [];
        var re = /\d+/g;
        for (var t = 0; t < rule.tracks!.length; t++) {
          var str = (rule.tracks![t].title || "") + " " + (rule.tracks![t].album || "");
          var m: RegExpExecArray | null;
          re.lastIndex = 0;
          while ((m = re.exec(str)) !== null) {
            var n = parseInt(m[0]);
            if (!isNaN(n) && n >= 0 && n < 24) {
              if (!timeMatches[n]) timeMatches[n] = [];
              if (timeMatches[n].indexOf(rule.tracks![t]) < 0) timeMatches[n].push(rule.tracks![t]);
            }
          }
        }
        trackIdx = -2;
        trackIdxInc = 0;
      }
      else if (rule.selection == 'index') {
        trackIdx = rule.index! - 1 < rule.tracks!.length ? rule.index! - 1 : -1;
        trackIdxInc = 0;
      } else {
        shuffle(rule.tracks!);
        if (rule.tracks!.length > 1 && rule.tracks![0].type == SONG &&
            rule.tracks!.some(t => t.artistNormalized !== rule.tracks![0].artistNormalized)) {
          useLateSelection = true;
        }
      }

      if (trackIdx == -1) return;

      var hours: number[] = [];
      var minutes: number[] = [];
      minutes.push(rule.minute);
      if ('hour' in rule) {
        if (rule.hour == -2) {
          rule.hour = (startHour + Math.floor(random() * (duration / 3600))) % 24;
          rule.minute = Math.floor(random() * 60);
          minutes = [];
          minutes.push(rule.minute);
        }
        else if (rule.hour == -3 || rule.hour == -4) {
          boundToNews = true;
        }
        if (rule.hour! > -1) {
          hours.push(rule.hour!);
        }
      }
      else if ('interval' in rule) {
        var step = rule.interval! > 0 ? rule.interval! : (rule.interval! < 0 ? 1 : 99);
        for (var h = startHour; h <= endHour; h += step) {
          hours.push(h);
        }
        if (rule.interval! < -1) {
          step = -rule.interval!;
          for (var mm = rule.minute + step; mm < 60; mm += step) {
            minutes.push(mm);
          }
        }
      }

      for (var i = 0; i < hours.length; i++) {
        ts.setTime((hours[i] % 24) >= startHour ? startTime : startTime + HOUR * 24);
        ts.setHours(hours[i] % 24);
        ts.setSeconds(0);
        if (!acceptsDay(ts.getDay())) continue;

        for (var j = 0; j < minutes.length; j++) {
          ts.setMinutes(minutes[j]);
          if (ts.getTime() > executionTime && ts.getTime() < startTime + duration * 1000) {
            var scheduledElement: ScheduledElement = {
              minTime: ts.getTime(),
              maxTime: ts.getTime() + MIN * 15,
              jingleCollision: 'keep_both',
              type: 'rule'
            } as ScheduledElement;

            if (useLateSelection) {
              scheduledElement.trackCandidates = rule.tracks!.slice();
              if (introTracks.length > 0) {
                scheduledElement.introTracks = introTracks;
              }
              log("schedule late selection at " + ts.toLocaleString() + ": " + rule.tracks!.length + " candidates");
            } else {
              var selTracks: Track[] = introTracks.slice();
              var track = pickTrack(hours[i] % 24);
              if (track == null || track == undefined) continue;
              log("schedule at " + ts.toLocaleString() + ": " + trackIdx + " of " + rule.tracks!.length + " " + track.title);
              selTracks.push(track);
              this.lastStartedAt[track.id] = ts.getTime();
              // negative indexes mark date / time pools and must not be changed
              if (trackIdxInc > 0) trackIdx = (trackIdx + trackIdxInc) % rule.tracks!.length;
              scheduledElement.tracks = selTracks;
              if (track.type == SONG) {
                scheduledElement.preBlockArtist = 'artistNormalized' in track
                  ? track.artistNormalized!
                  : trackPool.normalizeArtist(track.artist);
              }
            }

            customScheduledElementCreate(rule, trackIdx, scheduledElement);
            this.scheduledTracks.push(scheduledElement);
          }
        }
      }
      if (boundToNews) {
        for (var i = 0; i < this.scheduledTracks.length; i++) {
          if (this.scheduledTracks[i].type != NEWS) continue;
          var tsNews = new Date(this.scheduledTracks[i].minTime);
          // news starting shortly before the full hour belong to the next hour (and possibly the next day)
          if (tsNews.getMinutes() >= 57) tsNews.setTime(tsNews.getTime() + MIN * 3);
          if (!acceptsDay(tsNews.getDay())) continue;
          var hour = tsNews.getHours();

          var track: Track | null;
          if (useLateSelection) {
            track = {} as Track;
            if (!('lateSelections' in this.scheduledTracks[i])) {
              this.scheduledTracks[i].lateSelections = [];
            }
            this.scheduledTracks[i].lateSelections!.push({ placeholder: track, candidates: rule.tracks!.slice() });
          } else {
            track = pickTrack(hour);
            if (track == null || track == undefined) continue;
            // the next news block gets the next track ('random' and 'rotate' only)
            if (trackIdxInc > 0) trackIdx = (trackIdx + trackIdxInc) % rule.tracks!.length;
          }
          // copy - all news blocks initially share the same array
          this.scheduledTracks[i].tracks = [...this.scheduledTracks[i].tracks!];
          if (rule.hour == -3) {
            this.scheduledTracks[i].tracks!.unshift(...introTracks, track);
          }
          else {
            this.scheduledTracks[i].tracks!.push(...introTracks, track);
          }
        }
      }
    }

    scheduleByRules(): void {
      var scheduled = this.trackRuleEngine.scheduled;
      for (var i = 0; i < scheduled!.length; i++) {
        if ('tracks' in scheduled![i]) {
          this.scheduleByRule(scheduled![i]);
        }
      }
    }

    processScheduledElement(scheduledElement: ScheduledElement): void {
      if ('trackCandidates' in scheduledElement && (!('tracks' in scheduledElement) || scheduledElement.tracks!.length == 0)) {
        var selectedTrack = selectFromScheduledCandidates(scheduledElement.trackCandidates!);
        scheduledElement.tracks = [];
        if ('introTracks' in scheduledElement) {
          scheduledElement.tracks.push.apply(scheduledElement.tracks, scheduledElement.introTracks!);
        }
        scheduledElement.tracks.push(selectedTrack);
        log("Late selection: " + selectedTrack.title);
      }
      if ('lateSelections' in scheduledElement) {
        for (var i = 0; i < scheduledElement.lateSelections!.length; i++) {
          var selection = scheduledElement.lateSelections![i];
          var selected = selectFromScheduledCandidates(selection.candidates);
          scheduledElement.tracks![scheduledElement.tracks!.indexOf(selection.placeholder)] = selected;
          log("Late selection: " + selected.title);
        }
      }
    }
  }

  class TrackPool {
    recentArtists: { [name: string]: boolean } = {};
    lastPlays: { [id: number]: number } = {};
    trackListOffset: number = 0;
    dateTagCache: { [tag: string]: number } = {};
    holidayCache: { [year: number]: { [name: string]: Date } } = {};
    preservedTracks: Track[] = [];
    hasPreservedTracks: boolean = false;
    hasLinkedTracks: boolean = false;
    tracksAfter: { [id: number]: Track } = {};
    tracksBefore: { [id: number]: Track } = {};
    private trackRuleEngine: TrackRuleEngine;
    private scheduler: Scheduler;
    artistAliases: { [key: string]: string } | null;
    artistSeparators: string[];
    tagWeights: TagWeight | null = opts.tagWeights ?? null;
    excludePreviousTracks: number = opts.excludePreviousTracks ?? 0;
    preserveAllJingles: number = opts.preserveAllJingles ?? 0;
    wordDistribution: string = opts.wordDistribution ?? 'random';
    maxTracksPerArtist: number = opts.maxTracksPerArtist != null && opts.maxTracksPerArtist < Math.floor(opts.duration / (60 * 60)) ? opts.maxTracksPerArtist : Math.floor(opts.duration / (60 * 60));
    blockLength: number = opts.blockLength ?? (opts.duration / 3600) + 1;
    avoidRepeat: number = opts.avoidRepeat ?? 2;

    constructor(trackRuleEngine: TrackRuleEngine, scheduler: Scheduler) {
      this.trackRuleEngine = trackRuleEngine;
      this.scheduler = scheduler;
      // Artist aliases - lowercase keys and values
      if ('artistAliases' in opts) {
        this.artistAliases = {};
        var self = this;
        Object.keys(opts.artistAliases!).forEach(function (property: string) {
          self.artistAliases![property.toLowerCase()] = opts.artistAliases![property].toLowerCase();
        });
      }
      else {
        this.artistAliases = null;
      }
      // Artist separators - lowercase
      this.artistSeparators = (opts.artistSeparators ?? [' feat']).map(s => s.toLowerCase());
    }

    normalizeArtist(artistName: string | null): string {
      if (artistName == null) {
        return "<no artist>";
      }
      artistName = artistName.toLowerCase();
      if (this.artistAliases != null && artistName in this.artistAliases) {
        artistName = this.artistAliases[artistName];
      }
      for (var i = 0; i < this.artistSeparators.length; i++) {
        var pos = artistName.indexOf(this.artistSeparators[i]);
        if (pos > 1) {
          artistName = artistName.substring(0, pos).trim();
        }
      }
      if (this.artistAliases != null && artistName in this.artistAliases) {
        artistName = this.artistAliases[artistName];
      }
      return artistName;
    }

    normalizeTitle(name: string | null): string {
      if (name == null) {
        return "<no title>";
      }
      name = name.toLowerCase();
      var stripped = name.replace(/\W/g, "");
      return stripped.length > 3 ? stripped : name;
    }

    // Builds (and caches) the map of holidays for a year, keyed by lowercase name
    getHolidays(year: number): { [name: string]: Date } {
      if (this.holidayCache[year] !== undefined) {
        return this.holidayCache[year];
      }
      // Easter Sunday (anonymous Gregorian algorithm)
      const a = year % 19;
      const b = Math.floor(year / 100);
      const c = year % 100;
      const d = Math.floor(b / 4);
      const e = b % 4;
      const f = Math.floor((b + 8) / 25);
      const g = Math.floor((b - f + 1) / 3);
      const h = (19 * a + b - d - g + 15) % 30;
      const i = Math.floor(c / 4);
      const k = c % 4;
      const l = (32 + 2 * e + 2 * i - h - k) % 7;
      const m = Math.floor((a + 11 * h + 22 * l) / 451);
      const month = Math.floor((h + l - 7 * m + 114) / 31);
      const day = ((h + l - 7 * m + 114) % 31) + 1;
      const easter = (offset: number) => new Date(year, month - 1, day + offset);
      // Mother's day: second Sunday in May
      const may1Weekday = new Date(year, 4, 1).getDay();
      const motherDay = 1 + ((7 - may1Weekday) % 7) + 7;

      const holidays: { [name: string]: Date } = {
        "ostern": easter(0),
        "rosenmontag": easter(-48),
        "christi himmelfahrt": easter(39),
        "pfingsten": easter(49),
        "fronleichnam": easter(60),
        "muttertag": new Date(year, 4, motherDay),
        "halloween": new Date(year, 9, 31),
        "allerheiligen": new Date(year, 10, 1),
        "nikolaus": new Date(year, 11, 6),
        "weihnachten": new Date(year, 11, 25),
        "silvester": new Date(year, 11, 31)
      };
      this.holidayCache[year] = holidays;
      return holidays;
    }

    checkDateTag(tag: string, previousState: number): number {
      if (previousState == 1 || !tag.startsWith("@")) return previousState;

      if (this.dateTagCache[tag] !== undefined) {
        return this.dateTagCache[tag];
      }

      let parts: RegExpExecArray | null = /^@(\d{1,2})\.(\d{1,2})\.\s*-\s*(\d{1,2})\.(\d{1,2})\./.exec(tag);
      if (!parts) parts = /^@(\d{1,2})\.(\d{1,2})\./.exec(tag);
      if (!parts) {
        // Check for weekday tags in German (case-insensitive with word boundary)
        const weekdayMatch = /^@(montag|dienstag|mittwoch|donnerstag|freitag|samstag|sonntag)\b/i.exec(tag);
        if (weekdayMatch) {
          const weekdayNames: { [key: string]: number } = {
            sonntag: 0, montag: 1, dienstag: 2, mittwoch: 3,
            donnerstag: 4, freitag: 5, samstag: 6
          };
          const matchedDay = weekdayMatch[1].toLowerCase();
          const currentDay = new Date(startTime).getDay();
          const result = (currentDay === weekdayNames[matchedDay]) ? 1 : -1;
          this.dateTagCache[tag] = result;
          return result;
        }
        // Check for holiday tags with optional day offsets, e.g. "@Ostern -10 + 5"
        const holidayMatch = /^@(christi\s+himmelfahrt|ostern|pfingsten|weihnachten|nikolaus|fronleichnam|rosenmontag|silvester|allerheiligen|halloween|muttertag)\b((?:\s*[-+]\s*\d+)*)/i.exec(tag);
        if (holidayMatch) {
          const holidayName = holidayMatch[1].toLowerCase().replace(/\s+/g, " ");
          let daysBefore = 0, daysAfter = 0;
          const offsetRegex = /([-+])\s*(\d+)/g;
          let offset: RegExpExecArray | null;
          while ((offset = offsetRegex.exec(holidayMatch[2])) !== null) {
            if (offset[1] == "-") daysBefore = +offset[2];
            else daysAfter = +offset[2];
          }
          const nowTs = startTime;
          const baseYear = new Date(startTime).getFullYear();
          let inHolidayRange = false;
          // check neighbouring years as well, so ranges crossing New Year are handled
          for (let y = baseYear - 1; y <= baseYear + 1 && !inHolidayRange; y++) {
            const day = this.getHolidays(y)[holidayName];
            const rangeStart = new Date(day.getFullYear(), day.getMonth(), day.getDate() - daysBefore, 0, 0, 0, 0).getTime();
            const rangeEnd = new Date(day.getFullYear(), day.getMonth(), day.getDate() + daysAfter, 23, 59, 59, 999).getTime();
            inHolidayRange = nowTs >= rangeStart && nowTs <= rangeEnd;
          }
          const holidayResult = inHolidayRange ? 1 : -1;
          this.dateTagCache[tag] = holidayResult;
          return holidayResult;
        }
        this.dateTagCache[tag] = 0;
        return previousState;
      }

      const fromDay = +parts[1], fromMonth = +parts[2];
      const toDay = parts[3] ? +parts[3] : fromDay;
      const toMonth = parts[4] ? +parts[4] : fromMonth;

      const now = new Date(startTime);
      const year = now.getFullYear();

      let fromDate = new Date(year, fromMonth - 1, fromDay, 0, 0, 0, 0);
      let toDate = new Date(year, toMonth - 1, toDay, 23, 59, 59, 999);
      // handle wrap into next year
      if (toDate < fromDate) {
        if (now < fromDate) {
          fromDate.setFullYear(year - 1);
        }
        else {
          toDate.setFullYear(year + 1);
        }
      }

      const inRange = now >= fromDate && now <= toDate;
      const result = inRange ? 1 : -1;
      this.dateTagCache[tag] = result;

      // console.log("result: " + tag + " " + result);

      return result;
    }

    isExcludedByDateTag(track: Track): boolean {
      var dateTagState = 0;
      if (track.tags.length > 0) {
        for (var i = 0; i < track.tags.length; i++) {
          dateTagState = this.checkDateTag(track.tags[i], dateTagState);
        }
      }
      return dateTagState == -1;
    }

    // The track a moderation is linked to: its neighbour, ignoring date-excluded moderations in between
    findLinkTarget(idx: number, step: number): Track | null {
      var i = idx + step;
      while (i >= 0 && i < tracks.length && tracks[i].type == MODERATION && this.isExcludedByDateTag(tracks[i])) {
        i += step;
      }
      return i >= 0 && i < tracks.length ? tracks[i] : null;
    }

    /**
     * Registers a track with any matching scheduling-rule selector tags.
     * Returns true if the track should be skipped (excluded by a rule).
     */
    checkRuleTrack(track: Track, trackIdx: number): boolean {
      if (!schedulingRulesEnabled) return false;
      var skip = false;
      for (var t = 0; t < track.tags.length; t++) {
        if (track.tags[t] in this.scheduler.selectorTags) {
          for (var r = 0; r < this.scheduler.selectorTags[track.tags[t]].length; r++) {
            var rule = this.scheduler.selectorTags[track.tags[t]][r];
            if ((rule.version ?? 0) >= 2 && 'trackType' in rule && track.type !== rule.trackType) {
              // Type mismatch on a version-2+ rule - treat as if the tag were not present
              continue;
            }
            if (!('tracks' in rule)) {
              rule.tracks = [];
              rule.trackIdxs = [];
            }
            if ('exclude' in rule) skip = true;
            if (!this.isExcludedByDateTag(track)) {
              if (track.type === SONG) {
                track.artistNormalized = this.normalizeArtist(track.artist);
              }
              rule.tracks!.push(track);
              rule.trackIdxs!.push(trackIdx);
            }
          }
        }
      }
      return skip;
    }

    assignTrackScore(track: Track): void {
      // assign random score
      track.score = 100 + Math.floor((random() * 500));
      var dateTagState = 0;
      if (this.tagWeights != null && track.tags.length > 0) {
        // increase / decrease score based on tag weights
        var minWeight = 0;
        var maxWeight = 0;
        for (var i = 0; i < track.tags.length; i++) {
          dateTagState = this.checkDateTag(track.tags[i], dateTagState);
          if (track.tags[i] in this.tagWeights) {
            var w = this.tagWeights[track.tags[i]];
            if (w > 0 && w > maxWeight) {
              maxWeight = w;
            }
            else if (w < 0 && w < minWeight) {
              minWeight = w;
            }
          }
        }
        if (minWeight < -3 || dateTagState == -1) {
          // not at all
          track.score = 999999;
          return;
        }
        var weight = maxWeight + minWeight;
        if (weight > 0) {
          // reduce score - prefer track
          var p = (4 - weight) / 4;
          track.score = track.score * p;
        }
        else if (weight < 0) {
          // increase score
          weight = Math.abs(weight);
          var p = 1 + (weight / 4);
          track.score = track.score * p;
        }
      }
      else {
        for (var i = 0; i < track.tags.length; i++) {
          dateTagState = this.checkDateTag(track.tags[i], dateTagState);
        }
        if (dateTagState == -1) {
          // not at all
          track.score = 999999;
          return;
        }
      }

      if(track.type == MODERATION) {
        track.score = track.score * 0.75;
      }

      if (track.id in this.lastPlays && this.lastPlays[track.id] < 60 * this.avoidRepeat) {
        // only songs are excluded completely, other tracks are just penalized
        if (this.excludePreviousTracks && track.type == SONG) {
          track.score = 999999;
        }
        else {
          var penalty = 500 - 250 * this.lastPlays[track.id] / (60 * this.avoidRepeat);
          track.score += penalty;
          track.penalty = Math.floor(penalty / 50);
        }
      }
      else {
        track.penalty = 0;
      }
    }

    initTracksAndArtists(remainingDuration: number, iteration: number): Artist[] {
      var artists: Artist[] = [];
      var artistMap: { [name: string]: Artist } = {};
      var tracksDuration = 0;

      // On the first iteration, scan the news/jingle header at the start of the tracks array,
      // register those tracks with the scheduler, and remember where the regular pool begins.
      // On subsequent iterations reuse trackListOffset — the header tracks must not be pushed
      // into scheduler.newsTracks again (that would cause duplicate news in the output).
      if (iteration == 0) {
        var protectFirstJingle = 'protectFirstJingle' in opts && opts.protectFirstJingle;

        // Check for a news/jingle pattern at the beginning (up to 2 news tracks,
        // 1 eligible jingle between them). Date-excluded jingles are transparent:
        // they neither participate in the pattern nor prevent a later eligible
        // jingle from becoming the opener after the news.
        var firstHeaderIdx = 0;
        while (firstHeaderIdx < tracks.length && tracks[firstHeaderIdx].type == JINGLE && this.isExcludedByDateTag(tracks[firstHeaderIdx])) {
          firstHeaderIdx++;
        }
        var afterLeadingJingleIdx = firstHeaderIdx + 1;
        while (afterLeadingJingleIdx < tracks.length && tracks[afterLeadingJingleIdx].type == JINGLE && this.isExcludedByDateTag(tracks[afterLeadingJingleIdx])) {
          afterLeadingJingleIdx++;
        }
        var startsWithNewsHeader = firstHeaderIdx < tracks.length && tracks[firstHeaderIdx].type == NEWS;
        var startsWithLeadingJingle = firstHeaderIdx < tracks.length && tracks[firstHeaderIdx].type == JINGLE
          && afterLeadingJingleIdx < tracks.length && tracks[afterLeadingJingleIdx].type == NEWS;
        if (startsWithNewsHeader || startsWithLeadingJingle) {
          var newsCount = 0;
          var scanIdx = 0;

          while (scanIdx < tracks.length && newsCount < 2) {
            while (scanIdx < tracks.length && tracks[scanIdx].type == JINGLE && this.isExcludedByDateTag(tracks[scanIdx])) {
              scanIdx++;
            }
            if (scanIdx >= tracks.length) break;
            var scanTrack = tracks[scanIdx];
            if (scanTrack.type == NEWS) {
              this.checkRuleTrack(scanTrack, scanIdx);
              this.scheduler.newsTracks.push(scanTrack);
              newsCount++;
              scanIdx++;
              // Allow at most one jingle between two news tracks (only if another news track follows)
              while (scanIdx < tracks.length && tracks[scanIdx].type == JINGLE && this.isExcludedByDateTag(tracks[scanIdx])) {
                scanIdx++;
              }
              if (newsCount < 2 && scanIdx < tracks.length && tracks[scanIdx].type == JINGLE) {
                var nextNewsIdx = scanIdx + 1;
                while (nextNewsIdx < tracks.length && tracks[nextNewsIdx].type == JINGLE && this.isExcludedByDateTag(tracks[nextNewsIdx])) {
                  nextNewsIdx++;
                }
                if (nextNewsIdx < tracks.length && tracks[nextNewsIdx].type == NEWS) {
                  this.scheduler.newsTracks.push(tracks[scanIdx]);
                  scanIdx = nextNewsIdx;
                } else {
                  // Jingle is not between two news tracks — stop scanning
                  break;
                }
              }
            } else if (scanTrack.type == JINGLE && newsCount == 0) {
              // Leading jingle before first news
              this.scheduler.newsTracks.push(scanTrack);
              scanIdx++;
            } else {
              break;
            }
          }

          // After the last news track, capture a trailing jingle as firstJingle if applicable
          while (scanIdx < tracks.length && tracks[scanIdx].type == JINGLE && this.isExcludedByDateTag(tracks[scanIdx])) {
            scanIdx++;
          }
          if (scanIdx < tracks.length && tracks[scanIdx].type == JINGLE) {
            if(firstJingleAfterNews) {
              this.scheduler.newsTracks.push(tracks[scanIdx]);
            }
            if(protectFirstJingle) {
              this.scheduler.firstJingle = tracks[scanIdx];
            }
            scanIdx++;
          }

          this.trackListOffset = scanIdx;
        }
      }

      var start = this.trackListOffset;

      var excludeFollowing = false;

      var songCnt = 0;

      for (var i = start; i < tracks.length; i++) {
        if(tracks[i].type === NEWS) {
          if(this.scheduler.newsTracks.length == 0) {
            this.scheduler.newsTracks.push(tracks[i]);
          }
          this.checkRuleTrack(tracks[i], i);
          continue;
        }
        if ((tracks[i].title != null && tracks[i].title!.indexOf('START_AD_BREAK') > -1) ||
          (tracks[i].artist != null && tracks[i].artist!.indexOf('START_AD_BREAK') > -1)) {
          this.scheduler.adTrigger = tracks[i];
          continue;
        }
        if ((trackRulesEnabled || schedulingRulesEnabled) && tracks[i].id in this.trackRuleEngine.boundTracks) {
          // only inserted by track rule
          if (!this.isExcludedByDateTag(tracks[i])) {
            this.trackRuleEngine.boundTracks[tracks[i].id] = tracks[i];
          }
          continue;
        }

        if(tracks[i].type == SONG) {
          songCnt++;
        }

        // (re)set plays
        tracks[i].plays = 0;

        // initialize
        tracks[i].use = false;
        tracks[i].groupTags = [];

        if (this.checkRuleTrack(tracks[i], i)) continue;
        
        if (tracks[i].type == JINGLE) {
          if (tracks[i].id == 8664493) {
            excludeFollowing = true;
            continue;
          }
          if (iteration == 0 && !this.isExcludedByDateTag(tracks[i])) {
            if (tracks[i].id == 0 || tracks[i].id == opts.adTrigger) {
              this.scheduler.adTrigger = tracks[i];
            }
            else if (tracks[i].id == opts.adSeparator) {
              this.scheduler.adSeparator = tracks[i];
            }
            else if (this.preserveAllJingles) {
              tracks[i].position = songCnt;
              this.preservedTracks.push(tracks[i]);
              this.hasPreservedTracks = true;
            }
            else if (i == 0 && protectFirstJingle) {
              this.scheduler.firstJingle = tracks[i];
            }
            else {
              this.scheduler.jingles.push(tracks[i]);
            }
          }
          continue;
        }
        else if (tracks[i].type == MODERATION) {
          // preserved and linked moderations are not scored, so date tags must be checked here
          if (this.wordDistribution != 'random' && this.isExcludedByDateTag(tracks[i])) {
            continue;
          }
          // bound to a position or song: registered once and never part of the random pool
          if (this.wordDistribution == 'preserve') {
            if (iteration == 0) {
              tracks[i].position = songCnt;
              this.preservedTracks.push(tracks[i]);
              this.hasPreservedTracks = true;
            }
            continue;
          }
          else if (this.wordDistribution == 'link_next' && this.findLinkTarget(i, 1) != null) {
            if (iteration == 0) {
              this.hasLinkedTracks = true;
              this.tracksBefore[this.findLinkTarget(i, 1)!.id] = tracks[i];
            }
            continue;
          }
          else if (this.wordDistribution == 'link_previous' && this.findLinkTarget(i, -1) != null) {
            if (iteration == 0) {
              this.hasLinkedTracks = true;
              this.tracksAfter[this.findLinkTarget(i, -1)!.id] = tracks[i];
            }
            continue;
          }
        }

        if (excludeFollowing) continue;

        tracksDuration += tracks[i].duration;

        if (trackNameLimit > 0) {
          tracks[i].normTitle = this.normalizeTitle(tracks[i].title);
          tracks[i].groupTags = tracks[i].tags.filter((tag: string) => tag.startsWith("="));
          // only songs are compared by title - other tracks often share a generic one
          if (tracks[i].type == SONG) {
            (tracks[i].groupTags as string[]).push(tracks[i].normTitle as string);
          }
        }

        this.assignTrackScore(tracks[i]);
        if (tracks[i].score! > 10000) {
          // excluded
          continue;
        }

        var artistName = this.normalizeArtist(tracks[i].artist);
        tracks[i].artistNormalized = artistName;
        var artist: Artist;
        if (artistName in artistMap) {
          artist = artistMap[artistName];
          if (tracks[i].score! < artist.score) {
            artist.score = tracks[i].score!;
          }
        }
        else {
          artist = {} as Artist;
          artist.name = artistName;
          artist.tracks = [];
          artist.score = tracks[i].score!;
          artistMap[artistName] = artist;
          artists.push(artist);
        }
        artist.tracks.push(tracks[i]);
      }

      for (var i = 0; i < artists.length; i++) {
        artists[i].tracks.sort(function (a, b) { return a.score! - b.score!; });
      }
      artists.sort(function (a, b) { return a.score - b.score; });

      if (remainingDuration / (60 * 60) < this.maxTracksPerArtist) {
        this.maxTracksPerArtist = Math.max(1, Math.floor(remainingDuration / (60 * 60)));
      }

      var tracksDurationHours = Math.floor(tracksDuration / (60 * 60));
      if (tracksDurationHours < this.maxTracksPerArtist && tracksDurationHours > 0) {
        // iteration will produce shorter list that required - need to set a stricter limit
        this.maxTracksPerArtist = tracksDurationHours < 3 ? tracksDurationHours : tracksDurationHours - 1;
      }

      var candidates: Track[] = [];
      for (var i = 0; i < artists.length; i++) {
        for (var j = 0;
          j < artists[i].tracks.length
          && (j < this.maxTracksPerArtist || (tagPattern.length > 0 && artists[i].tracks[j].type == MODERATION));
          j++) {
          candidates.push(artists[i].tracks[j]);
        }
      }
      candidates.sort(function (a, b) { return a.score! - b.score!; });
      var cDuration = 0;
      var cIdx = 0;
      var usedTrackNames: Set<string> = new Set<string>();
      while ((tagPattern.length > 0 || cDuration < remainingDuration) && cIdx < candidates.length) {
        if (trackNameLimit === 9999 && candidates[cIdx].groupTags &&
            candidates[cIdx].groupTags!.some(function(tg: string) { return usedTrackNames.has(tg); })) {
          cIdx++;
          continue;
        }
        cDuration += candidates[cIdx].duration;
        candidates[cIdx].use = true;
        candidates[cIdx].plays = 0;
        if (trackNameLimit === 9999 && candidates[cIdx].groupTags) {
          candidates[cIdx].groupTags!.forEach(function(tg: string) { usedTrackNames.add(tg); });
        }
        cIdx++;
      }

      return artists;
    }

    prepareSongPool(artists: Artist[], dur: number): Track[] {
      var numSegments = this.maxTracksPerArtist * 2;

      var segments: Array<{ tracks: Track[]; duration: number }> = [];
      for (var i = 0; i < numSegments; i++) {
        segments.push({ tracks: [], duration: 0 });
      }

      for (var i = 0; i < artists.length; i++) {
        var artist = artists[i];
        var artistTracks: Track[] = [];
        for (var j = 0; j < artist.tracks.length; j++) {
          if (artist.tracks[j].use) {
            artistTracks.push(artist.tracks[j]);
          }
        }

        if (artistTracks.length == 0) {
          continue;
        }

        var artistSegments = Math.max(1, Math.floor(numSegments / artistTracks.length));

        var isModeration = artist.tracks[0].type == MODERATION;

        // find least filled segment that can act as first segment for this artist
        var minSegment = !isModeration && artist.name in this.recentArtists ? 1 : 0;
        var currentSegment = minSegment;
        if(!isModeration) {
          var minDuration = segments[0].duration;
          for (var s = minSegment + 1; s < artistSegments; s++) {
            if (segments[s].duration < minDuration) {
              currentSegment = s;
              minDuration = segments[s].duration;
            }
          }
        }

        // assign tracks of artist to segments
        for (var t = 0; t < artistTracks.length; t++) {
          segments[currentSegment].tracks.push(artistTracks[t]);
          segments[currentSegment].duration += artistTracks[t].duration;
          currentSegment = (currentSegment + artistSegments) % segments.length;
        }
      }

      var playlistTracks: Track[] = [];
      var segmentTargetDuration = Math.floor(dur / segments.length);
      for (var s = 0; s < segments.length; s++) {
        var segmentTracks = segments[s].tracks;
        if (tagPattern.length == 0) {
          shuffle(segmentTracks);
        }
        else {
          var avgTrackLenth = Math.floor(segments[s].duration / segmentTracks.length);
          var numTracks = Math.floor(segmentTargetDuration / avgTrackLenth);
          partialShuffle(segmentTracks, Math.min(segmentTracks.length, numTracks));
        }
        segmentTracks.sort(function (a, b) { return (a.penalty || 0) - (b.penalty || 0); });

        playlistTracks.push.apply(playlistTracks, segmentTracks);
      }

      return playlistTracks;
    }

    hasEnoughTaggedTracks(trackList: Track[], tags: string[], n: number): boolean {
      const tagSet = new Set(tags);
      let dur = 0;

      for (const track of trackList) {
        if (track.tags.some((tag: string) => tagSet.has(tag)) || tagSet.has(track.type)) {
          dur += track.duration;
          if (dur >= n) return true; // early exit
        }
      }

      return false;
    }

    build(): (Track | null)[] {
      log("Execution time: " + new Date(executionTime) + ", start time: " + new Date(startTime));
      var sumTrackDuration = 0;
      var songPool: (Track | null)[] = [];
      var remainingDuration = duration;

      var iteration = 0;
      while (remainingDuration > 0 && iteration < 20) {
        let artists = this.initTracksAndArtists(Math.min(this.blockLength * 60 * 60, remainingDuration), iteration);
        var selectedTracks = this.prepareSongPool(artists, Math.min(this.blockLength * 60 * 60, remainingDuration));
        selectedTracks.forEach(function (t) { sumTrackDuration += t.duration; });
        songPool = songPool.concat(selectedTracks);
        remainingDuration = duration - sumTrackDuration;
        iteration++;
        if (remainingDuration > 0) {
          var addedMinutes = (Math.floor(sumTrackDuration / 60));
          this.recentArtists = {};
          for (var id in this.lastPlays) {
            this.lastPlays[id] += addedMinutes;
          }
          var tmpDuration = 0;
          for (var i = 0; i < selectedTracks.length; i++) {
            tmpDuration += selectedTracks[i].duration;
            this.lastPlays[selectedTracks[i].id] = Math.floor((sumTrackDuration - tmpDuration) / 60);
            if (i >= selectedTracks.length - 12) {
              this.recentArtists[this.normalizeArtist(selectedTracks[i].artist)] = true;
            }
          }
        }
      }

      return songPool;
    }
  }

  class TrackSelectorBase {
    artistBlocked: { [name: string]: number } = {};
    artistScheduled: { [name: string]: number[] } = {};
    recentTrackNames: string[][] = [];
    matchingRules: TagSequenceRule[] = [];
    artistBlockDuration: number = tagPattern.length > 0 ? HOUR : MIN * 30;
    tagSequenceRules: TagSequenceRule[] = opts.tagSequences ?? [];

    isScheduledPreBlocked(artistNormalized: string, currentTime: number): boolean {
      var times = this.artistScheduled[artistNormalized];
      if (!times) return false;
      while (times.length > 0 && currentTime >= times[0]) {
        times.shift();
      }
      return times.length > 0 && currentTime >= times[0] - this.artistBlockDuration;
    }

    isArtistPreBlocked(artistNormalized: string, currentTime: number): boolean {
      if (artistNormalized in this.artistBlocked && currentTime < this.artistBlocked[artistNormalized]) {
        return true;
      }
      return this.isScheduledPreBlocked(artistNormalized, currentTime);
    }

    checkTagSequenceRules(track: Track): TagSequenceRule[] {
      var matchingRules: TagSequenceRule[] = [];
      for (var r = 0; r < this.tagSequenceRules.length; r++) {
        var rule = this.tagSequenceRules[r];
        if (rule.pattern != null && track.tags.includes(rule.pattern[rule.index])) {
          rule.index++;
          if (rule.index == rule.pattern.length) {
            rule.index = 0;
            matchingRules.push(rule);
          }
        }
        else {
          rule.index = 0;
        }
      }
      return matchingRules;
    }

    updateSelectionState(song: Track, currentTime: number): void {
      if (song.type == SONG) {
        if ('plays' in song) {
          song.plays!++;
        }
        if (!('artistNormalized' in song)) {
          song.artistNormalized = trackPool.normalizeArtist(song.artist);
        }
        this.artistBlocked[song.artistNormalized!] = currentTime + this.artistBlockDuration;
        this.matchingRules = this.checkTagSequenceRules(song);
        if (trackNameLimit > 0) {
          this.recentTrackNames.push(song.groupTags!);
          if (this.recentTrackNames.length > trackNameLimit) {
            this.recentTrackNames.shift();
          }
        }
      }
    }

    selectFromScheduledCandidates(candidates: Track[], currentTime: number): Track {
      var bestIdx = 0;
      var bestPenalty = 9999;

      for (var cIdx = 0; cIdx < candidates.length; cIdx++) {
        var track = candidates[cIdx];
        if (track == null) continue;

        var penalty = 0;

        // Rule 1: Artist blocking
        if (track.type == SONG && 'artistNormalized' in track && this.isArtistPreBlocked(track.artistNormalized!, currentTime)) {
          penalty += 3;
        }

        // Rule 2: Track name deduplication (exclude tag sequence rules as per requirements)
        var recentNames = this.recentTrackNames;
        if (trackNameLimit > 0 && track.groupTags && track.groupTags.some(function (tg: string) { return recentNames.some(function (rn: string[]) { return rn.includes(tg); }); })) {
          penalty += 3;
        }

        // Rule 3: Track already used
        if(track.plays > 0) {
          penalty += track.plays * 5;
        }

        if (penalty < bestPenalty) {
          bestPenalty = penalty;
          bestIdx = cIdx;
        }
        if (penalty == 0) break; // perfect match
      }

      return candidates[bestIdx];
    }
  }

  class SimpleTrackSelector extends TrackSelectorBase {
    songPoolIdx: number = 0;
    private lastSelectedIdx: number = -1;
    private exhausted: boolean = false;

    selectFromSongPool(songPool: (Track | null)[], currentTime: number): number {
      var bestIdx = -1;
      var bestPenalty = 9999;
      var checkedMatches = 0;

      for (var cIdx = this.songPoolIdx; cIdx < songPool.length && checkedMatches < 6; cIdx++) {
        var track = songPool[cIdx];
        if (track == null) continue;

        if(track.type != SONG) {
          // jingle or moderation - no further check required
          return cIdx;
        }

        var penalty = 0;
        checkedMatches++;

        // Rule 1: Artist blocking
        if ('artistNormalized' in track && this.isArtistPreBlocked(track.artistNormalized!, currentTime)) {
          penalty += 3;
        }

        // Rule 2: Tag sequence rules
        for (var rr = 0; rr < this.matchingRules.length; rr++) {
          var result = track.tags.includes(this.matchingRules[rr].next!);
          if ((this.matchingRules[rr].not && result) || (!this.matchingRules[rr].not && !result)) {
            penalty++;
          }
        }

        // Rule 3: Track name deduplication
        var recentNames = this.recentTrackNames;
        if (trackNameLimit > 0 && track.groupTags && track.groupTags.some(function (tg: string) { return recentNames.some(function (rn: string[]) { return rn.includes(tg); }); })) {
          penalty += 3;
        }

        if (penalty < bestPenalty) {
          bestPenalty = penalty;
          bestIdx = cIdx;
        }
        if (penalty == 0) break; // perfect match
      }

      return bestIdx;
    }

    hasMore(songPool: (Track | null)[]): boolean {
      if (this.exhausted) return false;
      // Advance past consumed (null) entries
      while (this.songPoolIdx < songPool.length && songPool[this.songPoolIdx] == null) this.songPoolIdx++;
      return this.songPoolIdx < songPool.length;
    }

    selectNext(songPool: (Track | null)[], currentTime: number): Track | null {
      var selectedIdx = this.selectFromSongPool(songPool, currentTime);
      if (selectedIdx == -1) { this.exhausted = true; return null; }
      this.lastSelectedIdx = selectedIdx;
      return songPool[selectedIdx]!;
    }

    reselect(songPool: (Track | null)[], currentTime: number): Track | null {
      return this.selectNext(songPool, currentTime);
    }

    consumeTrack(songPool: (Track | null)[]): void {
      songPool[this.lastSelectedIdx] = null;
    }
  }

  class TagPatternTrackSelector extends TrackSelectorBase {
    patternIndex: { [key: string]: number[] } | null = null;
    patternIndexPtr: number = 0;
    patternFailed: number = 0;

    indexTracks(pool: (Track | null)[], start: number): number {
      var i: number;
      for (i = start; i < pool.length; i++) {
        var track = pool[i];
        if (track == null) continue;
        for (var t = 0; t < track.tags.length; t++) {
          if (track.tags[t] in patternTags) {
            this.patternIndex![track.tags[t]].push(i);
          }
        }
        this.patternIndex![track.type].push(i);
      }
      return i;
    }

    selectFromPatternIndex(songPool: (Track | null)[], currentTime: number): { candidates: number[], index: number } {
      var candidates = this.patternIndex![tagPattern[tagPatternPtr]];
      if (candidates.length == 0 && this.patternIndexPtr < songPool.length) {
        this.patternIndexPtr = this.indexTracks(songPool, this.patternIndexPtr);
        candidates = this.patternIndex![tagPattern[tagPatternPtr]];
      }

      var bestIdx = -1;
      var bestPenalty = 9999;
      var checkedMatches = 0;

      for (var cIdx = 0; cIdx < candidates.length; cIdx++) {
        var track = songPool[candidates[cIdx]];
        if (track != null) {
        // Artist blocking check (skip entirely if blocked, don't count as checked)
        var artistAccepted = !(track.type == SONG && 'artistNormalized' in track && this.isArtistPreBlocked(track.artistNormalized!, currentTime));
          if (artistAccepted) {
            var penalty = 0;
            checkedMatches++;
            if (track.type == SONG) {
              for (var rr = 0; rr < this.matchingRules.length; rr++) {
                var result = track.tags.includes(this.matchingRules[rr].next!);
                if ((this.matchingRules[rr].not && result) || (!this.matchingRules[rr].not && !result)) {
                  penalty++;
                }
              }
              var recentNames = this.recentTrackNames;
              if (track.groupTags && track.groupTags.some(function (tg: string) { return recentNames.some(function (rn: string[]) { return rn.includes(tg); }); })) {
                penalty += 3;
              }
            }
            if (penalty < bestPenalty) {
              bestPenalty = penalty;
              bestIdx = cIdx;
            }
            if (penalty == 0 || checkedMatches == 5) {
              break;
            }
          }
        }
        if (cIdx == candidates.length - 1 && this.patternIndexPtr < songPool.length) {
          this.patternIndexPtr = this.indexTracks(songPool, this.patternIndexPtr);
        }
      }

      return { candidates: candidates, index: bestIdx };
    }

    initializePatternIndex(songPool: (Track | null)[]): void {
      this.patternIndex = {};
      this.patternIndex[SONG] = [];
      this.patternIndex[JINGLE] = [];
      this.patternIndex[MODERATION] = [];
      this.patternIndex["news"] = [];
      for (var i = 0; i < tagPattern.length; i++) {
        if (!(tagPattern[i] in this.patternIndex)) {
          this.patternIndex[tagPattern[i]] = [];
        }
      }
      this.patternIndexPtr = this.indexTracks(songPool, 0);
    }

    private lastSelection: { candidates: number[], index: number } = { candidates: [], index: -1 };

    hasMore(_songPool: (Track | null)[]): boolean {
      return this.patternFailed < tagPattern.length;
    }

    selectNext(songPool: (Track | null)[], currentTime: number): Track | null {
      this.patternFailed++;
      var selection = this.selectFromPatternIndex(songPool, currentTime);
      this.lastSelection = selection;
      if (selection.index > -1) {
        return songPool[selection.candidates[selection.index]]!;
      }
      tagPatternPtr = (tagPatternPtr + 1) % tagPattern.length;
      return null;
    }

    reselect(songPool: (Track | null)[], currentTime: number): Track | null {
      var selection = this.selectFromPatternIndex(songPool, currentTime);
      if (selection.index > -1) {
        this.lastSelection = selection;
        return songPool[selection.candidates[selection.index]]!;
      }
      return null;
    }

    // jingleOrder 'shuffle_repeat': every pattern tag has its own jingle cycle. A played jingle keeps
    // its place in the pool, but is removed from the candidates of all its tags. As soon as a tag has
    // no unplayed jingles left, all of its jingles are added again in a new random order.
    private consumeShuffledJingle(songPool: (Track | null)[], playedIdx: number): void {
      // index re-added tracks first, so that they stay in front of the new jingle cycle
      this.patternIndexPtr = this.indexTracks(songPool, this.patternIndexPtr);

      for (var tag in patternTags) {
        var candidates = this.patternIndex![tag];
        if (!candidates.includes(playedIdx)) continue;

        candidates = candidates.filter(idx => idx != playedIdx);
        if (!candidates.some(idx => songPool[idx]?.type == JINGLE)) {
          var cycle: number[] = [];
          for (var i = 0; i < songPool.length; i++) {
            var track = songPool[i];
            if (track != null && track.type == JINGLE && (tag == JINGLE || track.tags.includes(tag))) {
              cycle.push(i);
            }
          }
          shuffle(cycle);
          if (cycle.length > 1 && cycle[0] == playedIdx) {
            // do not start the new cycle with the jingle that has just been played
            var swapIdx = 1 + Math.floor(random() * (cycle.length - 1));
            cycle[0] = cycle[swapIdx];
            cycle[swapIdx] = playedIdx;
          }
          candidates = candidates.concat(cycle);
        }
        this.patternIndex![tag] = candidates;
      }
    }

    consumeTrack(songPool: (Track | null)[]): void {
      var selection = this.lastSelection;
      var poolIdx = selection.candidates[selection.index];
      var track = songPool[poolIdx]!;
      if (track.type == JINGLE && scheduler.jingleOrder == 'shuffle_repeat') {
        this.consumeShuffledJingle(songPool, poolIdx);
      }
      else {
        // Re-add track at end for potential reuse
        songPool.push(track);
        songPool[poolIdx] = null;
        selection.candidates.splice(selection.index, 1);
      }
      this.patternFailed = 0;
      tagPatternPtr = (tagPatternPtr + 1) % tagPattern.length;
    }
  }

  var trackRuleEngine = new TrackRuleEngine();
  var scheduler = new Scheduler(trackRuleEngine);
  var trackPool = new TrackPool(trackRuleEngine, scheduler);
  var selectorBase = new SimpleTrackSelector();
  var tagPatternSelector = new TagPatternTrackSelector();

  var activeSelector: TrackSelectorBase = selectorBase;
  var tagPatternPtr: number = 0;
  var patternTags: { [tag: string]: boolean } = {};

  // Random number generator - can be injected for testing
  var random: () => number = opts.random ?? Math.random;

  var debug: boolean = opts.debug ?? false;

  function log(msg: string): void {
    if (debug) console.log(msg);
  }

  // basic array shuffle function
  // source: http://stackoverflow.com/questions/6274339/how-can-i-shuffle-an-array-in-javascript
  function shuffle<T>(a: T[]): void {
    partialShuffle(a, a.length);
  }

  function partialShuffle<T>(a: T[], len: number): void {
    var j: number, x: T, i: number;
    for (i = len; i; i--) {
      j = Math.floor(random() * i);
      x = a[i - 1];
      a[i - 1] = a[j];
      a[j] = x;
    }
  }







  function selectFromScheduledCandidates(candidates: Track[]): Track {
    return activeSelector.selectFromScheduledCandidates(candidates, time);
  }

  function updateSelectionState(song: Track): void {
    activeSelector.updateSelectionState(song, time);
  }

  // Helper: insert any due scheduled events into the playlist.
  // song: the next candidate song (used for jingle/news collision checks in no-pattern mode; null in pattern mode).
  // Returns { addSong } where addSong may be set to false when the next song should be skipped (no-pattern mode only).
  function insertScheduledEvents(nextIsJingle : boolean, nextIsShortTrack : boolean): { tracksAdded : boolean, skipJingle: boolean } {
    var skipJingle = false;
    var addScheduled = true;
    var tracksAdded = false;
    while (nextScheduled != null && time >= nextScheduled.minTime && addScheduled) {
      addScheduled = true;

      if (nextScheduled.jingleCollision != 'keep_both') {
        var lastIsJingle = playlistTracks.length > 0 && playlistTracks[playlistTracks.length - 1].type == JINGLE;
        if (lastIsJingle || nextIsJingle) {
          if (nextScheduled.jingleCollision == 'move') {
            if (moveCnt < 2) {
              addScheduled = false;
              moveCnt++;
            }
          } else if (nextScheduled.jingleCollision == 'skip_scheduled') {
            addScheduled = false;
          } else if (nextScheduled.jingleCollision == 'remove_jingle') {
            if (lastIsJingle) {
              time -= playlistTracks[playlistTracks.length - 1].duration * 1000;
              playlistTracks.splice(playlistTracks.length - 1, 1);
            }
            if (nextIsJingle) {
              skipJingle = true;
            }
          }
        }
      } else if (nextIsShortTrack && playlistTracks.length > 0 && nextScheduled.type == NEWS && moveCnt == 0) {
        // short jingle or moderation - push back
        addScheduled = false;
        moveCnt++;
      }

      if (addScheduled) {
        log(new Date(time).toLocaleString() + " for " + new Date(nextScheduled.minTime).toLocaleString() + " / " + nextScheduled.type);
        scheduler.processScheduledElement(nextScheduled);
        for (var t = 0; t < nextScheduled.tracks!.length; t++) {
          playlistTracks.push(nextScheduled.tracks![t]);
          log(nextScheduled.tracks![t].title + " " + nextScheduled.tracks![t].duration);
          updateSelectionState(nextScheduled.tracks![t]);
          time += nextScheduled.tracks![t].duration * 1000;
        }
          tracksAdded = true;
        nextScheduled = sIdx < scheduler.scheduledTracks.length ? scheduler.scheduledTracks[sIdx++] : null;
        moveCnt = 0;
      } else if (time > nextScheduled.maxTime && nextScheduled.jingleCollision != 'move') {
        // elements to be moved stay in the queue and are inserted after a later track
        nextScheduled = sIdx < scheduler.scheduledTracks.length ? scheduler.scheduledTracks[sIdx++] : null;
        moveCnt = 0;
      }
    }
    return { tracksAdded: tracksAdded, skipJingle: skipJingle };
  }

  // Helper: insert preserved jingles / moderation tracks that are due at the current song count
  function insertPreservedTracks(playlist : Track[]): void {
    while (trackPool.preservedTracks.length > 0 && trackPool.preservedTracks[0].position == numberOfSongs) {
      var preserved = trackPool.preservedTracks.shift()!;
      playlist.push(preserved);
      time += preserved.duration * 1000;
    }
  }

  // Helper: add a track (with its bound tracks and linked moderation tracks) to the playlist.
  // Returns the total duration (ms) of all tracks inserted.
  function addTrackToPlaylist(playlist : Track[], song: Track): number {
    var added = 0;

    // preserved tracks located before the first song
    insertPreservedTracks(playlist);

    // Handle bound track rules (before)
    if (trackRulesEnabled && song.type == SONG) {
      var lastTrack = playlistTracks.length > 0 ? playlist[playlist.length - 1] : null;
      var boundResult = trackRuleEngine.getBoundTracksForSong(song, time, lastTrack, null);
      for (var b = 0; b < boundResult.before.length; b++) {
        var entry = boundResult.before[b];
        if (entry.replaceLast && playlist.length > 1 && (!opts.protectFirstJingle || playlist.length > 1)) {
          playlist.splice(playlist.length - 1, 1);
        }
        playlist.push(entry.track);
        playlist[playlist.length - 1].linked = true;
        time = trackRuleEngine.markRuleApplied(entry.rule, time);
        added += entry.track.duration * 1000;
      }
    }

    // Handle linked moderation tracks (before)
    if (trackPool.hasLinkedTracks && song.id in trackPool.tracksBefore) {
      playlist.push(trackPool.tracksBefore[song.id]);
      playlist[playlist.length - 1].linked = true;
      time += trackPool.tracksBefore[song.id].duration * 1000;
      added += trackPool.tracksBefore[song.id].duration * 1000;
    }

    // Add the song itself
    playlist.push(song);
    time += song.duration * 1000;
    added += song.duration * 1000;

    if(song.type === SONG) {
      numberOfSongs++;
    }

    // Update active selection state
    updateSelectionState(song);

    insertPreservedTracks(playlist);

    // Handle bound track rules (after)
    if (trackRulesEnabled && 'boundTo' in song && song.boundTo!.length > 0) {
      var lastTrack2 = song;
      var boundResult2 = trackRuleEngine.getBoundTracksForSong(song, time, lastTrack2, null);
      for (var b2 = 0; b2 < boundResult2.after.length; b2++) {
        var entryAfter = boundResult2.after[b2];
        playlist[playlist.length - 1].linked = true;
        playlist.push(entryAfter.track);
        time += entryAfter.track.duration * 1000;
        added += entryAfter.track.duration * 1000;
        trackRuleEngine.markRuleApplied(entryAfter.rule, time - entryAfter.track.duration * 1000);
      }
    }

    // Handle linked moderation tracks (after)
    if (trackPool.hasLinkedTracks && song.id in trackPool.tracksAfter) {
      playlist[playlist.length - 1].linked = true;
      playlist.push(trackPool.tracksAfter[song.id]);
      time += trackPool.tracksAfter[song.id].duration * 1000;
      added += trackPool.tracksAfter[song.id].duration * 1000;
    }

    return added;
  }

  // Customizable functions

  function customScheduledElementCreate(_rule: ScheduledRule, _trackIdx: number, _scheduledElement: ScheduledElement): void { }

  function customInitialize(): void { }

  // Main code

  /* Initialization */
  trackRuleEngine.initialize();
  trackRuleEngine.initializeSchedulingBoundTracks();
  scheduler.initializeSelectorTags();

  if (trackStats != null) {
    var baseTime = executionTime;
    var lastTrackEnd = 0;
    for (var i = 0; i < trackStats.length; i++) {
      if (i > trackStats.length - 12 && trackStats[i].artist != null) {
        var artistName = trackPool.normalizeArtist(trackStats[i].artist!.name);
        trackPool.recentArtists[artistName] = true;
      }
      var started = Date.parse(trackStats[i].started_at);
      scheduler.lastStartedAt[trackStats[i].id] = started;
      var endsAt = Date.parse(trackStats[i].ends_at);
      lastTrackEnd = Math.max(lastTrackEnd, endsAt);
      var diff = Math.floor((baseTime - started) / MIN);
      if (diff < trackPool.avoidRepeat * 60) {
        if (trackPool.lastPlays[trackStats[i].id] == null) {
          trackPool.lastPlays[trackStats[i].id] = diff;
        }
      }
      if (trackStats[i].type == JINGLE) {
        scheduler.lastJinglePlay = diff;
      }
      if (trackRulesEnabled && trackStats[i].id in trackRuleEngine.boundTracks && 'rules' in trackRuleEngine.boundTracks[trackStats[i].id]) {
        for (var r = 0; r < trackRuleEngine.boundTracks[trackStats[i].id].rules!.length; r++) {
          trackRuleEngine.markRuleApplied(trackRuleEngine.boundTracks[trackStats[i].id].rules![r], started);
        }
      }
      if (trackStats[i].id == 1 || trackStats[i].id == 2) { // exclude wheather here as it may repeat more often in a later version
        scheduler.lastNewsStarted = started;
      }
    }
    if (lastTrackEnd > baseTime) {
      startTime = lastTrackEnd;
    }
  }

  if (tagPattern.length > 0 && !trackPool.hasEnoughTaggedTracks(tracks, tagPattern, 60 * 60)) {
    log("Discarding tag pattern - not enough tracks");
    tagPattern = [];
  }

  tagPattern.forEach(t => (patternTags[t] = true));

  customInitialize();

  /* Execution - Phase 1: Build song candidate pool */
  var songPool: (Track | null)[] = trackPool.build();

  /* Execution - Phase 2: Pre-compute all scheduled events */
  var tagPatternContainsJingles = false;
  if (tagPattern.length > 0) {
    // Check if any jingle track has a tag referenced by the tag pattern.
    // If not, jingles need to be scheduled separately.
    if (JINGLE in patternTags) {
      tagPatternContainsJingles = true;
    }
    for (var i = 0; i < tracks.length && !tagPatternContainsJingles; i++) {
      if (tracks[i].type == JINGLE) {
        for (var t = 0; t < tracks[i].tags.length; t++) {
          if (tracks[i].tags[t] in patternTags) {
            tagPatternContainsJingles = true;
            break;
          }
        }
      }
    }
  }

  if (scheduler.newsTracks.length > 0) {
    scheduler.scheduleNews();
  }
  if (tagPattern.length == 0 || !tagPatternContainsJingles) {
    scheduler.scheduleJingles();
  }
  if (scheduler.adTrigger != null) {
    scheduler.scheduleAdTriggers();
  }
  if (schedulingRulesEnabled) {
    scheduler.scheduleByRules();
  }

  // Activate track rules
  trackRuleEngine.activateRules();

  /* Execution - Phase 3: Unified single-pass assembly with active song selection */
  scheduler.scheduledTracks.sort(function (a, b) { return a.minTime - b.minTime; });

  // Reset tag sequence rule indices for the assembly phase
  selectorBase.tagSequenceRules.forEach(r => (r.index = 0));

  var playlistTracks: Track[] = [];
  var time = startTime;
  var sIdx = 0;
  var nextScheduled: ScheduledElement | null = sIdx < scheduler.scheduledTracks.length ? scheduler.scheduledTracks[sIdx++] : null;
  var moveCnt = 0;
  var numberOfSongs = 0; // songs in playlistTracks

  // Song selection: either from songPool (no pattern) or patternIndex (with pattern)
  var usePatternIndex = tagPattern.length > 0;
  var selector: SimpleTrackSelector | TagPatternTrackSelector;

  if (usePatternIndex) {
    activeSelector = tagPatternSelector;
    selector = tagPatternSelector;

    // Build pattern index for tag pattern mode
    // Merge jingles into songPool for pattern-based selection
    if (scheduler.jingleOrder != 'preserve') {
      shuffle(scheduler.jingles);
    }
    songPool = songPool.concat(scheduler.jingles);

    tagPatternSelector.initializePatternIndex(songPool);
  } else {
    selector = selectorBase;
  }

  // Populate artist pre-block schedule from non-late-selection scheduled songs.
  // scheduledTracks is already sorted by minTime (above), so arrays are in ascending order.
  if (schedulingRulesEnabled) {
    for (var i = 0; i < scheduler.scheduledTracks.length; i++) {
      var se = scheduler.scheduledTracks[i];
      if ('preBlockArtist' in se) {
        var preBlockArtist = se.preBlockArtist!;
        if (!(preBlockArtist in activeSelector.artistScheduled)) {
          activeSelector.artistScheduled[preBlockArtist] = [];
        }
        activeSelector.artistScheduled[preBlockArtist].push(se.minTime);
      }
    }
  }

  // Unified assembly loop
  var playlistLen = 0;
  while (playlistLen < duration * 1000 && selector.hasMore(songPool)) {
    var track = selector.selectNext(songPool, time);
    if (track == null) {
      if (!selector.hasMore(songPool)) break;
      continue;
    }

    var nextIsJingle = track.type === JINGLE;
    var nextIsShortTrack = track.type != SONG && track.duration < 60 && !('linked' in track);

    // Check if any scheduled events are due
    var lastIsLinked = playlistTracks.length > 0 && 'linked' in playlistTracks[playlistTracks.length - 1];

    var result;
    if(!lastIsLinked) {
      result = insertScheduledEvents(nextIsJingle, nextIsShortTrack);
    }
    else {
      result = { tracksAdded: false, skipJingle : false};
    }

    // In pattern mode, recalculate playlistLen from time after scheduled insertions
    if (usePatternIndex) {
      playlistLen = time - startTime;
    }

    if(!result.skipJingle && result.tracksAdded) {
      // other song may have been added - re-evaluate next song
      var reselected = selector.reselect(songPool, time);
      if (reselected != null) {
        track = reselected;
      } else if (!usePatternIndex) {
        break;
      }
    }

    if (!result.skipJingle) {
      if (usePatternIndex) {
        playlistLen += addTrackToPlaylist(playlistTracks, track);
      } else {
        addTrackToPlaylist(playlistTracks, track!);
      }
    }

    // Consume the selected track
    selector.consumeTrack(songPool);
  }

  return playlistTracks;
})
```
