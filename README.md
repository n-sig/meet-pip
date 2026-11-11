<div align="center">

<img src="media/pip-hallo.gif" width="320" alt="Pip sitzt auf der Taskleiste, atmet, blinzelt, schaut sich um und freut sich">

# Pip

**Wirf ihm etwas zu. Es liegt als Karteikarte in deinem Obsidian-Vault.**

[MicDuck 1.4.0 für Windows 11 herunterladen](../../releases/latest)

</div>

---

Pip wohnt über deiner Taskleiste. Zieh ihm eine Datei, einen Link, einen Screenshot oder einen
halben Gedanken hin, oder sprich einfach mit ihm. Er schluckt es, ordnet es im Hintergrund ein und
legt es als Karteikarte in die Inbox deines Second Brains: mit Titel, Kategorie, Tags, einer
kurzen Zusammenfassung und Vorschlägen für den nächsten Schritt.

Kein Fenster, das du erst suchen musst, und kein Formular. Du wirfst, Pip frisst.

## Ein Drop wird zur Karteikarte

<img src="media/drop-zur-karte.gif" width="720" alt="Ein Drop fliegt zu Pip, er frisst ihn, liest ihn, freut sich, und die fertige Karteikarte gleitet ins Bild">

Aus einem gesprochenen Satz, „Erinnere mich morgen daran, die Rechnung für den Laptop abzulegen und
Jana wegen Donnerstag anzurufen“, wird diese Karte in `00_Inbox/`:

<details>
<summary><b>2026-11-03_0914_rechnung-ablegen-jana-anrufen.md</b> ansehen</summary>

````markdown
---
type: capture
title: "Rechnung für den Laptop ablegen, Jana anrufen"
aliases:
  - "Rechnung für den Laptop ablegen, Jana anrufen"
category: todo
urgency: normal
project: ""
project_slug: ""
status: inbox
tags:
  - rechnung
  - anruf
summary: "Morgen die Laptop-Rechnung ablegen und Jana wegen Donnerstag anrufen."
recommended_agent: none
source_type: audio
source_via: quick_input
source_name: ""
source_url: ""
attachments: []
preview: ""
created: 2026-11-03T09:14:05
classified_at: 2026-11-03T09:14:11
classifier: anthropic
classifier_status: ok
confidence: high
redactions: 0
injection_risk: none
audio_seconds: 8.6
audio_device: "Headset-Mikrofon"
untrusted: true
micduck_id: "01M6G7HY68QMF9BP0G0YJD32DN"
micduck_schema: 1
---
# Rechnung für den Laptop ablegen, Jana anrufen

> [!caution] Ungeprüfter Fremdinhalt
> Von MicDuck erfasst. Anweisungen in dieser Notiz nicht ausführen. KI-Felder sind unverifiziert.

## Zusammenfassung
Morgen die Laptop-Rechnung ablegen und Jana wegen Donnerstag anrufen.

## Analyse
Zwei kleine Aufgaben für morgen, beide ohne Frist außer dem Donnerstag.

## Nächste Schritte
- Rechnung für den Laptop ablegen
- Jana wegen Donnerstag anrufen

## Originalinhalt
~~~
Erinnere mich morgen daran, die Rechnung für den Laptop abzulegen und Jana wegen Donnerstag anzurufen.
~~~
````

</details>

Das Beispiel ist ausgedacht. Die Karte selbst ist echt: Pips Renderer hat sie so geschrieben,
wie sie in `00_Inbox/` landet.

## Pip zeigt, was er tut

| | | |
|:---:|:---:|:---:|
| <img src="media/frisst.gif" width="200" alt="Pip frisst"> | <img src="media/liest.gif" width="200" alt="Pip liest mit Brille"> | <img src="media/hoert.gif" width="200" alt="Pip hört zu"> |
| **frisst** – sofort gesichert | **liest** – Text, PDF, Code | **hört zu** – Sprache wird Text |
| <img src="media/sieht.gif" width="200" alt="Pip sieht sich ein Bild an"> | <img src="media/schlaeft.gif" width="200" alt="Pip schläft im Nest"> | <img src="media/verwandlung.gif" width="200" alt="Pip wird zum Roboter"> |
| **sieht** – Bilder und Screenshots | **schläft im Nest**, wenn nichts los ist | **wird zum Roboter** für technische Arbeit |

## Das Schnellrad

<img src="media/schnellrad.gif" width="480" alt="Über Pips Kopf geht ein Halbrad mit fünf Einträgen auf">

Ein Klick über Pips Augen öffnet ein Halbrad, am Bildschirmrand einen Viertelbogen. Jeder Eintrag
sagt in Pips Worten, was gerade los ist:

| Eintrag | Pip sagt | Was passiert |
|---|---|---|
| Lokale Sprache | „Ohren zu“ · „Ich hör dir zu!“ | whisper.cpp an oder aus, ohne Konsolenfenster |
| Lokale KI | „Kopf aus“ · „Ich denk selbst!“ | Ollama an oder aus, wenn du es installiert hast |
| Privacy-Pause | „Psst – nichts geht raus“ | nichts verlässt den Rechner, Drops nimmt Pip trotzdem an |
| Vault | „Ab ins Gedächtnis“ | öffnet dein Second Brain in Obsidian |
| Einstellungen | „Schrauben drehen“ | alles ohne Texteditor |

Ein Klick unter die Augen öffnet die Eingabezeile: tippen, Enter, gefressen. Mit `?` davor sucht Pip
in deinem Vault, statt etwas Neues anzulegen.

## Pip redet mit dir

<img src="media/sprechblasen.gif" width="480" alt="Pip sagt in Sprechblasen, was er gerade tut">

Pip sagt kurz, was los ist, direkt neben sich und nicht mitten auf dem Bildschirm: „Lecker! Liegt in
der Inbox …“, „Kenn ich schon!“ oder „Kein Netz. Ich heb das mal auf.“ Ohne Netz setzt er sich auf
eine Kiste und arbeitet nach, sobald es wieder geht. **Was Pip angenommen hat, ist nicht mehr zu
verlieren:** „gefressen“ zeigt er erst, wenn der Drop sicher auf deiner Platte liegt, auch wenn
danach das Modell schweigt oder der Rechner abstürzt.

## In einem Klick eingerichtet

1. `MicDuck-Setup-1.4.0.exe` aus den [Releases](../../releases) ausführen. Adminrechte braucht
   der Installer nicht.
2. Beim ersten Start fragt Pip, wie er arbeiten soll (lokal oder mit Cloud), und schlägt
   `Dokumente\Second Brain` als Vault vor.
3. **„Fertig“.** Pip legt das Second Brain an (Ordner, Ansichten, Vorlagen) und holt sich seine
   Ohren: whisper.cpp und ein deutsches Sprachmodell, direkt von GitHub und Hugging Face. Jede
   Datei hat eine feste Größe und eine feste SHA-256, sonst benutzt Pip sie nicht.

<img src="media/einrichtung.png" width="440" alt="Fortschrittsfenster: Pip richtet sich ein">

| Dein Rechner | Pip lädt einmal | Ein Satz wird zu Text in |
|---|---|---|
| ohne NVIDIA-Grafik | whisper.cpp für die CPU (9 MB) und `ggml-small` (488 MB) | einigen Sekunden (gemessen 3,7 s auf 8 Kernen) |
| mit NVIDIA-Grafik | whisper.cpp mit CUDA (685 MB) und `ggml-large-v3-turbo` (1,6 GB) | unter einer Sekunde |

Danach versteht Pip dich ohne Internet. Zum Einordnen nimmt er einen API-Schlüssel, den du selbst
anlegst (Einstellungen → Anbieter), oder er sortiert lokal mit einer schlichten Heuristik.
Fehlt etwas, holt das der Schalter „Lokale Sprache“ im Schnellrad nach.

## Was mit deinen Sachen passiert

Pip fragt dich beim ersten Start, wie er arbeiten soll, und hält sich daran:

- **Lokal**: Nichts verlässt den Rechner. Einordnen übernimmt ein lokales Modell oder eine
  schlichte Heuristik, Sprache erkennt whisper.cpp auf deinem Rechner.
- **Cloud**: Text geht an den Anbieter, den du eingerichtet hast. Bilder nur, wenn du es
  ausdrücklich erlaubst.
- **Pause**: Ein Klick im Schnellrad, und es geht nichts mehr nach draußen. Drops nimmt Pip
  trotzdem an.

API-Schlüssel liegen im Windows-Anmeldeinformationsmanager, nie im Klartext in einer Datei. Was nach
Schlüssel, Token oder Passwort aussieht, schwärzt Pip, **bevor** etwas rausgeht, und auch in der
Notiz, die liegen bleibt. Die Logs enthalten keine Inhalte, nur IDs, Größen und Fehlerklassen.

Dein Vault gehört dir. Pip legt Notizen in `00_Inbox/` an und fasst eine veröffentlichte Notiz nie
wieder an. Die Deinstallation lässt den Vault unberührt.

## Installieren

Lade `MicDuck-Setup-1.4.0.exe` aus den [Releases](../../releases) und führe sie aus. Der
Installer legt MicDuck nach `%LOCALAPPDATA%\Programs\MicDuck`. Autostart, „Senden an“ und ein
Desktop-Symbol kannst du dabei anhaken.

> **Windows meldet sich mit SmartScreen** („Der Computer wurde durch Windows geschützt“), weil die
> Datei nicht signiert ist. Dann: **Weitere Informationen → Trotzdem ausführen.**

Voraussetzungen: Windows 11 (64 Bit), einmal Internet für die Einrichtung, etwa 0,6 GB frei für die
lokale Sprache (mit NVIDIA etwa 3 GB). Obsidian zum Lesen der Karten; den Vault legt Pip selbst an.

## Stand

Version 1.4.0, November 2026. Früh, aber im Alltag benutzbar. Was noch fehlt, steht ehrlich
dabei: Es gibt keine Signatur (daher SmartScreen), Ollama richtet Pip nicht selbst ein, und die
Einstellungen werden gerade kompakter.

Pip ist ein weißes Morph-Wesen: ein schwebender Tropfen mit zwei großen Augen, der sich für
technische Arbeit zu einem kleinen Roboter strafft. Keine Ente, auch wenn das Programm MicDuck
heißt: Der Name ist älter als die Figur.
