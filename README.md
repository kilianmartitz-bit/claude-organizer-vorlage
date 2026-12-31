# Organizer-Vorlage für Claude Code

Viele Projekte, viele Chats, und irgendwann weiß niemand mehr, was offen ist. Diese Vorlage bringt Ordnung hinein: Jedes Projekt hat einen
Namen, jede Aufgabe ist ein Ticket auf GitHub, und ein Chat namens Queen behält den Überblick. Sie besteht nur aus Textdateien.

## So fühlt es sich an

> **Du an die Queen:** Ich will sehen, wann ich was gießen muss.
>
> **Queen:** Ich habe `garten-planer#3` angelegt. Fertig ist es, wenn die Liste für drei Testpflanzen die richtigen Tage zeigt.
>
> *Der Hauptchat von `garten-planer` baut und stellt im Ticket eine Frage.*
>
> **Du, am Abend:** Gib mir die Fragen. Ich habe 5 Minuten.
>
> **Queen:** Beginnt die Woche am Montag (Empfehlung) oder am Sonntag? **Du:** Montag.
>
> **Du, am nächsten Tag:** Was ist offen?
>
> **Queen:** Die Gießliste ist fertig und getestet. Übernehmen? **Du:** Ja.

## Welcher Weg passt zu dir?

- **Kleiner Einstieg:** Namen und Tickets für ein oder zwei Projekte, ohne Queen.
- **Ganzes Setup:** mehrere Projekte, eine Queen darüber. Du kannst auch später umsteigen.

Wörter wie Repo, Ticket oder PR erklärt das [kleine Wörterbuch](#kleines-wörterbuch) am Ende.

## Vorbereiten, für beide Wege

1. Du brauchst [Claude Code](https://code.claude.com/docs) (Desktop-App oder Terminal), ein GitHub-Konto, `git` und die
   [GitHub-Befehle `gh`](https://cli.github.com). Melde `gh` einmal an: `gh auth login`
2. Das Ticketsystem kommt aus den [Skills von Matt Pocock](https://github.com/mattpocock/skills) (MIT-Lizenz). So holst du sie:
   - **Desktop-App:** im Chat auf **+** neben dem Eingabefeld, dann Plugins, und dort nach `mattpocock-skills` suchen.
   - **Terminal:** `claude plugin install mattpocock-skills@claude-plugins-official`

„Öffne einen Chat im Ordner X“ heißt: in der App beim neuen Chat diesen Ordner wählen, im Terminal mit `cd X` hineinwechseln und `claude`
eingeben. Findet Claude Code einen Befehl wie `/triage` nicht, nimm die lange Form `/mattpocock-skills:triage`.

## Kleiner Einstieg

Das Projekt muss auf GitHub liegen. Tut es das nicht, öffne einen Chat im Projektordner und schreibe: „Lege für diesen Ordner ein privates
Repo auf GitHub an und lade alles hoch, außer Passwörtern.“

1. **Regeln einfügen:** Füge den Inhalt von [vorlagen/CLAUDE-klein.md](vorlagen/CLAUDE-klein.md) in die Datei `CLAUDE.md` im Projektordner
   ein. Gibt es sie schon, kommt er unten dazu.
2. **Tickets einrichten:** Öffne einen Chat im Projektordner und gib `/setup-matt-pocock-skills` ein. Nimm GitHub und die vorgeschlagenen
   Labels.
3. **Hochladen:** Schreibe „Lade die Einrichtung hoch.“

Ab jetzt beschreibst du, was du willst, und Claude legt zuerst ein Ticket an. „Was ist offen?“ zeigt dir den Stand.
Steigst du später um, lösche den eingefügten Abschnitt wieder. Dann gelten die gemeinsamen Regeln.

## Ganzes Setup

Die Befehle gehen in PowerShell und in Bash. Setze statt `garten-planer` überall den Namen deines Projekts ein.

### 1. Eigenen Organizer anlegen

`<konto>` ist das Konto in der Adresse dieser Seite, direkt vor `/claude-organizer-vorlage`.

```
mkdir projekte
cd projekte
gh repo create organizer --private --template <konto>/claude-organizer-vorlage --clone
```

Lass dein `organizer` privat, dort sammeln sich deine Projekte und Entscheidungen.

### 2. Regeln für alle Projekte einschalten

```
cp organizer/vorlagen/CLAUDE-ueberordner.md CLAUDE.md
```

Claude Code liest diese Datei in jedem Projekt, das unter `projekte` liegt.

### 3. Queen starten

Öffne einen Chat im Ordner `organizer` und nenne ihn `Queen` (App: auf den Titel klicken, Terminal: `/rename Queen`). Schreibe:

> Du bist die Queen. Lies KONVENTIONEN.md und queen/AUFTRAG.md. Richte dann mit mir die Projektliste ein.

Sie fragt nach deinen Projekten und schlägt Namen vor. Die Repos legst du im nächsten Schritt an.

### 4. Ein Projekt anlegen

Einmal für jedes aktive Projekt. Fang mit einem an. Im Ordner `projekte`:

```
gh repo create garten-planer --private --clone
cp organizer/vorlagen/CLAUDE-projekt.md garten-planer/CLAUDE.md
mkdir garten-planer/docs
cp organizer/vorlagen/STAND.md garten-planer/docs/STAND.md
```

Gibt es das Projekt schon, kopierst du nichts, sonst überschreibst du etwas. Verschiebe seinen Ordner nach `projekte`, der Hauptchat ergänzt
die beiden Dateien selbst. Liegt es noch nicht auf GitHub, erledigt er auch das mit dir.

Öffne einen Chat im Ordner `garten-planer` und nenne ihn `garten-planer · MAIN`. Gib zuerst `/setup-matt-pocock-skills` ein und nimm GitHub und
die vorgeschlagenen Labels. Danach schreibe:

> Du bist der Hauptchat von garten-planer. Lies ../organizer/KONVENTIONEN.md und richte das Projekt nach Abschnitt 8 mit mir ein.

Fragt Claude, ob es im Ordner `organizer` lesen darf, sag Ja. Dort stehen die Regeln.

### 5. Loslegen

1. Sag der **Queen** in eigenen Worten, was du als Erstes willst. Sie macht daraus ein Ticket.
2. Öffne den **Hauptchat** und schreibe: „Sieh nach Aufträgen und Antworten.“ Er baut und testet.
3. Schreibe der **Queen**: „Gib mir die Fragen.“ Sie legt dir vor, was auf dich wartet, und du entscheidest.

So läuft es danach immer weiter.

## Der Alltag

| Du willst | Du schreibst |
|---|---|
| an einem Projekt direkt arbeiten | dem Hauptchat `<projekt> · MAIN` |
| einen großen Plan in Tickets zerlegen | dem Hauptchat: `/to-tickets` |
| einen langen Hauptchat ersetzen | dem alten: „Bring docs/STAND.md auf den neuesten Stand.“ Dann einem neuen Chat mit demselben Titel: „Du bist der Hauptchat von garten-planer. Lies docs/STAND.md.“ |
| ein Ergebnis noch nicht übernehmen | der Queen, was anders werden soll |

## Gut zu wissen

- **Wer entscheidet?** Anleitungen und Tests übernimmt Claude selbst. Sichtbares und alles mit Folgen, etwa Geld, persönliche Daten, Löschen
  oder Veröffentlichen, nur mit deinem Ja. Genauer in [KONVENTIONEN.md](KONVENTIONEN.md), Abschnitt 4.
- **Chats erreichen einander nicht immer.** In der Desktop-App können sie sich schreiben, anderswo nicht unbedingt. Deshalb steht alles
  Wichtige im Ticket, und „Sieh nach Aufträgen und Antworten“ funktioniert überall.
- **Regeln sind Absprachen, keine Sperren.** Was nie passieren darf, sperrst du zusätzlich in den
  [Berechtigungen von Claude Code](https://code.claude.com/docs/en/permissions).
- **Jeder Chat verbraucht dein Kontingent.** Fang mit einem oder zwei Projekten an.
- **Die Regeln sind ein Vorschlag.** Sie stehen in [KONVENTIONEN.md](KONVENTIONEN.md), die Aufgaben und Grenzen der Queen in
  [queen/AUFTRAG.md](queen/AUFTRAG.md). Ändere, was dir nicht passt.

## Kleines Wörterbuch

| Wort | Bedeutung |
|---|---|
| Repo | der Ordner eines Projekts auf GitHub, mit allen früheren Ständen |
| Ticket | eine Aufgabe im Repo, bei GitHub „Issue“ |
| Label | ein Etikett am Ticket, zum Beispiel „eine Antwort fehlt“ |
| Branch | eine Seitenlinie, auf der Claude baut, ohne den fertigen Stand `main` zu verändern |
| PR, Merge | der Vorschlag, einen Branch in den fertigen Stand zu übernehmen, und die Übernahme selbst |
| Skill, Plugin | eine fertige Anleitung für Claude, die du mit `/name` aufrufst, und das Paket, in dem sie kommt |
| Subagent | ein Helfer, den ein Chat für eine Teilaufgabe startet |

## Lizenz

[MIT](LICENSE): Du darfst die Vorlage frei benutzen, ändern und weitergeben, solange der Lizenztext dabeibleibt. Die Skills von Matt Pocock
sind nicht enthalten und haben ihre eigene Lizenz.
