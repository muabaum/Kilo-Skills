---
name: intent-sharpen
description: Veredelt den Prompt bei KOMPLEXEN Coding-Aufträgen zu einem "Enhanced Prompt", bevor umgesetzt wird. Erschließt Intent, Ziel und Kontext selbst, indem Subagents die Codebase parallel erkunden, und fragt per AskUserQuestion nur nach, wenn der Intent unklar ist oder Subagents sich widersprechen. Nutzen bei mehreren betroffenen Dateien/Modulen, Architektur- oder Design-Entscheidungen, mehrstufigen Features, größeren Refactorings, schwer eingrenzbaren Bugs oder vagen Aufträgen; auch bei "intent", "prompt verbessern", "sharpen". NICHT bei kleinen, klaren Aufgaben (Ein-Datei-Änderung, Tippfehler, Umbenennung, fertige Spec), Wissensfragen oder ohne Codebezug.
---

# Intent Sharpen

Der Prompt ist nur ein Symptom. Dieser Skill ist das Gegenstück zu `grilling`: Statt Fragen zu stellen, beantwortest du sie selbst mit Evidenz aus der Codebase. Ergebnis ist `enhanced.md`, mit der du arbeitest. Der Rohprompt bleibt als höchste Autorität erhalten.

**Rangfolge:** wörtlicher Prompt > Code-Evidenz > Inferenz. Du sollst den Intent verstehen, nicht den User überstimmen. Findest du etwas besser als den Wortlaut: setze um wie gesagt, vermerke es im Bericht. Einzige Ausnahme sind offensichtliche Erkennungsfehler in gesprochenen Prompts.

## Gate

Voller Ablauf nur, wenn mindestens **zwei** zutreffen: mehrere Dateien/Module betroffen · Design-/Architekturentscheidung nötig · mehrere abhängige Teilaufgaben · vager oder mehrdeutiger Prompt · Bug-Ursache unbekannt · Fehlumsetzung wäre teuer.

Sonst: Skill nicht ausführen, kein `.intent/`-Ordner, direkt umsetzen (nur offensichtliche Erkennungsfehler still korrigieren). Ohne Codebase: Schritte 1, 3, 5, 6 ohne Subagents. Im Zweifel: nicht komplex.

## Fortschritt sichern

Lege `.intent/<YYYYMMDD-HHMM>-<slug>/` an und schreibe jeden Schritt sofort als Datei (`raw.md`, `findings-*.md`, `enhanced.md`). Existiert für den Auftrag schon ein Ordner, setze dort fort.

## Ablauf

**1. Prompt lesen (ohne Code).** Rohprompt unverändert nach `raw.md`. Offensichtliche Erkennungsfehler (Homophone, Fach-, Datei-, Funktionsnamen) korrigieren und protokollieren. Dann Intent-Leiter: Oberfläche (wörtlich) → Ziel (welches Problem verschwindet) → Zweck → Erfolgskriterium. 2 bis 3 konkurrierende Hypothesen, offene Fragen für die Subagents notieren.

**2. Codebase parallel erkunden.** Alle Subagents (`Explore`, read-only, max. 6) in **einer** Nachricht starten. Jeder bekommt bereinigten Prompt, Hypothesen und seine Fragen:

| Rolle | Auftrag |
|---|---|
| Kartograf | Stack, Struktur, Konventionen, `CLAUDE.md`/`AGENTS.md` |
| Tatort | Symbole aus dem Prompt auflösen, betroffener Code, vorhandene ähnliche Implementierungen, Aufrufer (Blast Radius) |
| Archivar | `git log`/`blame`, TODO/FIXME, Docs, ADRs, Issues; wurde etwas begonnen oder zurückgenommen? |
| Prüfer | Tests, Typen, Linter, CI, Build; wie wird "fertig" verifiziert, was bricht leicht? |

In kleinen Repos Rollen zusammenlegen, in Monorepos Tatort pro Paket splitten. Berichte nach `findings-<rolle>.md`: nur Fakten mit `Pfad:Zeile`, "nicht gefunden" ausdrücklich, keine Empfehlungen, ca. 300 Wörter, Konfidenz je Antwort (sicher/wahrscheinlich/unklar).

Danach **Divergenzliste**: Stellen, an denen Berichte sich widersprechen oder verschiedene Lesarten stützen. Prüfe sie zuerst selbst an der Quelle.

**3. Synthese.** Hypothesen gegen Evidenz abgleichen, die **kleinste Interpretation** wählen, die das Ziel erfüllt. Annahmenliste: Evidenz (`[Prompt]`/`[Code]`/`[Inferenz]`/`[User]`), Konfidenz, "wenn falsch".

*Nachfragen nur wenn:* (a) mehrere Lesarten gleich plausibel sind und zu spürbar anderer Umsetzung führen, (b) eine Divergenz auch nach Nachlesen offen bleibt, oder (c) die Umsetzung schwer umkehrbar ist (Migration, Löschen, API-Bruch, Veröffentlichen) und eine Annahme nur mittlere/niedrige Konfidenz hat. Sonst entscheiden und dokumentieren.

*So:* `AskUserQuestion`, ein gebündelter Aufruf, max. 4 Fragen, wichtigste zuerst. Optionen sind die konkreten Lesarten/Befunde (2 bis 4, kurze Labels, kein "Sonstiges"), deine Empfehlung zuerst mit `(Recommended)`. Jede Frage steht für sich: Dateien/Module beim Namen nennen, bei Divergenzen Befund mit `Pfad:Zeile`. Nie fragen, was im Code steht. Antworten als `[User]` eintragen, nicht erneut fragen.

*Kein Antwortkanal* (unbeaufsichtigt, keine Antwort): bei (c) Reversibles vorbereiten, offene Entscheidung in `enhanced.md` benennen, vor dem irreversiblen Schritt stoppen. Bei (a)/(b) die konfidenteste bzw. quellengestützte Lesart wählen und als ungeklärt markieren.

**4. Gegenprüfung.** Frischer Subagent bekommt nur Rohprompt und Entwurf, nicht deine Herleitung. Er sucht Scope Creep, Widersprüche zum Wortlaut, als Fakt getarnte Annahmen, übersehene Lesarten. Berechtigtes einarbeiten, Verworfenes mit einem Satz begründen.

**5. `enhanced.md`** (ca. eine Seite, nie länger als nötig):

```markdown
# Enhanced Prompt
## Ziel
## Auftrag            (konkret, in Umsetzungsreihenfolge)
## Kontext & Muster   (nur Relevantes, mit Pfad:Zeile; Konventionen, Wiederverwendbares)
## Nicht-Ziele
## Annahmen           (| Annahme | Evidenz | Konfidenz | Wenn falsch |)
## Fertig, wenn       (ausführbare Verifikation)
## Korrigierte Erkennungsfehler
## Original           (unverändert)
```

**6. Umsetzen** gegen `enhanced.md`, Nicht-Ziele einhalten. Kippt neue Evidenz eine Annahme, `enhanced.md` mit Vermerk anpassen statt still abweichen.

**7. Bericht** in 3 bis 5 Zeilen: Verständnis des Prompts (falls abweichend von der Oberfläche), wichtigste Annahmen/Abweichungen, gestellte Fragen, Ort von `enhanced.md`.

## Verbote

- Keine Features aus Vermutung, kein "nebenbei" Refactoring oder Umbenennen.
- Keine Fakten über den Code aus dem Gedächtnis, alles stammt aus Berichten oder eigenem Lesen.
- Kein Fragenkatalog und keine Rückfrage zur Verantwortungsabgabe: Ist eine Annahme gut belegt, entscheide.
- Widersprechende Subagent-Berichte nie ungeprüft übernehmen.
