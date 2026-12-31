# Organizer-Vorlage für Claude Code

Viele Projekte, viele Chats, und irgendwann weiß niemand mehr, was offen ist. Diese Vorlage bringt Ordnung hinein:

- **Ein Name für alles.** Repo, Ordner, Tickets und Chats eines Projekts heißen gleich.
- **Jede Aufgabe ist ein Ticket** auf GitHub, nicht ein Satz in einem alten Chat.
- **Eine Queen** schaut über alle Projekte, sammelt offene Fragen und stellt sie dir gebündelt.
- **Klare Freigaben.** Claude baut und testet. Unsichtbares wie Anleitungen und Tests übernimmt es selbst, alles Sichtbare und alles mit Folgen
  entscheidest du.

Die Vorlage besteht nur aus Textdateien. Es gibt kein Programm, das du installieren oder verstehen musst.

## Für wen

Für dich, wenn du mit Claude Code an mehreren Projekten arbeitest und den Überblick behalten willst. Bei einem einzigen Projekt
reichen die [Skills von Matt Pocock](https://github.com/mattpocock/skills) allein.

## Was du brauchst

- [Claude Code](https://code.claude.com/docs), als Desktop-App oder im Terminal
- ein GitHub-Konto
- `git` und die [GitHub-Befehle `gh`](https://cli.github.com), angemeldet. Prüfen mit `gh auth status`

### Kleines Wörterbuch

| Wort | Bedeutung |
|---|---|
| Repo | der Ordner eines Projekts auf GitHub, mit allen früheren Ständen |
| Ticket | eine Aufgabe im Repo, bei GitHub „Issue“ |
| Label | ein Etikett am Ticket, zum Beispiel „eine Antwort fehlt“ |
| Branch | eine Seitenlinie, auf der Claude baut, ohne den fertigen Stand `main` zu verändern |
| PR | der Vorschlag, einen Branch in den fertigen Stand zu übernehmen |
| Merge | die Übernahme selbst |

## Die ersten 15 Minuten

Die Beispiele benutzen ein erfundenes Projekt `garten-planer`. Setze überall den Namen deines eigenen Projekts ein. Alle Befehle gehen in
PowerShell und in Bash.

### 1. Eigenen Organizer anlegen

Lege einen Ordner für alle deine Projekte an und wechsle hinein:

```
mkdir projekte
cd projekte
```

Ersetze `<konto>` durch das Konto, unter dem du diese Seite gerade liest:

```
gh repo create organizer --private --template <konto>/claude-organizer-vorlage --clone
```

Das neue Repo `organizer` gehört dir und ist privat. Lass es privat, denn dort sammeln sich deine Projekte und Entscheidungen.

### 2. Regeln für alle Projekte einschalten

```
cp organizer/vorlagen/CLAUDE-ueberordner.md CLAUDE.md
```

Claude Code liest diese Datei in jedem Projekt, das unter `projekte` liegt.

### 3. Ticketsystem holen

Das Ticketsystem kommt aus den Skills von Matt Pocock (MIT-Lizenz). Sie sind hier nicht enthalten, du holst sie beim Original.

- **Desktop-App:** im Chat auf **+** neben dem Eingabefeld, dann Plugins, und dort nach `mattpocock-skills` suchen.
- **Terminal:**

  ```
  claude plugin install mattpocock-skills@claude-plugins-official
  ```

### 4. Queen starten

Öffne einen neuen Chat im Ordner `organizer`, nenne ihn `Queen` (App: auf den Titel klicken, Terminal: `/rename Queen`)
und schreibe:

> Du bist die Queen. Lies KONVENTIONEN.md und queen/AUFTRAG.md. Richte dann mit mir die Projektliste ein.

Sie fragt dich nach deinen Projekten, schlägt Namen vor und ersetzt die erfundenen Einträge in `projekte.md`, `queen/LAGEBILD.md` und
`queen/ENTSCHEIDUNGEN.md`. Die Repos der Projekte legt sie nicht an, das kommt jetzt.

### 5. Ein Projekt anlegen

Diesen Schritt machst du für jedes aktive Projekt einmal. Fang mit einem an. Im Ordner `projekte`:

```
gh repo create garten-planer --private --clone
cp organizer/vorlagen/CLAUDE-projekt.md garten-planer/CLAUDE.md
mkdir garten-planer/docs
cp organizer/vorlagen/STAND.md garten-planer/docs/STAND.md
```

Gibt es das Projekt schon, lässt du die erste Zeile weg. Eine vorhandene `CLAUDE.md` nicht überschreiben, sondern den Inhalt der
Vorlage oben einfügen.

Öffne dann einen Chat im Ordner `garten-planer`, nenne ihn `garten-planer · MAIN` und gib ein:

```
/setup-matt-pocock-skills
```

Der Skill fragt, wo deine Tickets liegen (GitHub) und welche Labels du willst (die vorgeschlagenen). Danach schreibst du:

> Du bist der Hauptchat von garten-planer. Lies ../organizer/KONVENTIONEN.md und richte das Projekt nach Abschnitt 8 mit mir ein.

Fragt Claude, ob es im Ordner `organizer` lesen darf, sag Ja. Dort stehen die Regeln.

### 6. Erstes Ticket und erste Fragerunde

Geh zurück zur Queen und sag ihr in eigenen Worten, was du als Erstes willst, zum Beispiel:

> Ich will sehen, wann ich was gießen muss.

Sie macht daraus ein Ticket im Repo `garten-planer`. Öffne den Hauptchat und schreibe:

> Sieh nach Aufträgen und Antworten.

Er baut und testet. Braucht er etwas von dir, steht die Frage danach im Ticket. Zurück bei der Queen:

> Gib mir die Fragen.

Sie fragt, wie viel Zeit du hast, und legt dir vor, was auf dich wartet. Damit läuft das System.

Für größere Vorhaben gibt es zwei weitere Skills: `/to-tickets` zerlegt im Hauptchat einen besprochenen Plan in mehrere Tickets, `/triage`
sortiert Tickets, die noch niemand angesehen hat.

Findet Claude Code einen der Befehle nicht, nimm die lange Form, zum Beispiel `/mattpocock-skills:triage`.

## Der Alltag

| Du willst | Du schreibst |
|---|---|
| etwas Neues bauen lassen | der Queen, in eigenen Worten |
| sehen, was fertig ist oder auf dich wartet | der Queen: „Gib mir die Fragen“ |
| wissen, wo ein Projekt steht | der Queen, oder du öffnest `docs/STAND.md` im Projekt |
| an einem Projekt direkt arbeiten | dem Hauptchat `<projekt> · MAIN` |
| einen langen Hauptchat neu starten | im alten Chat: „Bring docs/STAND.md auf den neuesten Stand“, dann einen neuen öffnen |

**Können deine Chats einander schreiben?** In der Desktop-App ja, anderswo nicht immer. Deshalb stehen Aufträge und Antworten
immer im Ticket. Kommt beim Hauptchat nichts an, öffnest du ihn und schreibst: „Sieh nach Aufträgen und Antworten.“

**Wer mergt was?** Drei Stufen: Grün übernimmt Claude selbst, Gelb (sichtbar) und Rot (Geld, persönliche Daten, Löschen,
Veröffentlichen) nur mit deinem Ja. Genauer in [KONVENTIONEN.md](KONVENTIONEN.md), Abschnitt 4.

## Was wo steht

| Datei | Inhalt |
|---|---|
| [KONVENTIONEN.md](KONVENTIONEN.md) | alle Regeln: Namen, Tickets, Branches, Freigaben, Chats |
| [projekte.md](projekte.md) | Liste deiner Projekte |
| [queen/AUFTRAG.md](queen/AUFTRAG.md) | was die Queen tut und was sie nicht darf |
| [queen/LAGEBILD.md](queen/LAGEBILD.md) | Stand, Fristen und Besonderheiten aller Projekte |
| [queen/ENTSCHEIDUNGEN.md](queen/ENTSCHEIDUNGEN.md) | deine Antworten, das Neueste oben |
| [vorlagen/](vorlagen/) | zum Kopieren: `CLAUDE.md` für Überordner und Projekt, Übergabe-Notiz |

## Gut zu wissen

- **Regeln sind Absprachen, keine Sperren.** Claude hält sich in der Regel daran, garantiert ist es nicht. Was nie passieren darf,
  sperrst du zusätzlich in den [Berechtigungen von Claude Code](https://code.claude.com/docs/en/permissions).
- **Jeder Chat verbraucht dein Kontingent.** Fang mit einem oder zwei Projekten an.
- **Ändere, was dir nicht passt.** Die Regeln sind ein Vorschlag. Wichtig ist nur, dass sie an einer Stelle stehen.
