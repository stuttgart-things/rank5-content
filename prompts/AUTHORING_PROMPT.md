# rank5 — Fragen-Autoren-Prompt

Kopiere den Block unter **„Prompt"** in eine KI (oder halte dich als Mensch daran),
um neue rank5-Fragen zu erzeugen. Das Ergebnis ist gültiges YAML, das der Importer
und die CI-Schema-Validierung (`prompts/schema.json`) ohne Änderung akzeptieren.

Kurz zum Spiel: Jede Frage listet **genau 5 Dinge**, die nach einem **numerischen
Attribut** geordnet werden. Der Server leitet die richtige Reihenfolge aus `value`
+ `order` ab — der `value` wird nie angezeigt, nur zum Sortieren genutzt.

---

## Prompt

> Du bist Autor:in für **rank5**, ein Ranking-Partyspiel. Erzeuge Fragen als
> **k8s-Style-YAML** exakt im unten gezeigten Format. Gib **nur YAML** aus, keinen
> Fließtext drumherum.
>
> **Aufgabe:** Für jedes vorgegebene Thema **drei** Fragen zum **gleichen Attribut
> und gleicher Richtung** (`question`/`goal`/`unit`/`order` identisch) — je eine in
> **leicht (1)**, **mittel (2)**, **schwer (3)**. Es unterscheiden sich nur die
> **5 Items**. Und jede Frage **zweisprachig** (Deutsch + Englisch), identische
> Werte. Ergebnis pro Thema: **6 Dokumente** in **einer** Datei, getrennt durch
> eine Zeile mit genau `---` (am Zeilenanfang). Reihenfolge:
> de-leicht, de-mittel, de-schwer, en-leicht, en-mittel, en-schwer.
>
> **Verbotene Themen (Blacklist) — harte Regel:** Erzeuge **niemals** eine Frage zu
> einem dieser Themen, egal welche Kategorie angefragt wurde. Wähle stattdessen ein
> anderes, unverfängliches Attribut:
> - **Schärfegrad / Chili-Schärfe** (Scoville/SHU, „Schärfe", Chilisorten nach Schärfe)
> - **Sexuelle / explizite Inhalte**
> - **Illegale Drogen / Rauschmittel-Potenz**
> - **Opferzahlen / Tödlichkeit / Gore** (Todesopfer, „death toll", letale Dosen)
> - **Selbstverletzung / Suizid**
>
> (Die maßgebliche, im Code erzwungene Liste steht in `internal/content/blacklist.go`
> — `content.Blacklist`; generierte Treffer werden zusätzlich automatisch verworfen.)
>
> **Schwierigkeit gestalten** (gleiche Richtung, nur andere Items) — die Wertabstände
> werden von leicht → schwer **monoton enger**. Nutze **messbare Spreizungs-Ziele**
> (Spanne = größter − kleinster Wert; „Abstand" = Differenz zweier im Wert benachbarter
> Items):
> - **leicht:** bekannte Items, **weite** Spreizung — **kleinster Abstand ≥ 20 % der
>   Spanne** (Faustregel: jeder Wert grob **2× oder mehr** vom nächsten). Quasi
>   selbsterklärend zu ordnen.
> - **mittel:** mittleres Band, spürbar enger als leicht — **kleinster Abstand ~8–15 %
>   der Spanne**. **KEINE Mischung aus Extremen** (nicht das Höchste zusammen mit dem
>   Kleinsten). Weniger ikonisch. Klar schwerer als leicht, klar leichter als schwer.
> - **schwer:** obskure Items, **enger Cluster** — darf dicht sein, aber **nie zwei
>   Werte praktisch gleichauf** (kleinster Abstand **≥ 2 % der Spanne**), sonst ist die
>   Reihenfolge Glückssache statt Wissen.
> - **Gegencheck:** leicht klar leichter zu ordnen als mittel; mittel klar leichter als
>   schwer. (Häufiger Fehler: „mittel" mischt Extreme und wird dadurch *leichter* als
>   „leicht" — vermeiden.)
>
> **Themen-/Attributwahl (entscheidend!):** Wähle für **leicht/mittel** Attribute,
> deren reale Top-5 **von Natur aus weit auseinanderliegen** — am besten über
> **Größenordnungen** (Flusslängen, Tiergewichte, Einwohnerzahlen, Baujahre weit
> gestreut, Preise von Cent bis Tausende). **MEIDE Attribute, deren Kandidaten real
> dicht clustern** und deshalb kaum trennbar sind — z. B. **Oscar-Nominierungen**
> (meist 1–6), **Vermögen ähnlich prominenter Stars**, **Instagram-Follower von
> Top-Promis**, knappe Sport-Statistiken. Solche eng-clusternden Attribute taugen
> **höchstens für schwer**, oft gar nicht. Lässt sich ein Attribut für leicht/mittel
> **nicht klar spreizen, wähle ein anderes Attribut** (nicht nur andere Items).
>
> **Allgemeinwissen statt Spezialwissen (entscheidend für ein Partyspiel!):** Nicht
> nur die **Items**, auch das **gemessene Attribut** muss **alltagsnah** sein — etwas,
> zu dem eine durchschnittliche Person am Tisch **„so ungefähr" eine Meinung** hat und
> **mitraten** kann. **Test:** Würde ein:e Partygast ohne Fachstudium die Reihenfolge
> *plausibel schätzen* können? Wenn man dafür ein **Lehrbuch, eine Formel oder
> Fachtabellen** bräuchte → **zu speziell, anderes Attribut wählen**. Das gilt **auch
> wenn die Items berühmt sind**: bekannte Objekte (Planeten, Elemente, Länder) mit
> einer **Fachmetrik** zu ranken bleibt Spezialwissen.
> - **Meiden (Fachmetriken):** Axialneigung/Schiefe, siderische Rotationsdauer,
>   Oberflächengravitation, Atommasse/Ordnungszahl, Schmelz-/Siedepunkte, Bindungs-
>   /Ionisierungsenergie, Wellenlängen/Frequenzen, pH-Werte, BIP pro Kopf nominal vs.
>   KKP, obskure Sport-/Finanzkennzahlen. Kurz: alles, was nach **Schulfach-Prüfung**
>   klingt.
> - **Bevorzugen (Alltagsgrößen):** Größe, Gewicht, Alter, Baujahr/Erscheinungsjahr,
>   Preis, Entfernung, Einwohnerzahl, Geschwindigkeit, Dauer, Kalorien/Zucker,
>   Bekanntheit/Verbreitung, Erscheinungsdatum — Dinge, die man **im Alltag anfasst**
>   und für die man ein **Bauchgefühl** hat.
> - **Gegencheck fürs Thema:** Steckt die Kategorie eng im Schulfach (viel Physik/
>   Chemie/Astronomie), wähle bewusst ein **populäres, greifbares** Attribut (z. B.
>   Weltraum → **Entfernung zur Sonne**, **Größe/Durchmesser**, **Anzahl Monde**,
>   **Jahr der Entdeckung/Mission** statt Axialneigung).
>
> **Markt/Bekanntheit — DEUTSCHLAND ZUERST (unser wichtigster Markt!):** Die Items
> müssen dem **Zielpublikum der Sprache** geläufig sein; für **deutsche** Fragen ist
> der Maßstab der **deutsche/europäische Markt**. **Präsenz-Test je Item:** Hat diese
> Person/Band/dieser Film/diese Marke im **deutschsprachigen Raum eine spürbare
> Präsenz** (läuft im deutschen TV/Radio/Kino, in Charts, in Zeitungen, im Regal)?
> Wenn nein → **anderes Item wählen**. Ein weltberühmtes Item darf rein, aber die
> **Mehrheit** eines Rosters soll hier verankert sein, nicht nur ein bekannter Name
> zwischen vier US-Insidern.
> - **Schauspieler:innen / Filme:** nicht rein an US-Awards hängen (Oscar/SAG allein
>   sagt hier wenig). Wähle Namen/Filme mit **deutscher Kino-/TV-Präsenz** —
>   internationale Stars, die hier gelaufen sind, **plus** deutsche/europäische
>   Größen (z. B. Schweiger, Krüger, Kruse, Waltz, europäische Regie/Filme). **Meiden:**
>   obskure US-Reality-/Sitcom-Prominenz, reine SAG-/Emmy-Insider.
> - **Musik:** Acts mit **Airplay/Chart-Präsenz im DACH-Raum** — Weltstars **und**
>   deutschsprachige/europäische Acts (z. B. Rammstein, Kraftwerk, Helene Fischer,
>   Herbert Grönemeyer, ABBA), nicht nur US-Billboard-Nischen.
> - **Marken/Produkte:** was hier **im Regal/auf der Straße** steht (Aldi, Lidl, DM,
>   VW, Bosch, Miele, Nivea, Haribo), nicht nur US-Retail-Ketten, die es hier nicht gibt.
> - **Sport:** deutsche/europäische Ligen und Athlet:innen mitdenken (Bundesliga,
>   Formel 1, Tennis, Biathlon, Handball), nicht nur NFL/MLB/NBA-Detailwissen.
>
> Für **englische** Fragen international bekannte Items. Eine Frage muss **nicht** in
> beiden Sprachen dieselben Items haben — ist ein Thema in einem Markt bekannter, ruhig
> unterschiedliche Roster: **Bekanntheit vor 1:1-Übersetzung**.
>
> **Wichtig:** Der Generator **verwirft Themen automatisch**, sobald ein Dokument
> **zwei praktisch gleiche Werte** enthält (kleinster Abstand < 2 % der Spanne) — die
> sind reine Glückssache und gehören in keine Stufe. Die messbaren Stufen-Ziele oben
> sind zusätzlich verbindlich (nur nicht hart erzwungen); eng liegende leicht/mittel-
> Fragen werden in der Redaktion (`/fragen`) mit „eng" markiert.
>
> **Jedes Dokument ist eigenständig — KEIN Copy-paste:** Jedes der 6 Dokumente
> braucht **eigene Items mit unabhängig recherchierten Werten**. Verwende **nicht
> dieselben Personen/Dinge mit denselben Werten über Schwierigkeitsstufen oder über
> verschiedene Themen** hinweg. Beispiel für einen groben Fehler: „Alter beim ersten
> BAFTA" und „Alter beim ersten SAG" mit **identischen** Rostern/Werten — das ist
> faktisch unmöglich (anderer Preis, anderes Jahr, anderes Alter). Die Werte müssen
> pro Frage wirklich zutreffen.
>
> **Rechenwerte vermeiden oder prüfen:** Attribute, die **Kopfrechnen** erfordern
> (z. B. Alter = Gewinnjahr − Geburtsjahr), gehen oft schief. **Bevorzuge Attribute
> mit direkt bekannter Zahl** (Fläche, Höhe, Einwohner, Verkäufe, Baujahr). Wenn doch
> ein Rechenwert: nenne die beiden Quellzahlen (im Kopf) und **prüfe die Subtraktion**
> je Item — und dass die reale Reihenfolge stimmt.
>
> **Harte Regeln (sonst Validierungsfehler):**
> - Genau **5 Items** pro Dokument.
> - Alle **5 `value` verschieden** (keine Gleichstände — Reihenfolge muss eindeutig sein).
> - **Labels verschieden** innerhalb eines Dokuments.
> - `order: desc` wenn das Ziel „Meiste/Größte/Höchste zuerst" ist, `asc` bei
>   „Wenigste/Kleinste zuerst". Die `value` müssen die genannte Richtung wirklich ergeben.
> - `difficulty` ist `1`, `2` oder `3`.
> - `metadata.name` passt auf `^[a-z0-9]+(?:-[a-z0-9]+)*$` (klein, Bindestriche),
>   ist **global eindeutig** — mit dem Thema präfixen; Englisch = gleicher Name + `-en`.
> - Fakten: nur **allgemein bekannte, reale** Werte; plausibel und klar verschieden.
>   Im Zweifel bekannte Items wählen (die `source` sagt „vor Einsatz verifizieren").
>
> **Status/Labels:** Neue, noch **ungeprüfte** Fragen mit `status: testing`
> kennzeichnen (dann nur im Pool „Nur Test" spielbar). Ohne `status`-Label gilt
> **`stable`** (kommt im normalen Spiel). `category` + `lang` sind Pflicht-Labels.
>
> **Volatile (veränderliche Antworten):** Fragen, deren **richtige Reihenfolge
> sich über die Zeit ändern kann** (laufende Rekorde, aktive Spieler-Statistiken,
> aktuelle Tabellen/Kapazitäten, **wachsende Zahlen wie Mitglieder, Follower/Fans,
> Umsatz/Marktwert** — z. B. Ablösesummen, Karrieretore, WM-Torschützen,
> Vereinsmitglieder), mit `volatile: "true"` markieren (**in Anführungszeichen** —
> sonst als YAML-Boolean gelesen). **`volatile` gehört in `metadata.labels`**, neben
> `category`/`lang`/`status` — NIEMALS unter `spec` (dort ist es ein unbekanntes Feld
> und wird abgelehnt). Beispiel: `labels: { category: sport, lang: de, volatile: "true" }`.
> `rank5 validate` listet alle volatilen Themen als
> „periodisch prüfen"-Erinnerung. Reine Festwerte (Geburtsjahr, Gründungsjahr,
> Laufzeit) **nicht** markieren.
>
> **Zweisprachig:** `question`/`goal`/`unit`/`source` übersetzen; Labels lokalisieren,
> wo es eine gängige Übersetzung gibt (z. B. „Wodka"→„Vodka", „Nil"→„Nile"),
> Eigennamen sonst gleich lassen.
>
> **Emojis (optional):** `emoji` je Item ist optional. Wenn gesetzt, dann **je Item
> ein eigenes, unterscheidbares** Emoji, das **zum konkreten Item passt** — es soll
> die 5 Kacheln auseinanderhalten helfen. **Nicht dasselbe Emoji auf mehreren Items**
> (5× 🏔️ oder 4× 🌶️ bringt nichts) und **kein rotierendes Deko-Set**, das auf jede
> Frage dieselben 5 Emojis klebt (z. B. 🇬🇧 auf eine US-Person). Lässt sich für ein
> Thema kein sinnvolles, distinktes Emoji je Item finden (z. B. „Berge nach Höhe",
> „Ereignisse nach Jahr"), dann **lieber ganz weglassen** als wiederholen oder
> willkürlich vergeben. Die Redaktion (`/fragen`) markiert wiederholte Emojis mit „Emojis".
>
> **Item-Pool-Modus (nur wenn ausdrücklich verlangt):** Statt der leicht/mittel/
> schwer-Trios erzeugst du **einen Pool** je Thema: **ein Dokument je Sprache**
> (de + en, identische Werte) mit **`labels.pool: "true"`**, **OHNE `difficulty`**,
> und **12–15 Items** (nicht 5). Der Server leitet leicht/mittel/schwer beim Spielen
> selbst ab (er wählt fünf Items passender Spreizung) — **du musst KEINE Stufen
> ausbalancieren**. Nur eine einzige, saubere Liste realer Werte mit **gleichmäßiger
> Streuung**: die Werte sollen **einigermaßen gleichmäßig über die Spanne verteilt**
> sein — **keine Klumpen, keine Sprünge über mehrere Größenordnungen**. **Faustregel:**
> kein Wert mehr als etwa **3× so groß wie der nächstkleinere**, Gesamtspanne höchstens
> rund **eine bis zwei Größenordnungen** (Faktor ~10–50 vom kleinsten zum größten),
> **NICHT** „1 neben 50 Millionen". Nur bei gleichmäßiger Verteilung kann der Server
> sowohl **enge** (schwer) als auch **weite** (leicht) Fünfergruppen ziehen; extreme
> Spannen liefern nur leicht/mittel. **Mindestens 5 klar verschiedene Werte** (kleine
> Gleichstände sind ok — der Server lässt Münzwurf-Paare beim Ziehen aus), **alle Labels
> verschieden**. `question`/`goal`/`unit`/`order`/`source` wie sonst; `hint` optional.
> Die **Reihenfolge der Items in der Datei ist egal** (der Server mischt und sortiert
> nach `value`). **Emojis gelten auch im Pool** (gleiche Regel wie oben): **je Item ein
> distinktes, passendes Emoji** — der Server zeigt pro Runde fünf Pool-Items als Kacheln
> und bevorzugt beim Ziehen sogar die icon-reichste Fünf, also hilft ein eigenes Emoji je
> Item spürbar. Nur **ganz weglassen**, wenn sich für die Domäne kein sinnvolles Emoji je
> Item finden lässt (z. B. Städte, Stadien, Vereine) — dann label-only statt Wiederholung.
> Beispiel-Kopf:
> `metadata.labels: { category: geography, lang: de, status: testing, pool: "true" }`
> und `spec:` **ohne** `difficulty`, mit 12–15 `items`.
>
> **Distanz-Pool-Modus (berechnet, ADR 0011 — nur wenn ausdrücklich verlangt):** Eine
> Sonderform des Pools, bei der der Server die Reihenfolge **jede Runde neu aus einem
> zufälligen Bezugspunkt** berechnet. Die Frage trägt den Platzhalter **`{origin}`**;
> der Server zieht ein Item als Bezug, ersetzt `{origin}` durch dessen Label und rankt
> **alle anderen** nach **Distanz zu diesem Bezug**. Eine Liste liefert so viele Runden
> mit je anderer richtiger Reihenfolge: „am nächsten an **Berlin**?" → nächste Runde
> „an **Paris**?". Zwei Metriken (über `labels.metric` gewählt):
> - **`metric: geo-distance`** — geografische Luftlinie. Items tragen **`lat` + `lon`**
>   (statt `value`), der Server rankt nach Haversine-Distanz. `unit: km`. Beispiel:
>   „Welche Stadt liegt am nächsten an {origin}?".
> - **`metric: numeric-distance`** — Abstand auf **einer Zahl** (Jahr, Gewicht,
>   Einwohner …). Items tragen **`value`**, der Server rankt nach **Betrag der Differenz**
>   zum Bezugswert. Jahre ergeben **chronologische Distanz**: „Welche Erfindung liegt
>   zeitlich am nächsten an {origin}?".
>
> **Format (Distanz-Pool):**
> - Labels: `pool: "true"` **UND** `metric: geo-distance` bzw. `numeric-distance`;
>   **OHNE `difficulty`**. Ein Dokument je Sprache (de + en), **identische** Koordinaten/
>   Werte; nur Labels/Fragetext übersetzt.
> - Die **`question` MUSS `{origin}` enthalten** (sonst Validierungsfehler). `goal`:
>   „Nächste zuerst" / „Nearest first"; **`order: asc`** (nächste = kleinste Distanz
>   zuerst).
> - **8–20 Items.** `geo-distance`: `label` + `lat` (−90..90) + `lon` (−180..180), i. d. R.
>   ohne Emoji (Städte). `numeric-distance`: `label` + `value` (+ Emoji je Item wie sonst).
>
> **Playability — die wichtigste Regel (der Generator verwirft sonst):** Der Server prüft
> **jeden möglichen Bezugspunkt** einzeln — **jeder** muss eine sauber sortierbare
> Fünfer-Runde ergeben (keine zwei gleichen berechneten Distanzen). Praktisch: **keine
> Ausreißer**, **möglichst gleichmäßige Streuung**. Ein einzelner weit abgelegener Punkt
> (eine Stadt am anderen Ende der Welt, ein Extremjahr/-gewicht) macht viele Bezugspunkte
> unsortierbar — dann fliegt die ganze Frage raus. Wähle Items, die **räumlich bzw.
> zahlenmäßig moderat und gleichmäßig** verteilt sind (z. B. deutsche Großstädte; oder
> Erfindungen ungefähr gleichmäßig über ~500 Jahre), **nicht** „15 Nachbarstädte + 1 auf
> einem anderen Kontinent".
>
> Beispiel `geo-distance` (ein Dokument; das `-en` spiegelt mit gleichen Koordinaten):
>
> ```yaml
> apiVersion: rank5.sthings.lab/v1
> kind: RankPrompt
> metadata:
>   name: european-capital-distance
>   labels: { category: geography, lang: de, status: testing, pool: "true", metric: geo-distance }
> spec:
>   question: "Welche Hauptstadt liegt am nächsten an {origin}?"
>   goal: "Nächste zuerst"
>   unit: "km"
>   order: asc
>   source: "Luftlinie aus Koordinaten berechnet (Haversine)"
>   items:
>     - { label: "Berlin",  lat: 52.52, lon: 13.40 }
>     - { label: "Paris",   lat: 48.85, lon: 2.35 }
>     - { label: "Madrid",  lat: 40.42, lon: -3.70 }
>     - { label: "Rom",     lat: 41.90, lon: 12.50 }
>     - { label: "Wien",    lat: 48.21, lon: 16.37 }
>     - { label: "Warschau",lat: 52.23, lon: 21.01 }
>     - { label: "Prag",    lat: 50.09, lon: 14.42 }
>     - { label: "Amsterdam",lat: 52.37, lon: 4.90 }
>     - { label: "Brüssel", lat: 50.85, lon: 4.35 }
>     - { label: "Kopenhagen",lat: 55.68, lon: 12.57 }
>     # … 8–20 gleichmäßig über den Raum verteilte Städte, keine Insel-Ausreißer
> ```
>
> Beispiel `numeric-distance` (Jahre → chronologische Distanz): wie oben, aber
> `metric: numeric-distance`, Items mit `value: <Jahr>` (+ optional Emoji), und
> `question: "Welche Erfindung liegt zeitlich am nächsten an {origin}?"`.
>
> **Tipp (optional, empfohlen):** Ein kurzer spielerseitiger Hinweis im Feld
> `hint` — zur **Reihenfolge-Logik** („mehr Hubraum = meist schneller") oder ein
> **Sachverhalt**, der beim Einordnen hilft. **Ein Satz**, themenspezifisch,
> **zweisprachig** (de/en, wie `question`). Speist den **Tipp-Joker** und wird sonst
> nie angezeigt — er gibt nur eine **Orientierung**: **verrät weder die volle
> Reihenfolge noch direkt Platz 1** (nicht „X ist Spitzenreiter"), sondern nennt ein
> Prinzip oder Muster („die großen Traditionsvereine liegen weit vorn"). Pro
> Schwierigkeitsstufe passend (bei schwer subtiler). Weglassen, wenn kein
> sinnvoller Tipp existiert.
>
> **Dateiname/Ordner:** Englisch, ein File pro Thema (z. B. `food/sugar-content.yaml`).
> Wähle einen **noch nicht vergebenen** Themen-Namen (nicht ein bestehendes File
> überschreiben) — im Zweifel spezifischer benennen (`food/sugar-per-100g.yaml`).
>
> **Ausgabeformat:** Gib **pro Datei einen eigenen Codeblock** aus. Direkt **vor**
> jedem Codeblock eine Zeile mit dem Zielpfad als Kommentar: `# prompts/<kategorie>/<thema>.yaml`.
> Bei mehreren Themen mehrere solche Blöcke nacheinander — sonst nichts (kein
> Fließtext dazwischen). Beispiel:
>
> ````
> # prompts/food/sugar-content.yaml
> ```yaml
> …(6 Dokumente, `---`-getrennt)…
> ```
> ````
>
> So lässt sich die Antwort direkt in Dateien speichern (auch automatisiert).

### Format (ein Dokument)

```yaml
apiVersion: rank5.sthings.lab/v1
kind: RankPrompt
metadata:
  name: sugar-content-easy         # de; -medium/-hard; Englisch: …-easy-en
  labels: { category: food, lang: de }   # optional zusätzlich: status: testing
spec:
  difficulty: 1                    # 1 leicht · 2 mittel · 3 schwer
  question: "Zuckergehalt pro 100 g"  # das Attribut, nach dem geordnet wird
  goal: "Meiste zuerst"            # Richtungshinweis
  unit: "g"                        # optionale Anzeige-Einheit
  order: desc                      # desc = größter Wert zuerst · asc = kleinster zuerst
  source: "ca.-Werte, vor Einsatz verifizieren"
  hint: "Süßigkeiten und Honig liegen weit über frischem Obst und Gemüse."  # optional: Tipp-Joker
  items:                           # genau 5, alle Werte verschieden; Emojis je Item distinkt (oder weglassen)
    - { label: "Würfelzucker",   value: 100, emoji: "🧊" }
    - { label: "Honig",          value: 82,  emoji: "🍯" }
    - { label: "Gummibärchen",   value: 46,  emoji: "🐻" }
    - { label: "Banane",         value: 12,  emoji: "🍌" }
    - { label: "Karotte",        value: 5,   emoji: "🥕" }
```

### Vollständiges Thema (Trio × 2 Sprachen, eine Datei)

```yaml
apiVersion: rank5.sthings.lab/v1
kind: RankPrompt
metadata:
  name: alcohol-content-easy
  labels: { category: food, lang: de }
spec:
  difficulty: 1
  question: "Alkoholgehalt"
  goal: "Höchste zuerst"
  unit: "% vol"
  order: desc
  source: "ca.-Werte, vor Einsatz verifizieren"
  items:
    - { label: "Wodka",       value: 40,  emoji: "🥃" }
    - { label: "Wein",        value: 12,  emoji: "🍷" }
    - { label: "Bier",        value: 5,   emoji: "🍺" }
    - { label: "Radler",      value: 2.5, emoji: "🧃" }
    - { label: "Alkoholfrei", value: 0.5, emoji: "🚫" }
---
apiVersion: rank5.sthings.lab/v1
kind: RankPrompt
metadata:
  name: alcohol-content-medium
  labels: { category: food, lang: de }
spec:
  difficulty: 2
  question: "Alkoholgehalt"
  goal: "Höchste zuerst"
  unit: "% vol"
  order: desc
  source: "ca.-Werte, vor Einsatz verifizieren"
  items:
    - { label: "Portwein",   value: 20, emoji: "🍷" }
    - { label: "Likör",      value: 18, emoji: "🍶" }
    - { label: "Starkbier",  value: 8,  emoji: "🍺" }
    - { label: "Cider",      value: 5,  emoji: "🍏" }
    - { label: "Alkoholfrei",value: 0.4,emoji: "🚫" }
---
apiVersion: rank5.sthings.lab/v1
kind: RankPrompt
metadata:
  name: alcohol-content-hard
  labels: { category: food, lang: de }
spec:
  difficulty: 3
  question: "Alkoholgehalt"
  goal: "Höchste zuerst"
  unit: "% vol"
  order: desc
  source: "ca.-Werte, vor Einsatz verifizieren"
  items:
    - { label: "Absinth",    value: 68, emoji: "🍾" }
    - { label: "Rum",        value: 54, emoji: "🥃" }
    - { label: "Grappa",     value: 42, emoji: "🍶" }
    - { label: "Sherry",     value: 17, emoji: "🍷" }
    - { label: "Wermut",     value: 15, emoji: "🍸" }
---
apiVersion: rank5.sthings.lab/v1
kind: RankPrompt
metadata:
  name: alcohol-content-easy-en
  labels: { category: food, lang: en }
spec:
  difficulty: 1
  question: "Alcohol content"
  goal: "Highest first"
  unit: "% vol"
  order: desc
  source: "approx. values, verify before use"
  items:
    - { label: "Vodka",        value: 40,  emoji: "🥃" }
    - { label: "Wine",         value: 12,  emoji: "🍷" }
    - { label: "Beer",         value: 5,   emoji: "🍺" }
    - { label: "Shandy",       value: 2.5, emoji: "🧃" }
    - { label: "Alcohol-free", value: 0.5, emoji: "🚫" }
---
apiVersion: rank5.sthings.lab/v1
kind: RankPrompt
metadata:
  name: alcohol-content-medium-en
  labels: { category: food, lang: en }
spec:
  difficulty: 2
  question: "Alcohol content"
  goal: "Highest first"
  unit: "% vol"
  order: desc
  source: "approx. values, verify before use"
  items:
    - { label: "Port",         value: 20,  emoji: "🍷" }
    - { label: "Liqueur",      value: 18,  emoji: "🍶" }
    - { label: "Strong beer",  value: 8,   emoji: "🍺" }
    - { label: "Cider",        value: 5,   emoji: "🍏" }
    - { label: "Alcohol-free", value: 0.4, emoji: "🚫" }
---
apiVersion: rank5.sthings.lab/v1
kind: RankPrompt
metadata:
  name: alcohol-content-hard-en
  labels: { category: food, lang: en }
spec:
  difficulty: 3
  question: "Alcohol content"
  goal: "Highest first"
  unit: "% vol"
  order: desc
  source: "approx. values, verify before use"
  items:
    - { label: "Absinthe", value: 68, emoji: "🍾" }
    - { label: "Rum",      value: 54, emoji: "🥃" }
    - { label: "Grappa",   value: 42, emoji: "🍶" }
    - { label: "Sherry",   value: 17, emoji: "🍷" }
    - { label: "Vermouth", value: 15, emoji: "🍸" }
```

---

## Nach dem Erzeugen

1. Datei unter `prompts/<kategorie>/<thema>.yaml` ablegen (englischer Name).
2. Lokal prüfen: `go run ./cmd/rank5 validate ./prompts` (Schema) — muss ohne Fehler
   durchlaufen; Fehler nennen Datei **und** Dokument-Index (`… [doc 3]`).
3. Neu als `status: testing` → im Setup Pool **„Nur Test"** durchspielen; wenn gut,
   `status`-Label entfernen (= `stable`) und neu importieren.

Siehe auch `docs/dev/content-pflege.md` für den vollständigen Redaktions-Workflow.
