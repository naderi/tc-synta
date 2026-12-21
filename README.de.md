# Synta

[English](README.md) | **Deutsch**

Ein Quelltext-Betrachter mit Syntaxhervorhebung (Lister-Plugin) für den [Total Commander](https://www.ghisler.com), 32 und 64 Bit.
F3 auf einer Quelltext-Datei, und sie lässt sich direkt lesen – mit Syntaxhervorhebung, Zeilennummern und auf Wunsch einer Minimap. Eine Schaltfläche zeigt minimierten oder unordentlichen Code formatiert an – die Datei selbst wird nie verändert. Sprachen und Farbschemen sind Textdateien, die jeder erweitern kann. Nativ, ohne Laufzeitumgebung, außer dem Plugin muss nichts installiert werden.

![Synta zeigt eine HTML-Datei formatiert, mit Zeilennummern und Minimap](docs/screenshot.png)

## Unterstützte Sprachen

C, C++, C#, Java, JavaScript, TypeScript, Python, PowerShell, Batch, Shell, SQL, Go, Rust, PHP, HTML (mit eingebettetem CSS und JavaScript), Astro, XML, CSS, SCSS/Less, JSON, YAML, TOML, INI, Registry-Dateien, Menüs (.mnu) und Knopfleisten (.bar) des Total Commanders, Markdown, Diff, Lua, Pascal/Delphi, Visual Basic, Ruby, Kotlin, Swift, AutoHotkey, AutoIt, Makefile, Dockerfile, CMake, LaTeX, EDIFACT, CSV/TSV (jede Spalte in einer eigenen Farbe) und Syntas eigene Definitionsdateien.

Dateien ohne Endung werden an ihrem Namen (`Makefile`, `Dockerfile`) an einer `#!`-Zeile oder (bei Registry-Exporten) an der Kopfzeile erkannt; jede andere Textdatei ohne Endung wird als reiner Text angezeigt (`ExtensionlessText=0` in `Synta.ini` schaltet das ab).

## Funktionen

- **Formatiert anzeigen** (Strg+Umschalt+B, Symbol neben *Zeilenumbruch*): JSON, XML, HTML, CSS, SQL und C-ähnliche Sprachen werden schön eingerückt; nur Leerraum ändert sich
- **Code falten** für jede Sprache: Pfeile am Rand (Klick), `Strg+Umschalt+ß` / `´` (US-Tastatur: `[` / `]`; auch `=` / `\`) falten und öffnen den Block am Cursor, `Strg+Alt+` dieselben Tasten alle Blöcke, `Strg+Umschalt+/` und `Strg+Alt+/` wechseln (Ziffernblock: `Strg+Umschalt+-` / `Strg+Umschalt++`, mit Alt für alle); auch im Kontextmenü unter *Code falten*. Die Blöcke ergeben sich aus Klammern und Einrückung (Markdown: Überschriften, INI: Abschnitte). Optional steht die Zahl der ausgeblendeten Zeilen hinter den Punkten: `... (121 Zeilen)`
- **NFO-, DIZ- und ANS-Dateien** öffnen mit engen Zeilen, damit ASCII-Art zusammenhängt (*Zeilenabstand* → *Bei NFO/DIZ immer eng*)
- **Vorkommen markieren**: Wird ein Wort markiert, werden seine weiteren Vorkommen in den sichtbaren Zeilen getönt – ganze Wörter bei einem ganzen Wort, Wortteile bei einer Teilauswahl (*Anzeigeelemente* → *Vorkommen markieren*)
- **Suchfeld** in der oberen Leiste oder der Statusleiste (standardmäßig aus; *Anzeigeelemente* → *Suchfeld in der Leiste*, `Search=2` für nur eine Such-Schaltfläche, die es öffnet, oder *Suchfeld als Overlay (oben rechts)* / `Search=3` für ein kleines Feld über dem Text in der oberen rechten Ecke, das mit Esc verschwindet, sodass erst das zweite Esc den Lister schließt): Eingabe = weiter, Umschalt+Eingabe = zurück, die Schaltfläche `.*` sucht mit regulärem Ausdruck; `Strg+Umschalt+F` springt ins Feld. Neben dem Feld stehen die Nummer des aktuellen Treffers und die Zahl aller Treffer („3 / 12“, rot „Nicht gefunden“); der Suchtext der Total-Commander-Suche (F7 / Strg+F) wird ins Feld übernommen.
- Die Markierung wird auch in der Minimap angezeigt (nur die markierten Spalten)
- Zeilenumbruch (`W`) und Minimap als Symbol-Schaltflächen – gedimmt, wenn aus, mit Tooltips; Zeilennummern, Einrückungslinien und eine Spaltenlinie am Cursor (beide unter *Anzeigeelemente* schaltbar), hervorgehobene aktuelle Zeile
- Sprachauswahl oben links, falls eine Datei falsch erkannt wurde; daneben die Kodierungsauswahl (UTF-8, UTF-16, Windows- und DOS-Codepages), auch im Kontextmenü
- Mit der Maus markieren (Doppelklick: Wort, Klick auf eine Zeilennummer: Zeile), mit Strg+C kopieren, mit Strg+A alles markieren
- URLs (http, https, ftp, www., mailto) werden als Links eingefärbt; Strg+Klick öffnet sie im Standardbrowser bzw. Mailprogramm (der Mauszeiger wird zur Hand, solange Strg gedrückt ist; mit `LinkClick=1` genügt ein einfacher Klick)
- Suche mit dem Suchen-Dialog des Total Commanders (F7 / F3; beginnt am Cursor bzw. beim aktuellen Treffer und springt am Ende nach oben), Gehe zu Zeile (Strg+G), Sprung zur passenden Klammer (Strg+B) oder Markieren bis dorthin (Strg+Alt+B; das Klammerpaar am Cursor wird hervorgehoben); F4 bearbeitet die Datei im Editor des Total Commanders
- Zoom mit Strg+Mausrad oder Strg+/Strg- (auch Ziffernblock), Strg+0 setzt ihn zurück; die Zoomstufe steht in der Statusleiste und im Kontextmenü unter *Zoom*; Schriftart und Tabulatorbreite wählbar. Alt+Links / Alt+Rechts (vorherige / nächste Datei) gibt Synta an den Total Commander weiter
- Drucken (Datei > Drucken): farbig auf weißem Papier, mit Zeilennummern, außer bei `PrintLineNumbers=0`; die Optionen "Text umbrechen" und "Auf Seite einpassen" des Total Commanders werden beachtet; bei markiertem Text druckt "Markierung" nur diesen Text
- Helles und dunkles Design (automatisch wie Windows, wie Total Commander oder fest) im Windows-11-Stil; Farbschemen Ayu (Light, Dark, Mirage, Mirage Light), GitHub, Solarized, One, Catppuccin, Gruvbox, Tokyo Night, Rosé Pine und Visual Studio (jeweils hell und dunkel)
- Textkodierungen: UTF-8, UTF-16 (mit oder ohne BOM) und ältere Codepages (Windows 125x, CP866, CP850, KOI8, Shift-JIS, GBK, Big5, ...), automatisch erkannt und im Kontextmenü umschaltbar (Kodierung); DOS-Text (Rahmenzeichen, Umlaute) wird als CP437/CP850/CP852/CP866 erkannt, NFO-, DIZ-, ASC- und ANS-Dateien öffnen standardmäßig als CP437; Dateien bis 512 MB
- Statusleiste mit Sprache, Kodierung, Zeilenenden und Zoom links; rechts die Cursorposition, die Zahl der markierten Zeichen und die Zeilenzahl (`Zeilen: 250 (12)` – 12 von 250 Zeilen markiert)
- **Vim-Modus** (standardmäßig aus; *Anzeigeelemente* → *Vim-Modus (Navigation)* oder `VimMode=1`): bewegen wie in Vim – `h j k l`, `w b e`, `0 ^ $`, `gg G` (`12G`), `H M L`, `{ }`, `%`, `f t` mit `;` `,`, Marken, `Strg+D` / `Strg+U`, `zz zt zb`, `zo zc za zM zR` für Faltungen, `n N * #` zum Suchen (`/` springt zum Suchfeld), `:` für *Gehe zu Zeile*, `v` / `V` zum Markieren und `y` zum Kopieren, Zähler wie `5j`. Die Statusleiste zeigt `NORMAL` / `VISUAL` / `V-LINE`. Nur Navigation – es wird nichts bearbeitet. Die Buchstabentasten gehören dann Synta (Esc, F-Tasten und Strg-Tasten erreichen weiter den Total Commander, Esc schließt den Lister)
- **Relative Zeilennummern** wie `relativenumber` in Vim (*Anzeigeelemente* → *Relative Zeilennummern* oder `RelativeNumbers=1`): Die Zeilennummern zeigen den Abstand zur Cursorzeile, die ihre eigene Nummer behält
- Deutsche und englische Oberfläche (folgt der Windows-Sprache)

## Eigene Sprachen und Farbschemen

- `Syntaxes\*.syntax`: eine Datei pro Sprache (Schlüsselwörter, Kommentare, Zeichenketten, …). `Syntaxes\_template.syntax` erklärt jeden Schlüssel. `[Beautify]` `IndentStyle=` (`space` oder `tab`) und `IndentSize=` (`1`–`16`) legen die Einrückung einer Sprache fest (Go und Makefile nutzen Tabs, YAML 2 Leerzeichen); sie ersetzen für diese Sprache `TabWidth` und `CopyIndent`, auch der Editor Syntax nutzt sie. `Folding=` legt fest, wie eine Sprache faltet: `none`, `braces`, `indent`, `headings` oder `sections` (Standard: nach Sprachtyp).
- `Syntaxes\global.syntax`: Einstellungen für alle Sprachen. `Links=` listet die URL-Präfixe, die in Text, Kommentaren und Strings als Links eingefärbt werden; eine Sprache kann den Schlüssel überschreiben oder leeren. `LinkEnd=` legt fest, welche Zeichen eine URL beenden, `LinkAfter=` (z. B. `href=" src="`) beginnt einen Link direkt hinter einem solchen Präfix. Eigene Werte gehören in `Syntaxes\global.user.syntax` (gleiches Format, nur die geänderten Schlüssel): Die Datei überschreibt `global.syntax` und wird von einem Update nie angefasst. Reine Textdateien (`.txt`, …) zeigt `Syntaxes\text.syntax`, Logdateien `Syntaxes\log.syntax` (eine Zeile wird nach ihrem Level eingefärbt).
- `Themes\*.json`: eine Datei pro Farbschema, im Farbthema-Format von VS Code – dieselben Dateien nutzt der Editor Syntax, Themes aus VS Code funktionieren also unverändert. `colors` enthält die Editorfarben (`editor.selectionForeground` setzt die Textfarbe in der Auswahl, `tree.tableOddRowsBackground` die Farbe der abwechselnden Zeilen, `editor.selectionHighlightBackground` die Tönung der anderen Vorkommen eines ausgewählten Worts), `tokenColors` die Farben der Syntaxstile nach TextMate-Scope (`#RRGGBB` oder `#RRGGBBAA`, `fontStyle` bold / italic); ein Scope gilt auch für seine Unter-Scopes (`keyword` färbt auch `keyword.control`). Stile, für die VS Code keinen üblichen Scope hat, nutzen `keyword.control.flow`, `entity.other.inherited-class`, `keyword.other.unit`, `constant.character.escape`, `constant.character.entity`, `meta.annotation`, `entity.name.section`, `punctuation` und `markup.changed`; lässt ein Theme sie weg, bekommen sie die Farbe des nächst allgemeineren Scopes. Ältere `Themes\*.theme`-Dateien werden weiterhin gelesen.
- Kontextmenü → *Ordner „Syntaxes“ öffnen* / *Ordner „Themes“ öffnen* (öffnet in einem neuen Tab des Total Commanders) / *Synta.ini im Editor öffnen* (Editor des Total Commanders). Neue oder geänderte Dateien gelten für die nächste Datei, die der Lister öffnet; Fehler stehen in der Statusleiste und unter *Fehler in Definitionsdateien…*.
- Um eine eingebaute Sprache zu ergänzen, legst du `Syntaxes\<name>.user.syntax` neben `<name>.syntax` an (z. B. `html.user.syntax`): Nur die gesetzten Schlüssel ersetzen die Originalwerte, Wortlisten, `Extensions=`, `FileNames=` und `Shebang=` werden ergänzt; ein Update fasst diese Dateien nie an. Um eine eingebaute Sprache komplett zu ändern, kopiere ihre Datei und setze in der Kopie `Priority=1` – ein Update ersetzt die eingebauten Dateien, nicht deine Kopie.
- Update von einer Version vor 1.7: Synta verschiebt deine eigenen Dateien beim ersten Start selbst von `Languages\*.lang` nach `Syntaxes\*.syntax` (auch `*.user.lang`). Du musst nichts von Hand tun.

## Erkennungszeichenfolge

Der Total Commander bietet Synta nur die Dateien an, auf die seine *Erkennungszeichenfolge* (Detect string) passt. Synta baut sie bei der Installation aus den Endungen aller `Syntaxes\*.syntax`-Dateien; im Synta öffnen sich also nur bekannte Quelltext-Typen (dazu Dateien ohne Endung, die Synta selbst prüft). `.ts` und `.mts` brauchen den Term `MULTIMEDIA`, weil der Total Commander sie als Video behandelt.

Für die Erkennungszeichenfolge erlaubt der Total Commander 2 KB. Wird die Liste der Endungen länger (viele eigene Sprachen), weicht Synta auf „alles außer üblichen Binärtypen“ aus (`!(EXT="EXE"|EXT="DLL"|…)`); Dateien ohne Sprache lehnt Synta dann beim Laden ab.

Einzelne Dateitypen lassen sich auch ohne Änderung dieser Zeichenfolge von Synta fernhalten: in `Synta.ini` unter `ExcludeExtensions=` eintragen (zum Beispiel `ts mts`). Synta lehnt diese Dateien dann ab, und der Total Commander nimmt den nächsten Betrachter.

Um Synta auf die gewünschten Typen zu beschränken, ändere die Zeichenfolge unter *Konfigurieren → Optionen → Plugins → Lister-Plugins → Synta → Konfigurieren* oder `detect=` im Abschnitt `[ListerPlugins]` der `wincmd.ini` (nur bei geschlossenem Total Commander):

```
EXT=""|EXT="C"|EXT="H"|EXT="CPP"|EXT="PY"|EXT="JS"|EXT="JSON"|EXT="LANG"|EXT="THEME"|(MULTIMEDIA & (EXT="TS"|EXT="MTS"))
```

## Download und Installation

1. **`Synta.zip`** von der [neuesten Version](https://github.com/naderi/tc-synta/releases/latest) herunterladen.
2. Die ZIP-Datei im Total Commander öffnen (Enter auf der Datei) und die Frage nach der Installation des Plugins bestätigen.

Die Einstellungen stehen in `Synta.ini` neben dem Plugin (alle Schlüssel sind im Abschnitt [Einstellungen](#einstellungen) beschrieben). Voraussetzung: Windows 10 oder 11.

JSON und XML zeigt auch [TreeView](https://totalcmd.net/plugins/treeview) (als Baum und Raster). Sind beide Plugins installiert, öffnet das in *Konfigurieren → Plugins → Lister-Plugins* zuerst aufgeführte diese Dateien.

## Tasten

| Taste | Aktion |
|---|---|
| Strg+B | *Zur passenden Klammer springen* |
| Strg+Alt+B | *Bis zur passenden Klammer markieren* |
| Strg+Umschalt+B | *Formatiert anzeigen* an / aus |
| Strg+G | *Gehe zu Zeile…* |
| Strg+Umschalt+ß / ´ | Block am Cursor falten / öffnen (Ziffernblock: Strg+Umschalt+- / Strg+Umschalt++) |
| Strg+Alt+ß / ´ | Alle Blöcke falten / öffnen (Ziffernblock: Strg+Alt+- / Strg+Alt++) |
| Strg+A, Strg+C | Alles markieren, kopieren |
| F7 / F3 | Suchen (Suche des Total Commanders) |
| F4 | Datei im Editor des Total Commanders bearbeiten |
| Strg+Mausrad, Strg+/Strg- (auch Ziffernblock) | Zoom |
| Strg+0 (auch Ziffernblock) | Zoom zurücksetzen (auf `ZoomDefault`, standardmäßig 100 %) |
| Alt+Links / Alt+Rechts | Vorherige / nächste Datei (macht der Total Commander) |
| Pfeiltasten, Bild auf / ab, Pos1, Ende | Scrollen |
| F1 | Über Synta |

### Tasten ändern

Die Tasten oben lassen sich bis auf F4, Strg+C, Strg+A, F1, Zoom, F3 / Umschalt+F3 und die Scroll-Tasten (das Suchfeld belegt `SearchKey`) in einem Abschnitt `[Keys]` der `Synta.ini` ändern, eine Zeile pro Aktion: `Action=Ctrl+Shift+B`. Mehrere Alternativen trennt man mit Komma (`GoToLine=Ctrl+G,Ctrl+L`); ein leerer Wert oder `None` schaltet die Aktion ab. Nicht aufgeführte Aktionen behalten ihre Standardbelegung. Eine dort gesetzte Taste hat Vorrang vor der Standardbelegung einer anderen Aktion.

```ini
[Keys]
ToggleFormat=Ctrl+Alt+F
ToggleWrap=None
GoToLine=Ctrl+G,Ctrl+L
```

Zuerst die Umschalttasten `Ctrl` (auch `Strg`), `Shift` (auch `Umschalt`) und `Alt`, dann eine Taste: Buchstabe oder Ziffer, `F1`–`F24`, `Enter`, `Tab`, `Space`, `Esc`, `Home`, `End`, `PgUp`, `PgDn`, `Up`, `Down`, `Left`, `Right`, `Ins`, `Del`, `Back`, `Num0`–`Num9`, `NumPlus`, `NumMinus`, `NumMul`, `NumDiv` oder eine Satzzeichentaste als `[` `]` `\` `/` `;` `'` `=` `-` `,` `.` `+` (`Oem1`–`Oem8` nennen diese Tasten nach ihrem Windows-Code, der vom Tastaturlayout abhängt). Es kommen nur Tasten bei Synta an, die der Total Commander weitergibt.

| Aktion | Standard |
|---|---|
| `GoToLine` | Strg+G |
| `GoToBracket` | Strg+B |
| `SelectToBracket` | Strg+Alt+B |
| `ToggleFormat` | Strg+Umschalt+B |
| `ToggleWrap` | W |
| `FoldBlock` | Strg+Umschalt+[ , Strg+Umschalt+= , Strg+Umschalt+NumMinus |
| `UnfoldBlock` | Strg+Umschalt+] , Strg+Umschalt+\ , Strg+Umschalt+NumPlus |
| `ToggleFoldBlock` | Strg+Umschalt+/ |
| `CopyLine` | Strg+Umschalt+C (nur mit `CopyWord=1`) |
| `FoldAll` / `UnfoldAll` / `ToggleFoldAll` | wie die Block-Aktionen, mit Strg+Alt statt Strg+Umschalt |

Weitere Optionen – *Zeilenumbruch*, *Minimap*, *Zeilennummern*, *Textcursor*, *Knöpfe* (oben, Statusleiste oder ausgeblendet), *Tabulatorbreite*, *Zeilenabstand*, *Design*, *Farbschema*, *Schriftart…* – stehen im Kontextmenü (Rechtsklick).

## Einstellungen

`Synta.ini` (Abschnitt `[Synta]`) wird bei der ersten Nutzung neben dem Plugin angelegt; ist dieser Ordner schreibgeschützt, neben der `lsplugin.ini` des Total Commanders. Die meisten Werte lassen sich auch im Lister ändern; sie werden in die Datei zurückgeschrieben.

| Schlüssel | Werte | Bedeutung |
|---|---|---|
| `Theme` | `0` automatisch (Standard), `1` hell, `2` dunkel, `3` wie Total Commander | `0` ist dunkel, wenn der Total Commander oder Windows dunkel ist; `3` folgt nur dem Dunkelmodus des Total Commanders |
| `LightScheme` | Schemaname (Standard `Ayu Light`) | Farbschema im hellen Design |
| `DarkScheme` | Schemaname (Standard `Ayu Dark`) | Farbschema im dunklen Design (auch `Ayu Mirage`) |
| `Font` | Schriftname (Standard `Cascadia Mono`) | Code-Schriftart, nur Festbreitenschriften (siehe `AllFonts`) |
| `AllFonts` | `1` / `0` (Standard `0`) | `1`: Der Schriftdialog bietet alle Schriften an; proportionale wirken gesperrt, weil Synta in einem festen Raster zeichnet |
| `FontSize` | `6`–`40` (Standard `10`, Dezimalstellen erlaubt) | Größe in Punkt (bei 100 % Zoom) |
| `Zoom` | `30`–`400` (Standard `100`) | Aktueller Zoom in Prozent (wird beim Zoomen gespeichert) |
| `ZoomDefault` | `30`–`400` (Standard `100`) | Zoomstufe, auf die Strg+0 zurückgeht |
| `TabWidth` | `1`–`16` (Standard `4`) | Breite eines Tabulators in Zeichen |
| `Wrap` | `1` / `0` (Standard `0`) | Zeilenumbruch |
| `LineNumbers` | `1` / `0` (Standard `1`) | Zeilennummern |
| `Formatted` | `1` / `0` (Standard `0`) | Formatiert anzeigen |
| `Minimap` | `1` / `0` (Standard `0`) | Minimap |
| `Buttons` | `1` / `2` / `0` (Standard `1`) | Wo die Knöpfe für Sprache, Kodierung, Zeilenumbruch, Minimap und *Formatiert anzeigen* sitzen: `1` obere Leiste, `2` Statusleiste, `0` ausgeblendet; alles bleibt im Kontextmenü erreichbar. Ein älteres `TopBar=0` wird zu `2`. |
| `LineSpacing` | `0`–`40` (Standard `4`) | Zusätzlicher Zeilenabstand in Pixeln |
| `Cursor` | `1` / `0` (Standard `1`) | Textcursor: Die Pfeiltasten bewegen ihn (Umschalt markiert, Strg+Pfeile springen wortweise, Strg+Pos1 / Ende; bei Zeilenumbruch gehen Pos1 / Ende zum Anfang / Ende der angezeigten Zeile) statt zu scrollen |
| `EditorArgs` | leer (Standard) oder eine Parametervorlage | Bei eingeschaltetem Textcursor startet F4 den im Total Commander eingestellten Editor mit diesen Parametern statt mit seinen eigenen, damit der Editor die Datei an der Cursorposition öffnen kann. `%1` oder `%FILE%` ist die Datei, `%LINE%` und `%COL%` die Cursorposition (ab 1, die Spalte in Zeichen). Beispiele: `%1 /GoTo(%LINE%:%COL%)` (AkelPad), `"%FILE%:%LINE%:%COL%"` (Syntax). Leer: Der Editor bekommt nur die Datei |
| `LinkClick` | `1` / `0` (Standard `0`) | `1`: Ein einfacher Klick auf einen Link öffnet ihn (ein Klick, der Text markiert, nicht); `0`: Strg+Klick |
| `LinkUnderline` | `1` / `0` (Standard `0`) | Links unterstreichen |
| `LineBackground` | `1` / `0` (Standard `0`) | Logdateien: die ganze Zeile in der Farbe ihres Levels (ERROR, WARN, …) hinterlegen; auch im Kontextmenü unter *Anzeigeelemente* → *Zeilenhintergrund (Logs)* |
| `AlternateRows` | `1` / `0` (Standard `0`) | Jede zweite Zeile bekommt einen leichten Hintergrund (wie *Hintergrund 2* im Total Commander); auch im Kontextmenü unter *Anzeigeelemente* → *Jede zweite Zeile hinterlegt* |
| `FoldCount` | `1` / `0` (Standard `0`) | Zahl der ausgeblendeten Zeilen hinter den Punkten eines gefalteten Blocks anzeigen, z. B. `... (121 Zeilen)`; auch im Kontextmenü unter *Code falten* |
| `IndentGuides` | `1` / `0` (Standard `1`) | Senkrechte Linien an jedem Tabstopp der Einrückung; auch im Kontextmenü unter *Anzeigeelemente* → *Einrückungslinien* |
| `ColumnGuide` | `1` / `0` (Standard `0`) | Senkrechte Linie in der Spalte des Cursors; auch im Kontextmenü unter *Anzeigeelemente* → *Spaltenlinie am Cursor* |
| `RelativeNumbers` | `1` / `0` (Standard `0`) | Zeilennummern zeigen den Abstand zur Cursorzeile; die Cursorzeile zeigt ihre eigene Nummer; auch im Kontextmenü unter *Anzeigeelemente* → *Relative Zeilennummern* |
| `VimMode` | `1` / `0` (Standard `0`) | Vim-Tasten zur Navigation (Normal- und Visual-Modus, siehe oben); schaltet den Textcursor ein; auch im Kontextmenü unter *Anzeigeelemente* → *Vim-Modus (Navigation)* |
| `Occurrences` | `1` / `0` (Standard `1`) | Weitere Vorkommen des markierten Wortes tönen (ganze Wörter bei ganzem Wort, Wortteile bei Teilauswahl; nur sichtbare Zeilen); auch im Kontextmenü unter *Anzeigeelemente* → *Vorkommen markieren* |
| `Search` | `0` / `1` / `2` / `3` (Standard `0`) | `1` = Suchfeld in der Leiste (oben oder Statusleiste, siehe `Buttons`), `2` = nur eine Such-Schaltfläche, die das Feld ein- und ausblendet (Esc schließt es), `3` = Suchfeld als Overlay in der oberen rechten Ecke des Textes (Esc schließt es zuerst, erst ein zweites Esc schließt den Lister); auch im Kontextmenü unter *Anzeigeelemente* → *Suchfeld in der Leiste* |
| `SearchRegex` | `1` / `0` (Standard `0`) | Das Suchfeld sucht mit regulärem Ausdruck (ECMAScript-Syntax, zeilenweise); schaltet die Schaltfläche `.*` um |
| `SearchKey` | `Ctrl+Shift+F` (Standard), `F` für Strg+F, leer für keine | Tastenkombination, die ins Suchfeld springt; Strg+F bleibt standardmäßig bei Total Commander |
| `AutoTight` | `1` / `0` (Standard `1`) | Dateien mit einer Endung aus `TightExtensions` bekommen keinen zusätzlichen Zeilenabstand; auch im Kontextmenü unter *Zeilenabstand* → *Bei NFO/DIZ immer eng* |
| `TightExtensions` | Endungen (Standard `nfo diz ans`) | Dateitypen, die bei `AutoTight=1` mit engen Zeilen angezeigt werden; getrennt durch Leerzeichen, Kommas oder Semikolons |
| `WrapHomeEnd` | `1` / `0` (Standard `1`) | Bei Zeilenumbruch gehen Pos1 / Ende zum Anfang / Ende der angezeigten Zeile; `0`: der ganzen Zeile |
| `SmartHome` | `1` / `0` (Standard `1`) | Pos1 geht bei eingerückten Zeilen zuerst zum ersten Zeichen, ein zweiter Druck zum Zeilenanfang; `0`: immer zum Zeilenanfang |
| `CopyWord` | `0` (Standard) / `1` | `1`: Strg+C ohne Markierung markiert und kopiert das Wort am Textcursor, Strg+Umschalt+C (`CopyLine` in `[Keys]`) markiert und kopiert die ganze Zeile samt Zeilenumbruch |
| `ReloadKeepPosition` | `0` (Standard) / `1` | `1`: Neuladen derselben Datei (F2 im Lister) behält die Scroll-Position, statt an den Anfang zu springen |
| `NotFoundMessage` | `0` (Standard) / `1` | `1`: eine Suche ohne Treffer (F3) zeigt kurz „Nicht gefunden“ über dem Text, verschwindet von selbst |
| `CopyIndent` | `Space` (Standard) / `Tab` | Einrückung beim Kopieren aus der Ansicht *Formatiert anzeigen*: `Tab` macht aus jeder Tabulatorbreite führender Leerzeichen wieder einen Tab (beginnt die Auswahl mitten in einer Zeile, bleibt deren erste Zeile unverändert) |
| `ExcludeExtensions` | leer (Standard) oder Endungen, z. B. `ts mts` | Dateitypen, die Synta ablehnt, sodass der Total Commander den nächsten Betrachter nimmt; getrennt durch Leerzeichen, Kommas oder Semikolons |
| `PrintLineNumbers` | `1` / `0` (Standard `1`) | Zeilennummern im Ausdruck |
| `DetectEncoding` | `1` / `0` (Standard `1`) | Codepage von Dateien erraten, die nicht UTF-8 sind; `0` nimmt immer `DefaultCodepage` |
| `DefaultCodepage` | Codepage-Nummer, z. B. `437`, `1251` (Standard `0` = Windows-Codepage) | Codepage für Dateien, die nicht UTF-8 sind und bei denen die Erkennung nichts Besseres findet |
| Abschnitt `[Codepages]` | Zeilen wie `437=nfo diz asc ans bbs` oder `1251=log` | Codepage pro Dateityp (Endungen durch Leerzeichen, Komma oder Semikolon getrennt) für Dateien, die nicht UTF-8 sind und bei denen die Erkennung nichts Besseres findet – auch bei `DetectEncoding=0`; hat Vorrang vor `DefaultCodepage` (und dem eingebauten CP437 für NFO/DIZ/ASC/ANS) |

## Sprachen

Synta gibt es auf Englisch, Deutsch, Spanisch, Französisch, Russisch, Ukrainisch, Chinesisch (vereinfacht und traditionell), Hindi, Portugiesisch und Persisch. Es folgt der Windows-Anzeigesprache; eine andere Sprache wählst du über das Rechtsklick-Menü (*Sprache der Oberfläche*) oder mit `Language=<Name oder Kürzel>` in der `Synta.ini` (zum Beispiel `Persian` oder `fa`; `auto` folgt Windows, `tc` der Sprache von Total Commander – auch als Eintrag *Wie Total Commander*).

Die Texte stehen in einfachen `.lng`-Dateien im Ordner `Languages`. Für eine neue Sprache kopierst du `Languages\Template.lng`, übersetzt die rechten Seiten und speicherst sie unter einem neuen Namen – sie erscheint dann in der Sprachliste.

Korrekturen und neue Übersetzungen von Muttersprachlern sind sehr willkommen – schick sie bitte als [Issue](https://github.com/naderi/tc-synta/issues) in diesem Repository.

## Lizenz

Freeware – frei nutzbar, aber **nicht zum Verkauf**. Siehe [LICENSE](LICENSE). Farbpalette Ayu von dempfi (MIT-Lizenz).

## Unterstützung

Wenn Synta dir Zeit spart, kannst du die Entwicklung auf Ko‑fi unterstützen. ☕

<a href='https://ko-fi.com/N7N123QIX0' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

---

© 2026 [Ali Naderi](https://github.com/naderi) · [digitalent.dev](https://digitalent.dev/de/)
