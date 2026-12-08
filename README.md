# Alfred

Ein deutschsprachiger persönlicher Assistent für Aufgaben, Gesundheit,
Notizen, Kalender, Mails und PC-Steuerung. Man spricht mit ihm am PC, im
Fenster oder über Telegram.

Dies ist ein **Showcase-Repo**: nur die Projektvorstellung, kein Quellcode.
Der Assistent verwaltet echte persönliche Daten und läuft privat.

## Seit wann

Alfred entsteht seit **Ende Juni 2026**, also seit gut **5 Monaten**
(Stand Dezember 2026).

| Zeitpunkt | Schritt |
|---|---|
| Juni 2026 | Erster Ordner, erste Idee |
| Juli 2026 | Alfred V2: Desktop-App, lokale Datenbank, Sprache, Telegram |
| August 2026 | Umbau zum echten Agenten: das Sprachmodell wählt seine Werkzeuge selbst; neue Web-Oberfläche |
| Oktober 2026 | Sicherheit: fremder Text löst keine Aktionen aus, Freigaben für Schreibendes |
| November 2026 | Verbindung mit Hermes Agent als Gehirn |
| Dezember 2026 | Freigaben per Knopf in Telegram und im Fenster, Kalender schreiben, Gmail lesen |

## Wie stark er gewachsen ist

| | Alfred V2 (Juli 2026) | Alfred heute (Dezember 2026) |
|---|---|---|
| Codezeilen (Python) | ca. 13.000 | ca. 54.000 |
| Automatische Tests | 396 | über 1.400 |
| Gespeicherte Arbeitsschritte (Commits) | wenige Dutzend | über 140 |

| Fähigkeit | Alfred V2 | Alfred heute |
|---|---|---|
| Gehirn | feste Befehlswörter | Agent, der selbst plant und Werkzeuge wählt |
| Gedächtnis | Fakten-Datei, Notizsuche | zusätzlich lernendes Langzeitgedächtnis |
| Telegram | einfache Befehle | freies Gespräch, Sprachnachrichten |
| Freigaben | Rückfrage per „Ja“ | echte Knöpfe (Einmal / Immer / Nein); getippter Text zählt nie |
| Kalender | lesen | lesen, eintragen, ändern, löschen |
| Mails | – | lesen (nur lesen) |
| Sicherheit | einfache Regeln | Fremder Text löst nie Aktionen aus, Schreibendes nur mit Freigabe, sensible Daten bleiben lokal |

## Das Besondere: Alfred steuert Hermes, nicht umgekehrt

Einen Assistenten an ein fertiges Agenten-Framework anzuschließen, kann jeder.
Bei Alfred ist es andersherum gebaut:

- **Alfred bleibt der Körper.** Seine Werkzeuge, seine Oberfläche, seine
  Sicherheitsregeln und seine Daten bleiben bei ihm. Hermes Agent ist nur das
  Gehirn, das denkt, plant und lernt.
- **Jedes Werkzeug läuft durch Alfreds eigenes Tor.** Hermes ruft Alfreds
  Werkzeuge über eine kleine MCP-Brücke auf. Ausgeführt wird in Alfreds
  Prozess, mit seinen Freigaben und seinem Protokoll. Hermes kann nichts
  an Alfred vorbei tun.
- **Lesen geht sofort, Ändern nur mit Knopfdruck.** Jedes Werkzeug ist als
  lesend oder schreibend markiert. Für Schreibendes fragt das System per Knopf
  im Telegram-Chat oder im Fenster. Ein „Ja“, das nur im Modelltext steht,
  zählt nie.
- **Fremder Text ist nie ein Befehl.** Inhalte aus Mails oder dem Internet
  gehen markiert an das Gehirn und dürfen keine Aktion auslösen.
- **Sensible Daten bleiben lokal.** Gesundheitswerte zeigt Alfred im eigenen
  Fenster an. An das Online-Modell geht nur „angezeigt“, nicht die Werte.

## Architektur

- **Körper (Alfred):** Python / FastAPI, SQLite, lokal. Werkzeuge,
  Freigaben, Schutz vor fremden Anweisungen, Oberfläche.
- **Gehirn (Hermes Agent):** Planung, Gedächtnis, Lernen; spricht über MCP mit
  Alfreds Werkzeugen und über Telegram mit dem Nutzer.
- **Frontend:** eigenes Fenster mit Karten (Bilder, Suche, Wetter) und Sprache.

## Screenshots: vorher und jetzt

**Jetzt (Dezember 2026)**

![Alfred neue Oberfläche](screenshots/alfred-ui-neu.jpg)

**Vorher (Herbst 2026)**

![Alfred alte Oberfläche](screenshots/alfred-ui.jpg)

| | Vorher | Jetzt |
|---|---|---|
| Aufbau | Feste Spalten, Schrittanzeige | Freie Fläche, Karten erscheinen nur bei Bedarf |
| Antworten | Text im Chat | Karten für Bilder, Wetter, Erinnerungen, Kalender |
| Bedienung | Chatfenster immer offen | Ruhige Fläche, Chat und Sprache auf Abruf |
| Freigaben | Nur im Dashboard | Im Fenster und per Telegram, kritische Aktionen nie automatisch |
| Bildsuche | Feste Zahl im Text | Text nennt genau die Bilder, die wirklich laden |

---

Privates Projekt, in aktiver Weiterentwicklung.
