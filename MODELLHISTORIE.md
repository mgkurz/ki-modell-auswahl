# Modellhistorie AIS.chat

Welche Sprachmodelle AIS.chat anbietet, ändert sich. Diese Datei hält fest, welchen
Stand die Übung jeweils abgebildet hat, damit Änderungen nachvollziehbar bleiben und
eine Aktualisierung nicht bei null anfängt.

Quelle ist immer die Modellauswahl in AIS.chat selbst (`app.ais-chat.schule`,
Aufklappmenü „Aktuelles Sprachmodell"). Die Beschreibungen sind wortgleich übernommen.
Geprüft wird alle zwei Monate, siehe Abschnitt „Hinweise zur Pflege" in der `README.md`.

Ein Hinweis zur Erfassung: AIS.chat zeigt die Beschreibung des gerade aktiven Modells
in der Liste nicht an. Für eine vollständige Aufnahme braucht es deshalb zwei
Screenshots mit unterschiedlich aktivem Modell.

---

## Dezember 2026 (aktuell), erfasst am 16.12.2026

Acht Modelle.

| Modell | Beschreibung in AIS.chat | Kennzeichnung |
|---|---|---|
| Claude Sonnet 5.5 | Starkes LLM mit gutem Sprachverständnis. | NEU |
| Gemini 3.5 Flash Lite | schneller kosteneffizienter Allrounder | NEU |
| Claude Sonnet 4.6 | Schnelles, präzises LLM mit gutem Sprachverständnis. | |
| Gemini 3.1 Lite | Performantes Modell für alltägliche Aufgaben | |
| GPT-5.5 | Teures, leistungsfähiges Modell für komplexe Aufgaben | |
| GPT-5.6-luna | kosteneffizienter Allrounder | |
| GPT-5 nano | Sehr schnell und günstig | 🌱 |
| Llama-3.3-70B | Ein leistungsstarkes, aktuelles Modell von Meta. | |

**Reasoning und Kosten** laut Übersicht „KI-Modelle" in AIS.chat (neu, erfasst am 16.12.2026)

| Modell | Reasoning | Kosten |
|---|---|---|
| Claude Sonnet 5.5 | Mittel | 8.5x |
| Gemini 3.5 Flash Lite | ohne | 1.2x |
| Claude Sonnet 4.6 | ohne | 13.4x |
| Gemini 3.1 Lite | ohne | 1.2x |
| GPT-5.5 | Mittel | 25.9x |
| GPT-5.6-luna | Niedrig | 1x |
| GPT-5 nano | Minimal | 0.3x |
| Llama-3.3-70B | ohne | 2x |

GPT-5.6-luna ist dort als „Standard" markiert. Worauf sich der Kostenfaktor bezieht, ist
nicht belegt, festgehalten ist nur, dass das Standardmodell bei 1x steht.

**Änderungen gegenüber dem 14.09.2026**

- Weggefallen: **Mistral Nemo Instruct**, **Llama-3.1-8B**. Damit ist Mistral als Anbieter
  nicht mehr vertreten, als einziges Open-Source-Modell bleibt Llama-3.3-70B.
- Neu: **Gemini 3.5 Flash Lite**, **Claude Sonnet 5.5**, beide mit NEU-Badge.
- GPT-5.6-luna trägt kein NEU-Badge mehr.
- Beschreibungen der sechs verbliebenen Modelle: unverändert.
- AIS.chat zeigt neu eine Übersicht „KI-Modelle" mit Reasoning-Stufe und Kostenfaktor je Modell.

**Folgen für die Empfehlungen**

- „Dialog & Kreatives Schreiben": Claude Sonnet 5.5 ersetzt Claude Sonnet 4.6 (Kosten 8.5x
  gegen 13.4x, laut Beschreibung das stärkere Modell, dazu Reasoning). Es bleiben Claude
  Sonnet 5.5, GPT-5.5 und Llama-3.3-70B.
- „Schnell & Sparsam" verliert Llama-3.1-8B und Mistral Nemo Instruct, Gemini 3.5 Flash
  Lite kommt hinzu. Es bleiben GPT-5 nano, GPT-5.6-luna, Gemini 3.5 Flash Lite und
  Gemini 3.1 Lite, die vier günstigsten Modelle (0.3x bis 1.2x).
- „Sprachen & Übersetzen" verliert Mistral Nemo Instruct, Claude Sonnet 5.5 ersetzt
  Claude Sonnet 4.6. Es bleiben Claude Sonnet 5.5 und GPT-5.5.
- „Mathematik & Logik" folgt jetzt der Reasoning-Spalte der Übersicht statt der FAQ:
  GPT-5.5, Claude Sonnet 5.5 und GPT-5.6-luna (Reasoning ab Stufe Niedrig). Gemini 3.1
  Lite fällt heraus, GPT-5 nano (Minimal) bleibt draußen, weil das Szenario umfangreiche
  Aufgaben meint. Die AIS.chat-FAQ (abgerufen am 16.12.2026) nennt abweichend: „Ja,
  AIS.chat bietet mit Gemini 3.1. Lite, GPT- 5.5. und GPT-5.6.-luna drei
  Reasoning-Modelle an." Sie führt Gemini 3.1 Lite als Reasoning-Modell, die App zeigt es
  ohne Reasoning, und Claude Sonnet 5.5 fehlt in der FAQ, die App zeigt Stufe Mittel. Wo
  beide sich widersprechen, gilt die App, weil sie den Betrieb zeigt. Die im September
  offene Frage zu luna ist geklärt, FAQ und App führen es mit Reasoning.
- „Allround-Einsatz" verliert Claude Sonnet 4.6, Gemini 3.5 Flash Lite kommt hinzu. Es
  bleiben GPT-5.6-luna, Gemini 3.5 Flash Lite, Gemini 3.1 Lite und Llama-3.3-70B, alle bis
  2x. Claude Sonnet 5.5 (8.5x) und GPT-5.5 (25.9x) bleiben den anspruchsvollen Aufgaben
  vorbehalten.
- Claude Sonnet 4.6 steht damit in keinem Szenario mehr, bleibt aber in der Modellliste.

---

## Mitte September 2026, erfasst am 14.09.2026

Acht Modelle.

| Modell | Beschreibung in AIS.chat | Kennzeichnung |
|---|---|---|
| GPT-5.6-luna | kosteneffizienter Allrounder | NEU |
| Claude Sonnet 4.6 | Schnelles, präzises LLM mit gutem Sprachverständnis. | |
| Gemini 3.1 Lite | Performantes Modell für alltägliche Aufgaben | |
| GPT-5.5 | Teures, leistungsfähiges Modell für komplexe Aufgaben | |
| GPT-5 nano | Sehr schnell und günstig | 🌱 |
| Mistral Nemo Instruct | multilingual, Open Source und effizient | |
| Llama-3.3-70B | Ein leistungsstarkes, aktuelles Modell von Meta. | |
| Llama-3.1-8B | Effizient für leichtere Aufgaben. | |

**Änderungen gegenüber dem 09.09.2026**

- Weggefallen: **GPT-5**, **GPT-5 mini**. Von der GPT-5-Familie bleiben GPT-5.5 und GPT-5 nano.
- Neu: **GPT-5.6-luna**. Die Beschreibung „kosteneffizienter Allrounder" führt die von
  GPT-5 mini („Schnell und kosten-effizient; Allrounder") fast wortgleich fort, das Modell
  liest sich als dessen Nachfolger.
- Beschreibungen: alle unverändert.
- Das NEU-Badge bei Claude Sonnet 4.6 ist entfallen, GPT-5.6-luna trägt es jetzt.

**Folgen für die Empfehlungen**

- „Dialog & Kreatives Schreiben" verliert GPT-5.
- „Schnell & Sparsam" und „Allround-Einsatz": GPT-5.6-luna übernimmt den Platz von GPT-5 mini.
- „Sprachen & Übersetzen" verliert GPT-5, GPT-5.5 rückt als stärkstes verbliebenes
  OpenAI-Modell nach.
- „Mathematik & Logik" verliert GPT-5 und GPT-5 mini. Nach der Einstufung des Anbieters
  bleiben GPT-5.5 und Gemini 3.1 Lite. Die AIS.chat-FAQ (abgerufen am 14.09.2026) nennt
  weiterhin die alten vier Reasoning-Modelle und erwähnt GPT-5.6-luna noch nicht. Ob luna
  als Reasoning-Modell gilt, bleibt offen, bis die FAQ nachgezogen ist. Beim nächsten
  Abgleich prüfen.

---

## September 2026, erste Erfassung am 09.09.2026

Neun Modelle.

| Modell | Beschreibung in AIS.chat | Kennzeichnung |
|---|---|---|
| Claude Sonnet 4.6 | Schnelles, präzises LLM mit gutem Sprachverständnis. | NEU |
| Gemini 3.1 Lite | Performantes Modell für alltägliche Aufgaben | |
| GPT-5.5 | Teures, leistungsfähiges Modell für komplexe Aufgaben | |
| GPT-5 | Für komplexe Aufgaben, reasoning | |
| GPT-5 mini | Schnell und kosten-effizient; Allrounder | |
| GPT-5 nano | Sehr schnell und günstig | 🌱 |
| Mistral Nemo Instruct | multilingual, Open Source und effizient | |
| Llama-3.3-70B | Ein leistungsstarkes, aktuelles Modell von Meta. | |
| Llama-3.1-8B | Effizient für leichtere Aufgaben. | |

**Änderungen gegenüber August 2026**

- Weggefallen: **GPT-4o**, **GPT-4o-mini**, **o3-mini**. Damit ist die GPT-4o-Generation
  vollständig verschwunden, OpenAI ist nur noch mit der GPT-5-Familie vertreten.
- Neu: keins.
- Beschreibungen: alle unverändert.
- Das NEU-Badge bei Gemini 3.1 Lite ist entfallen, Claude Sonnet 4.6 trägt es weiterhin.

**Folgen für die Empfehlungen**

- „Schnell & Sparsam" verliert GPT-4o-mini.
- „Allround-Einsatz" verliert GPT-4o.
- „Mathematik & Logik" verliert o3-mini. Neu zugeordnet wurden GPT-5 mini und
  Gemini 3.1 Lite: Die AIS.chat-FAQ nennt „Gemini 3.1. Lite, GPT-5.5., GPT-5 und
  GPT-5 mini vier Reasoning-Modelle", die Zuordnung folgt jetzt dieser Einstufung
  des Anbieters. Claude Sonnet 4.6 zählt die FWU dort nicht dazu.
- „Dialog & Kreatives Schreiben" und „Sprachen & Übersetzen" bleiben unverändert.

---

## August 2026, erfasst am 12.08.2026

Zwölf Modelle.

| Modell | Beschreibung in AIS.chat | Kennzeichnung |
|---|---|---|
| Claude Sonnet 4.6 | Schnelles, präzises LLM mit gutem Sprachverständnis. | NEU |
| Gemini 3.1 Lite | Performantes Modell für alltägliche Aufgaben | NEU |
| GPT-5.5 | Teures, leistungsfähiges Modell für komplexe Aufgaben | |
| GPT-5 | Für komplexe Aufgaben, reasoning | |
| GPT-5 mini | Schnell und kosten-effizient; Allrounder | |
| GPT-5 nano | Sehr schnell und günstig | 🌱 |
| GPT-4o | Ein führendes Modell von OpenAI. | |
| GPT-4o-mini | Eine verkleinerte Version von GPT-4o. | |
| o3-mini | Ideal für komplexe Aufgaben in Mathe/ Naturwissenschaften | |
| Mistral Nemo Instruct | multilingual, Open Source und effizient | |
| Llama-3.3-70B | Ein leistungsstarkes, aktuelles Modell von Meta. | |
| Llama-3.1-8B | Effizient für leichtere Aufgaben. | |

**Änderungen gegenüber Mai 2026**

- Neu: Claude Sonnet 4.6, Gemini 3.1 Lite.
- Weggefallen: keins.

Gleichzeitig wurden die Szenarien überarbeitet: „Kurz & Direkt" und „Sparsam & Schnell"
sind zu „Schnell & Sparsam" zusammengelegt worden, weil die Empfehlungsmengen fast
deckungsgleich waren. Der frei gewordene Platz ging an „Sprachen & Übersetzen".

---

## Mai 2026

Zehn Modelle: GPT-5.5, GPT-5, GPT-5 mini, GPT-5 nano, GPT-4o, GPT-4o-mini, o3-mini,
Mistral Nemo Instruct, Llama-3.3-70B, Llama-3.1-8B.

Stand bei der Umbenennung von telli auf AIS.chat und der Umstellung auf CC BY-SA 4.0.
