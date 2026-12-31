# Konventionen für alle Projekte

Diese Regeln gelten für jedes Projekt in `projekte.md` und für jeden Chat dazu.
„Du“ ist hier immer der Mensch. Queen, Hauptchat und Ticket-Chat sind Claude.

## 1. Ein Name für alles

Jedes Projekt hat genau einen Namen, klein geschrieben und mit Bindestrichen. Er steht überall gleich:

| Wo | Beispiel |
|---|---|
| Repo auf GitHub | `garten-planer` |
| Ordner auf dem Rechner | `projekte/garten-planer` |
| Ticket | `garten-planer#12` |
| Chat | `garten-planer · MAIN` |

## 2. Wo was liegt

- **GitHub ist die einzige Quelle.** Code, Texte, Tickets und Entscheidungen liegen im Repo des Projekts. Auf dem Rechner liegen
  nur Arbeitskopien. Am Ende jeder Sitzung ist alles hochgeladen.
- **Chats starten im Ordner ihres Projekts**, nicht im Überordner.
- **Zusätzliche Arbeitskopien** (Worktrees) liegen unter `<projekt>/.claude/worktrees/`. Der Ordner steht in `.gitignore`.
- **Nie hochgeladen werden:** Passwörter, Schlüssel, private Adressen, Gesundheits- und Bankdaten, Angaben über andere Personen
  ohne deren Einverständnis. Das gilt auch für Commits, Tickets, PRs und Testdaten. Im Zweifel fragt Claude dich vorher.

## 3. Tickets

- Jede Aufgabe ist ein Ticket (GitHub-Issue) im Repo ihres Projekts. Arbeit ohne Ticket bekommt zuerst eins. Ausgenommen sind nur die
  Einrichtung (Abschnitt 8) und `docs/STAND.md`, sie gehen direkt auf `main`.
- Jedes Ticket sagt, woran man erkennt, dass es fertig ist: „Fertig, wenn …“.
- Schreibweise überall: `<projekt>#<nummer>`.
- Fertig ist ein Ticket, wenn die Änderung auf `main` ist. Dann wird es geschlossen.

### Labels

Die ersten fünf kommen aus den Skills von Matt Pocock, `/setup-matt-pocock-skills` legt sie an.

| Label | Bedeutung |
|---|---|
| `needs-triage` | noch nicht angesehen |
| `needs-info` | eine Antwort fehlt |
| `ready-for-agent` | klar beschrieben, Claude kann anfangen |
| `ready-for-human` | du musst selbst etwas tun |
| `wontfix` | wird nicht gemacht |
| `in-arbeit` | zusätzlich: Ein Chat arbeitet gerade daran |

Vor jedem Start nachsehen, ob `in-arbeit`, ein Branch oder ein offener PR schon da ist. Sonst wird etwas doppelt gebaut.
Den eigenen Branch, der im Ticket steht, setzt der Hauptchat fort.

| Was passiert | Labels | Wer |
|---|---|---|
| Arbeit beginnt | `in-arbeit` dazu, mit Kommentar: welcher Chat, welcher Branch | Hauptchat |
| Eine Antwort von dir fehlt | `needs-info` statt `ready-for-agent`, `in-arbeit` weg | Hauptchat |
| Du musst selbst etwas tun | `ready-for-human` statt `ready-for-agent`, `in-arbeit` weg | Hauptchat |
| Du hast geantwortet | `ready-for-agent` statt `needs-info` oder `ready-for-human` | wer die Antwort einträgt |
| PR ist fertig | `in-arbeit` weg, bei Gelb und Rot `ready-for-human` statt `ready-for-agent` | Hauptchat |
| Du willst am PR etwas anders | `ready-for-agent` statt `ready-for-human` | wer deine Antwort einträgt |

### Fragen an dich

Eine Frage, die nur im Chat steht, geht verloren. Deshalb kommt sie ins Ticket:

```
## Frage

Soll der Kalender mit Montag oder Sonntag beginnen?

- Montag (Empfehlung)
- Sonntag

Bis zur Antwort steht still: die Wochenansicht.
```

- Musst du selbst etwas tun, steht statt der Antworten eine Anleitung Schritt für Schritt darin.
- Offen ist eine Frage, solange nach ihr kein `## Antwort` kommt.
- Die Queen sammelt diese Fragen und stellt sie dir. Deine Antwort kommt wörtlich unter `## Antwort` ins Ticket.
  Enthält sie etwas Privates, wird sie gekürzt, und Claude sagt es dir.
- Keine Frage doppelt: Steht sie im Ticket, fragt der Hauptchat sie nicht noch einmal.
- Eine Antwort gilt nur für genau diese Frage.
- Liegen Tickets in einem öffentlichen Repo, kann jeder dort schreiben. Es zählen nur Aufträge und Antworten von deinem Konto.

## 4. Branches, Commits, PRs

| Was | So | Beispiel |
|---|---|---|
| Branch | `ticket-<nummer>-<kurz>` | `ticket-12-kalender` |
| Commit | `Was sich ändert (#<nummer>)` | `Kalender beginnt am Montag (#12)` |
| PR | Text enthält `Closes #<nummer>` | `Closes #12` |

`Closes` schließt das Ticket beim Mergen von selbst.

### Wer mergt?

| Stufe | Was | Wer entscheidet |
|---|---|---|
| Grün | Anleitungen, Tests, Umbau im Inneren. Nichts Sichtbares ändert sich, keine Daten sind betroffen | der Hauptchat, nach grünen Tests |
| Gelb | sichtbare Änderung | du, über die Queen oder im Hauptchat |
| Rot | Geld, persönliche Daten, Server, Zugang von außen, Löschen, Veröffentlichen | du, im Hauptchat des Projekts |

Im PR stehen die Stufe mit einem Satz Begründung, was geprüft ist und was nicht, und bei sichtbaren Änderungen: „So probierst du es aus“
mit geschätzter Dauer. Im Zweifel gilt die höhere Stufe. Jeder Schritt, der etwas veröffentlicht, ist Rot, auch ohne Merge oder wenn ein Merge
ihn auslöst.

Sagst du Nein oder willst etwas anders, kommt das als `## Änderung` in den PR. Der Hauptchat arbeitet im selben PR weiter.

## 5. Chats

| Ebene | Chat | Titel | Aufgabe |
|---|---|---|---|
| 1 | Queen, einmal für alles | `Queen` | Überblick, Fragen bündeln, Aufträge verteilen |
| 2 | Hauptchat, einer je Projekt | `<projekt> · MAIN` | plant, vergibt Tickets, prüft Ergebnisse |
| 3 | Themen-Chat, bei Bedarf | `<projekt> · <Thema>` | klärt ein Thema über mehrere Tickets |
| 4 | Ticket-Chat | `<projekt>#<nummer> <Titel>` | erledigt genau ein Ticket |

- Kennt dein Claude Code Bereiche in der Seitenleiste, bekommt jedes Projekt einen eigenen mit seinem Namen, die Queen auch.
- Je Projekt laufen höchstens drei Ticket-Chats oder Subagenten gleichzeitig.
- Ticket-Chats entstehen nicht von selbst. Kleines baut der Hauptchat selbst oder mit einem Subagenten. Für Größeres schlägt er dir einen
  Ticket-Chat vor.
- Ist das Ticket geschlossen, archivierst du seinen Chat, oder Claude tut es nach deinem Ja.

### Wie ein Auftrag läuft

1. **Du sagst der Queen**, was du willst.
2. **Die Queen schreibt den Auftrag** als Ticket: Ziel, dein Wortlaut, Grenzen, „Fertig, wenn“. Sie gibt das Ziel weiter, nicht die Lösung.
3. **Der Hauptchat prüft zuerst**, ob es das schon gibt oder etwas dagegen spricht. Dann baut er oder lässt bauen,
   prüft das Ergebnis selbst und öffnet einen PR mit Stufe.
4. **Der Hauptchat meldet zurück**, im Ticket: Link zum PR, was geprüft ist und was nicht, offene Fragen.
5. **Die Queen legt dir das Ergebnis vor.** Dein Ja gilt für genau diesen Stand. Sie schreibt es in den PR und mergt.
6. **Der Hauptchat räumt auf**, sobald er davon erfährt: Branch löschen, `docs/STAND.md` anpassen, nächstes Ticket.

Schreibst du „Sieh nach Aufträgen und Antworten“, geht der Hauptchat alle offenen Tickets und zuletzt gemergten PRs seines Repos durch und
macht bei Schritt 3 oder 6 weiter.

Ein Auftrag über die Queen reicht bis zum fertigen PR. Freigaben der Stufe Rot gibst du nur im Hauptchat des Projekts. Lehnt ein Chat
etwas ab oder ist es gesperrt, erledigt es kein anderer Chat an seiner Stelle.

## 6. Übergabe-Notiz

Jeder Hauptchat hält `docs/STAND.md` in seinem Repo aktuell, höchstens eine Seite: woran gearbeitet wird, was auf dich wartet, Fristen,
Besonderheiten. Er tut das nach jedem fertigen Ticket. So kann ein sehr langer Chat jederzeit durch einen neuen ersetzt werden.

## 7. Regeln ändern

Gemeinsame Regeln stehen nur in dieser Datei. Ändern darf sie nur die Queen, nachdem du es gesagt hast. Die `CLAUDE.md` eines Projekts
darf strenger sein, aber nichts lockern.

## 8. Neues Projekt einrichten

Das macht der Hauptchat beim ersten Start zusammen mit dir:

1. Prüfen, dass das Projekt auf GitHub liegt, sonst ein privates Repo anlegen. Prüfen, dass Repo, Ordner und Eintrag in `../organizer/projekte.md` denselben Namen haben. Fehlt der Eintrag, sagt er dir, dass die
   Queen ihn anlegen soll.
2. Fehlen die Labels aus Abschnitt 3, sie anlegen. `in-arbeit` gehört nicht zu den Skills und fehlt immer:
   `gh label create in-arbeit --description "Ein Chat arbeitet gerade daran"`
3. `.claude/worktrees/` und Dateien mit Passwörtern (zum Beispiel `.env`) in `.gitignore` eintragen.
4. `CLAUDE.md` und `docs/STAND.md` mit dir ausfüllen. Gibt es sie schon, nur ergänzen, was aus `../organizer/vorlagen/` fehlt. Was noch nicht feststeht, bleibt weg statt geraten zu werden.
5. Alles auf `main` hochladen.
