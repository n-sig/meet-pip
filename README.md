<div align="center">

<img src="pip.gif" width="192" height="192" alt="Pip schaut sich um, frisst einen Drop, verdaut ihn und freut sich">

# Pip

**Wirf ihm etwas zu. Es liegt als Notiz in deinem Obsidian-Vault.**

</div>

---

Pip wohnt über deiner Taskleiste. Zieh ihm eine Datei, einen Link, einen Screenshot oder einen
halben Gedanken hin — er schluckt es, ordnet es im Hintergrund mit einem Sprachmodell ein und legt
es als saubere Markdown-Notiz in die Inbox deines Second-Brain-Vaults. Mit Frontmatter, Titel,
Kategorie, Tags und Vorschlägen für den nächsten Schritt.

Kein Fenster, das du erst suchen musst. Kein Formular. Du wirfst, Pip frisst.

```
Drop  ──►  sofort lokal gesichert  ──►  im Hintergrund eingeordnet  ──►  00_Inbox/2026-10-29-titel.md
```

**Der erste Schritt ist der wichtigste:** Pip zeigt „gefressen" erst, wenn der Drop sicher auf
deiner Platte liegt. Was Pip angenommen hat, ist nicht mehr zu verlieren — auch nicht, wenn das
Netz weg ist, das Modell schweigt oder der Rechner abstürzt. Offline setzt er sich auf eine Kiste
und arbeitet nach, sobald es wieder geht.

## Was du damit tust

| | |
|---|---|
| **Ziehen** | Dateien, Ordner, Links, Bilder auf Pip. Auch viele auf einmal. |
| **Tippen** | Klick auf Pip öffnet eine Zeile. `Ctrl+Alt+D` von überall. |
| **Sprechen** | Sprechtaste im Quick-Input halten, reden, loslassen. Der Wortlaut wird zur Notiz, die Aufnahme hängt daneben. Einmal in den Einstellungen einschalten. |
| **Senden an** | Rechtsklick auf eine Datei im Explorer → Senden an → MicDuck. |
| **Zurückholen** | Acht Sekunden lang kannst du einen Drop wieder ausspucken lassen. |

## Was mit deinen Sachen passiert

Pip fragt dich beim ersten Start, wie er arbeiten soll, und hält sich daran:

- **Lokal** — nichts verlässt den Rechner. Einordnen übernimmt ein lokales Modell oder eine
  schlichte Heuristik.
- **Cloud** — Text geht an den Anbieter, den du eingerichtet hast. Bilder nur, wenn du es
  ausdrücklich erlaubst.
- **Pause** — ein Haken im Tray, und es geht null nach draußen. Drops nimmt Pip trotzdem an.

API-Schlüssel liegen im Windows-Anmeldeinformationsmanager, nie im Klartext in einer Datei.
Was nach Schlüssel, Token oder Passwort aussieht, wird geschwärzt, **bevor** etwas rausgeht — und
auch in der Notiz, die liegen bleibt. Die Logs enthalten keine Inhalte, nur IDs und Fehlerklassen.

Dein Vault gehört dir: Pip legt Notizen in `00_Inbox/` an und fasst eine veröffentlichte Notiz nie
wieder an. Die Deinstallation lässt den Vault unberührt.

## Installieren

Lade `MicDuck-Setup-<version>.exe` aus den [Releases](../../releases) und führe sie aus.

Der Installer braucht **keine Adminrechte** und legt MicDuck nach
`%LOCALAPPDATA%\Programs\MicDuck`. Im Setup kannst du Autostart, den „Senden an"-Eintrag und ein
Desktop-Symbol anhaken.

> **Windows meldet sich mit SmartScreen** („Der Computer wurde durch Windows geschützt"), weil die
> Datei nicht signiert ist. Weg dorthin: **Weitere Informationen → Trotzdem ausführen.** Eine
> Signatur kostet Geld und steht noch aus.

Voraussetzungen: Windows 11 (ab Build 22000), 64 Bit. Ein Obsidian-Vault — oder ein leerer Ordner,
den Pip beim ersten Start einrichtet.

## Stand

Früh, aber benutzbar. Einrichtung läuft komplett über Fenster, ohne Texteditor: Vault wählen,
Datenmodus wählen, Anbieter einrichten, loslegen. Was noch fehlt, steht ehrlich dabei — eine
Signatur, ein Größenlimit für lange Sprachaufnahmen, und die Preise frisch eingerichteter
Anbieter-Profile kennt das Monatsbudget noch nicht.

Pip ist ein weißes Morph-Wesen: ein schwebender Tropfen mit zwei großen Augen, der sich für
technische Arbeit zu einem kleinen Roboter strafft. Keine Ente — der Name ist älter als die Figur.
