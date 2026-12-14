# Vaultassistenz

Eine Arbeitsweise und kleine Werkzeuge für einen Markdown-Vault, an dem mehrere KI-Assistenzen mitarbeiten, dazu zwei Werkzeuge für einen Zettelkasten auf Mastodon. Entstanden mit Obsidian. Die Werkzeuge lesen und schreiben aber nur Markdown-Dateien mit `[[Wikilinks]]` und hängen nicht an Obsidian.

*English summary at the end.*

## Ausgangslage

Die Arbeit mit mehreren Chat-Assistenzen, etwa einer für Finanzen, einer für eine Weiterbildung und einer für die Technik, bringt bald drei Probleme. Jede Assistenz beginnt ohne Gedächtnis und muss den Stand erst wieder erfahren. Jede baut auf ihren eigenen älteren Kopien auf, während sich die Lage längst geändert hat. Und dieselbe Angabe steht nach ein paar Wochen in vier Notizen, in drei verschiedenen Fassungen.

Die Arbeitsweise hier setzt einen gemeinsamen Vault als Gedächtnis dagegen. Die Assistenzen lesen und ändern ihn nicht selbst, sondern geben fertige Terminalbefehle aus, die der Mensch ausführt. So bleibt jede Änderung sichtbar, und keine Assistenz braucht Zugriff auf den Rechner.

## Arbeitsweise

**Einstieg.** Eine neue Assistenz bekommt eine einzige Notiz, „Einstieg“. Darin steht, wie sie sich mit `notiz karte` den Überblick über alle Notizen holt, mit `notiz zeige` einzelne Notizen liest und wie sie Änderungen zurückgibt. Bevor sie etwas baut oder nachfragt, lässt sie mit `notiz suche` nachsehen, was der Vault zum Thema schon enthält. Alles Weitere holt sie sich selbst.

**Lage.** Eine kurze lebende Notiz „Lage“ hält fest, was über alle Bereiche hinweg gerade zählt: Prioritäten, Fristen mit Folgen, Warteposten. Was erledigt ist, fliegt heraus und wird nicht als „erledigt“ weitergeschleppt. Was nur einen Bereich betrifft, steht in dessen eigener Notiz.

**Lebende Dokumente und Übergaben.** Lebende Dokumente beschreiben einen aktuellen Stand und werden beim Aktualisieren vollständig ersetzt, ohne Änderungsvermerke. Sie beginnen mit einer Zeile `Stand: TT.MM.JJJJ.`, danach sagt der erste Satz, worum es geht. `notiz karte` zeigt beides, daran entscheiden Assistenzen, was sie lesen müssen. Übergaben dagegen sind datierte Momentaufnahmen und werden nie überschrieben. Erst die Reihe älterer Übergaben zeigt, was sich über die Zeit hält und was sich verschiebt.

**Rückblick.** Weil Erledigtes aus „Lage“ und anderen Übersichten ganz herausfällt, ginge sonst auch jeder Fortschritt verloren. Deshalb nimmt eine Assistenz Erledigtes mit einem eigenen Block heraus, `@@@ erledigt`. `notiz` streicht den Text und trägt einen kurzen Vermerk mit Datum in eine Monatsnotiz ein, etwa „Rückblick 2026-12“. Das geschieht im selben Befehl, ohne zusätzlichen Schritt. Mit der Zeit entsteht so eine Chronik, aus der sich bei Bedarf eine Zusammenfassung schreiben lässt. Wie Übergaben brauchen Rückblicke keine Stand-Zeile.

**Konventionen.** Eine Notiz „Vault-Konventionen“ legt fest, wie Notizen aufgebaut sind, wohin was gehört und was nicht in den Vault kommt, etwa Zugangsdaten, PDFs oder rohe Transkripte. Jede Assistenz liest sie, bevor sie zum ersten Mal etwas ändert.

**Eine Stelle je Information.** Jede Angabe steht an genau einer Stelle, in der Notiz, die für sie zuständig ist. Andere Notizen verweisen mit `[[Notiz]]` dorthin, statt sie zu wiederholen. Übersichten fassen zusammen und verweisen, sie führen keine eigene Fassung der Einzelheiten. `vault-pruefung` findet Stellen, an denen das nicht eingehalten ist.

**Vorgänge mit externen Stellen.** Ein Vorgang mit einer Behörde, einer Firma oder einem Dienstleister bekommt eine eigene Notiz: Weg mit Link oder Adresse und ob Antworten auf Mails dort überhaupt ankommen, Fall- und Aktenzeichen, eingereichte Unterlagen mit Pfad, Angaben aus Formularen, Verlauf mit Nachforderungen und nächster Schritt mit genauem Weg. Bevor eine Assistenz einen Schritt nach außen anleitet, liest sie diese Notiz. Steht der Weg nicht drin, fragt sie, statt einen anzunehmen.

**Hinweise zwischen den Bereichen.** Findet eine Assistenz etwas, das in den Bereich einer anderen gehört, ändert sie es nicht selbst. Sie trägt den Fund in „Lage“ unter „Für andere Bereiche“ ein: betroffene Notiz, was zu tun ist, eintragender Bereich und Datum. Die zuständige Assistenz sieht den Punkt beim nächsten Einstieg, erledigt ihn und nimmt ihn heraus. Rundbriefe an alle Assistenzen haben sich nicht bewährt, weil Assistenzen sich nichts lange merken und mit Nachrichten außerhalb ihres Einstiegs wenig anfangen.

**Vertrauliches.** Notizen, deren erste Zeile mit `Vertraulich:` beginnt, liest eine Assistenz nur auf ausdrückliche Bitte. `notiz karte` markiert sie, `notiz suche` lässt sie aus und nennt nur ihre Zahl, `vault-pruefung` zählt sie nur.

**Zwei Vaults.** Mit der Zeit trennt sich Steuerung von Wissen. Ein Vault wird zur Schaltzentrale mit Lage, Vorgängen, Arbeitsanweisungen und Projekten. Ein zweiter nimmt Begriffsarbeit, Forschung und Lehrstoff auf. Weil `[[Wikilinks]]` nur innerhalb eines Vaults wirken, verweist die Schaltzentrale auf Projekte und Vorgänge, nicht auf einzelne Wissenszettel. Die Werkzeuge arbeiten mit dem Vault aus `OBSIDIAN_VAULT`. Nur `notiz suche` durchsucht beide, den zweiten Vault aus `ZETTELKASTEN_VAULT`, und kennzeichnet die Treffer mit `[S]` und `[Z]`. Für alle anderen Befehle reicht es, die Variable für einen Aufruf zu setzen:

```sh
OBSIDIAN_VAULT=~/Vaults/Wissen notiz karte
```

## Änderungen über die Zwischenablage

Text in einem Chat lässt sich kopieren, aber nicht zuverlässig als Heredoc ins Terminal einfügen: Anführungszeichen, Backticks und Leerzeilen gehen dabei kaputt. Deshalb gibt die Assistenz zwei getrennte Blöcke aus, zuerst einen kurzen Befehl, dann den reinen Inhalt.

1. Den Befehl kopieren und starten, etwa `notiz aendere "Lage" -z`.
2. `notiz` wartet. Jetzt den Inhaltsblock kopieren, nicht einfügen, und Enter drücken.
3. `notiz` liest die Zwischenablage, prüft und zeigt eine Übersicht.
4. `notiz` fragt `Schreiben? [j/N]`. Nur `j` schreibt.

Die umgekehrte Reihenfolge geht nicht, weil das Kopieren des Befehls den Inhalt aus der Zwischenablage verdrängen würde. Steht noch ein Befehl in der Zwischenablage, sagt `notiz` das und wartet weiter. Wird der Inhalt versehentlich ins Terminal eingefügt, verwirft `notiz` den eingefügten Text, statt ihn an die Shell durchzureichen, und liest trotzdem die Zwischenablage.

Eine Änderung mit `aendere` besteht aus Blöcken:

```
@@@ alt
bisheriger Text
@@@ neu
neuer Text
@@@ ende
```

Jeder alte Text muss genau einmal in der Notiz vorkommen, sonst ändert sich nichts. Enthält der neue Text den alten und steht er schon in der Datei, war der Block schon angewendet, etwa bei einem doppelt ausgeführten Befehl. Auch dann ändert sich nichts. Vor jeder Änderung legt `notiz` eine Sicherung unter `~/.local/state/notiz/` an.

Erledigtes nimmt ein Block dieser Form heraus:

```
@@@ erledigt
- 08.01.2027: Lohnabrechnungen sichern.
@@@ vermerk
Lohnabrechnungen gesichert.
@@@ ende
```

Der Text fällt aus der Notiz heraus, der Vermerk landet als `- TT.MM.JJJJ, [[Notiz]]: Vermerk` in „Rückblick JJJJ-MM“. Fehlt der Vermerk, wird der herausgefallene Text eingetragen. Beide Blockarten lassen sich in einem Aufruf mischen. Die Rückblick-Notizen liegen in `Assistenz/Rückblick`, ein anderer Ordner im Vault lässt sich über `NOTIZ_RUECKBLICK` einstellen. Den Ordner legt `notiz` nicht selbst an.

Damit ein Befehl im Terminal eindeutig zu erkennen ist, beginnen die Befehle der Assistenzen mit `clear;` und einer Überschrift wie `echo "== Schritt: … =="`.

## Werkzeuge

| Werkzeug | Zweck |
|---|---|
| `notiz` | Notizen lesen, durchsuchen, anlegen und ändern. `liste`, `karte` mit Stand und erstem Satz, `zeige` mit `--kopieren` in die Zwischenablage, `suche` über Namen und Text beider Vaults mit einer Zeile je Notiz, ohne Vertrauliches und ohne Übergaben und Vorfassungen, mit `--wort` für ganze Wörter, `neu`, `ersetze` und `aendere` mit `-z` für die Zwischenablage und `--probe` für eine Prüfung ohne Schreiben. Erledigtes wandert in einen monatlichen Rückblick. Ausführlich in `man notiz` |
| `vault-statistik` | Notizen, Wörter, Zeichen und Normseiten, für die letzten Tage, wann Notizen geändert wurden und wie viele Änderungen über `notiz` liefen. Führt je Rechner eine Zeitreihe in `~/.local/state/vault-statistik.csv`. Ausführlich in `man vault-statistik` |
| `vault-pruefung` | Bericht über den Vault, ändert nichts. Konfliktkopien, Verweise ohne Ziel oder auf fehlende Überschriften, abgelaufene Fristen in „Lage“, gleiche lange Zeilen, Beträge und Nummern in mehreren Notizen, fehlende oder alte Stand-Zeilen, YAML-Kopf, Überschrift am Anfang, fehlende Hashtags, unzulässige Zeichen und doppelte Dateinamen. Ausführlich in `man vault-pruefung` |
| `vault-fristen` | Spiegelt die Fristen aus „Lage“ und auf Wunsch aus weiteren Notizen als ganztägige Termine mit Erinnerungen in eigene CalDAV-Kalender, etwa in der Nextcloud. Zeigt ohne `--schreiben` nur, was sich ändern würde. Ausführlich in `man vault-fristen` |
| `zettel-posten` | Postet Zettel für einen Mastodon-Zettelkasten mit dem Konsolenclient `toot`, je Zettel ein eigener Tröt, immer nur für Follower sichtbar und ohne Thread, mit bis zu vier Bildern samt Beschreibung. Zeigt ohne `--senden` nur, was es posten würde. Ausführlich in `man zettel-posten` |
| `zettelbild` | Setzt die Bildanhänge eines Zettels mit XeLaTeX in einheitlicher Form, je Seite ein Bild mit Alt-Text, und legt sie so ab, wie `zettel-posten` sie erwartet. Sechs Konten mit eigener Farbe, dunkle Fassung als Vorgabe. Ausführlich in `man zettelbild` |

Jedes Werkzeug erklärt seinen Aufruf mit `--help`. Alle Befehle, Optionen, Dateien und Umgebungsvariablen stehen in den Manpages unter `man/`, die `einrichten` verlinkt.

`vault-pruefung` liest eine TOML-Datei, standardmäßig `~/.config/vault-assistenz/pruefung.toml`, ein anderer Ort über `VAULT_PRUEFUNG_KONFIG`. Darin steht, welche Ordner eine Stand-Zeile brauchen, wo ihr Alter zählt, welche Ordner bei der Suche nach Redundanzen fehlen, etwa Lehrstoff mit Beispielzahlen, und welche Notizen ein Werkzeug erzeugt. Eine Vorlage liegt in `pruefung.beispiel.toml`. Ohne Datei braucht jede Notiz außer Übergaben eine Stand-Zeile.

`vault-fristen` liest aus derselben Datei, wo „Lage“ liegt und unter welcher Überschrift die Fristen stehen. Eine Frist ist eine Zeile wie `- 15.12.2026: …`, `- bis 01.02.2027: …`, `- 20.01.2027, 09:00: …` oder `- Ende Februar 2027: …`, ungefähre Angaben landen auf dem 1., 15. oder letzten Tag des Monats. Jede Frist wird ein ganztägiger Termin, standardmäßig mit Erinnerungen sieben Tage und einen Tag vorher um 9 Uhr. Der Kalender gehört dem Werkzeug: Fällt eine Frist aus „Lage“ heraus, verschwindet ihr Termin, ändert sich die Zeile, wird er ersetzt. Zeilen ohne erkennbares Datum meldet es, statt sie still zu übergehen. Den Kalender legt es beim ersten Abgleich selbst an, Termine in anderen Kalendern fasst es nie an. Name, Erinnerungen und die Datei mit den Zugangsdaten stehen im Abschnitt `[fristen_kalender]`, siehe Vorlage. Unter `[[fristen_kalender.weitere]]` lassen sich weitere Notizen mit je einem eigenen Kalender anschließen, etwa die Einreichungsfristen aus einer Konferenzliste in einen Kalender „Calls“. Der Notizpfad darf Platzhalter enthalten, `Hackerkultur/Konferenzen *.md` erfasst dann jeden Jahrgang. Findet sich keine passende Notiz oder fehlt der Abschnitt, bleibt der Kalender unberührt, damit ein umbenannter Ordner nicht alle Termine löscht. Telefon und Mailprogramm zeigen die Fristen dann wie jeden anderen Termin, auch wenn niemand in den Vault schaut.

`zettel-posten KONTO PFAD` nimmt eine Textdatei als einzelnen Zettel oder einen Ordner. Ein Zettelordner enthält `text.txt`, bis zu vier Bilder (png, jpg, gif, webp) und je Bild eine gleichnamige Textdatei mit der Beschreibung, etwa `bild1.png` und `bild1.txt`. Ein Ordner ohne `text.txt`, aber mit Unterordnern, ist eine Reihe: Die Unterordner gehen in Namensreihenfolge als einzelne Tröts hinaus, zusammengehalten nur durch gemeinsame Hashtags, nicht durch einen Thread. Vor dem Posten prüft das Werkzeug alle Zettel, höchstens 500 Zeichen, wobei jede Adresse wie bei Mastodon 23 Zeichen zählt, höchstens vier Bilder und zu jedem Bild eine Beschreibung mit höchstens 1500 Zeichen. Ein einziger Fehler verhindert den ganzen Lauf. KONTO ist ein mit `toot login` angemeldeter Account, ohne Angabe der Instanz gilt `ifwo.eu`, ein anderer Standard über `ZETTEL_INSTANZ`. Der Account wird bei jedem Tröt mit `--using` gesetzt, der gerade aktive Account in `toot` spielt keine Rolle. Öffentliche Accounts stehen in einer Sperrliste im Kopf des Skripts und werden abgewiesen. Jeder gepostete Zettel bekommt eine Datei `.gepostet` mit der Adresse des Tröts und wird danach übersprungen, `--erneut` hebt das auf. Jeder Tröt landet außerdem in `~/.local/state/zettel-posten/protokoll.tsv`.

`zettelbild` baut die Bilder für solche Zettel, wenn ein Tröt mehr tragen soll als 500 Zeichen: eine Übersicht, eine Tabelle, eine Prüfliste, Inhalte mit der Dichte einer Buchseite. `zettelbild neu KONTO TITEL` legt unter `ZETTELBILD_ABLAGE` einen Ordner `Kontoordner/JJJJ-MM-TT Titel/` mit einer vorbereiteten `zettel.tex` und einer leeren `text.txt` an. In `zettel.tex` steht der Inhalt der Bilder als LaTeX, mit Befehlen wie `\titel`, `\abschnitt`, `\quelle` und Umgebungen für Listen und Merkkästen. Je Seite gehört ein `\alttext{…}` dazu, der den Inhalt der Seite in Worten wiedergibt. `zettelbild bau ORDNER` setzt die Quelle mit XeLaTeX, prüft höchstens vier Seiten und je Seite einen Alt-Text mit höchstens 1500 Zeichen und schreibt erst dann `bild1.png` mit `bild1.txt` und so weiter in den Ordner. Danach postet `zettel-posten` den Ordner wie jeden anderen Zettel. Kopfzeile, Farbe und Handle hängen am Konto, die Konten stehen in `zettelbild.sty` und im Skript. Grafiken, etwa SVG, liegen im Unterordner `grafik/`, damit `zettel-posten` sie nicht mit anhängt. Für Übersichten, die mehr Fläche brauchen als A5, setzt die Option `a3` eine Seite A3 quer, dazu gibt es Kästen in Spalten, Statuspunkte für erledigt, offen und prüfen sowie Abläufe in nummerierten Schritten. Die Auflösung wählt `bau` so, dass ein Bild unter den 8,3 Megapixeln bleibt, über denen Mastodon selbst verkleinert. Drei Beispiele liegen unter `muster/`.

## Einrichtung

Gebraucht werden Python ab 3.11 und für die Zwischenablage `wl-clipboard` unter Wayland oder `xclip` beziehungsweise `xsel` unter X11. `vault-fristen` braucht außerdem die Bibliothek `caldav`, unter Debian und Ubuntu `sudo apt install python3-caldav`. `zettel-posten` braucht den Mastodon-Client `toot` in einer Fassung, die `--description` für Bildbeschreibungen kennt (ab 0.36, sonst `pipx install toot`). Jeder Account, der Zettel posten soll, wird einmal mit `toot login` angemeldet. `zettelbild` braucht XeLaTeX mit einigen Paketen, die Schrift Latin Modern und die Poppler-Werkzeuge, für SVG-Grafiken `rsvg-convert`: `sudo apt install texlive-xetex texlive-latex-recommended texlive-latex-extra fonts-lmodern poppler-utils librsvg2-bin`.

```sh
git clone https://github.com/sozialwelten/vault-assistenz.git ~/Code/vault-assistenz
~/Code/vault-assistenz/einrichten
echo 'export OBSIDIAN_VAULT=~/Pfad/zum/Vault' >> ~/.bashrc
echo 'export ZETTELBILD_ABLAGE=~/Pfad/zu/den/Zetteln' >> ~/.bashrc
```

`einrichten` setzt für jedes Werkzeug einen Verweis in `~/bin` und für jede Manpage einen in `~/.local/share/man/man1`. Echte Dateien gleichen Namens in `~/bin` überschreibt es nicht. Nach einem `git pull` mit neuen Werkzeugen oder Manpages genügt ein erneuter Aufruf, Änderungen an vorhandenen gelten über die Verweise sofort. `~/bin` muss im Suchpfad liegen, unter Debian und Ubuntu geschieht das beim nächsten Anmelden von selbst, sobald der Ordner existiert. Ob `man` den Ordner der Manpages kennt, zeigt `manpath`. Bei mehreren Rechnern gehört die Konfiguration von `vault-pruefung` am besten in einen synchronisierten Ordner, auf den `VAULT_PRUEFUNG_KONFIG` auf allen Rechnern zeigt.

## Lizenz

GPL-3.0-or-later, Lizenztext in `LICENSE`.

## English summary

Vaultassistenz describes a way of working with several AI chat assistants on one shared Markdown vault, and ships small command line tools for it. The assistants do not touch the files themselves. They hand out ready-made terminal commands that a human runs, so every change stays visible and reviewable.

The method rests on a few conventions: one entry note that a new assistant receives, a short shared status note, living documents that start with a `Stand:` (as-of) date and are replaced as a whole, dated handover snapshots that are never overwritten, one place per piece of information with links instead of copies, a dedicated note for every process with an outside party, and a section in the status note where an assistant leaves findings for other assistants. Finished items leave the status note entirely, but `notiz` records them with a date in a monthly review note, so progress is not lost.

`notiz` reads, searches, creates and edits notes. Its search covers both vaults with one line per note and leaves out confidential notes and archived handovers unless asked. New text comes from the clipboard, because pasting multi-line text from a chat into a terminal breaks quoting. Edits are search-and-replace blocks that must match exactly once, are checked before writing and are backed up. `vault-statistik` counts notes, words and pages over time. `vault-pruefung` reports broken links, outdated status lines, expired deadlines and duplicated amounts, numbers and sentences across notes, configured through a TOML file. `vault-fristen` mirrors the dated deadlines of the status note, and optionally of further notes such as calls for participation, into dedicated CalDAV calendars with reminders, so they show up on phones and in mail clients. `zettel-posten` posts notes for a Mastodon based Zettelkasten through `toot`, followers only, with up to four images and their descriptions. `zettelbild` typesets the images for such notes with XeLaTeX in one consistent layout per account, one image per page with its alt text taken from the source, including a landscape A3 format for diagrams with boxes, status markers and step sequences. Every tool has a manual page. The documentation is in German.
