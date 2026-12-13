# Arbeitsprobe: Breeze spricht

## Worum es geht

Brera betreibt Serviced Apartments in mehreren Häusern. Für die Steuerung der Reinigung bauen wir **Breeze**, unser eigenes Housekeeping-System. Viele Reinigungskräfte sprechen wenig Deutsch, und manche lesen nicht sicher. Deshalb soll Breeze mit ihnen **sprechen**, in ihrer Sprache, und sie antworten per Sprache.

Drei Rollen arbeiten damit:

- **Reinigungskraft** (beim Reinigungsdienstleister angestellt): hört ihre Aufgaben und meldet per Sprache.
- **Vorarbeiter** (ebenfalls beim Dienstleister): muss wissen, wer welches Apartment macht und was noch offen ist.
- **Haus-Manager** (bei Brera): verantwortet das Haus und kümmert sich um Schäden.

Der Dienstleister ist eine andere Firma als Brera. Nicht jede Rolle soll alles sehen.

## Ausgangslage

`data/tagesplan.json` enthält den Tagesplan für ein Haus: ein Vorarbeiter, zwei Reinigungskräfte, sechs Apartments. Alle Daten sind erfunden. Tu so, als wäre heute der 10.12.2026.

## Zeitrahmen

Plane **höchstens 2 Stunden** ein, dazu etwa 15 Minuten für das Video. Unfertig ist in Ordnung. Setz Prioritäten und schreib auf, was du als Nächstes tun würdest.

## Muss

1. **Aufgaben anhören.** Die Reinigungskraft wählt auf dem Handy ihren Namen oder ihr Bild (kein Passwort) und ihre Sprache über Flaggen oder Symbole. Auf Knopfdruck hört sie **nur ihre** Aufgaben, in einer sinnvollen Reihenfolge: Wo heute Gäste anreisen, wird zuerst gereinigt. Deutsch und eine weitere Sprache genügen. Dieser Teil muss ohne Lesen bedienbar sein.
2. **Per Sprache melden.** Sie sagt „101 ist fertig“ oder „Im Bad von 204 tropft der Wasserhahn“. Die App erkennt das Apartment und unterscheidet „erledigt“ von „Schaden“. Vor dem Speichern hört sie eine kurze Bestätigung in ihrer Sprache. Ein Schaden wird als Ticket **auf Deutsch** gespeichert, zusammen mit dem Originaltext.
3. **Übersicht nach Rolle.** Eine einfache Seite mit Rollenauswahl, ohne Login. Der Vorarbeiter sieht, wer welches Apartment macht und was offen ist. Der Haus-Manager sieht zusätzlich die Schadens-Tickets.
4. **Ein Startbefehl.** Die App startet mit einem Befehl, am liebsten `docker compose up`.
5. **Support-Ticket (nur Text).** Die Rezeption schreibt dir um 7:40 Uhr:

   > „Breeze spricht seit heute früh nicht mehr, das Reinigungsteam steht hier und weiß nicht, welche Zimmer zuerst dran sind.“

   Schreib in `SUPPORT.md` die Antwort, die du wirklich verschicken würdest, auf Deutsch. Darunter in Stichpunkten, was du technisch der Reihe nach prüfst.

## Kann (Bonus)

- weitere Sprachen
- Originalaufnahme am Ticket speichern
- Offline-Verhalten wirklich umsetzen

Wer nichts davon macht, hat keinen Nachteil.

## Darf vereinfacht werden

- **Spracherkennung und KI dürfen gemockt sein**, zum Beispiel mit einem Textfeld oder festen Beispielsätzen. Schreib dazu, was echt ist und was nicht. Die kostenlose Sprachausgabe und Spracherkennung des Browsers reichen völlig.
- **WLAN-Ausfall im Keller:** Ein Konzept in der README genügt.
- Login, Datenbank und Design dürfen einfach bleiben.

## Wie du arbeitest

Wir arbeiten KI-first und mit Claude Code. Bitte nutze für die Aufgabe ebenfalls **Claude Code**, keinen anderen Coding-Agenten. Uns interessiert, wie du ihn führst. Leg dazu `KI-PROTOKOLL.md` an: 5 bis 10 Zeilen mit deinen wichtigsten Anweisungen und den Stellen, an denen du korrigiert hast.

Den Stack wählst du. Bei uns laufen TypeScript und React. Wenn du etwas anderes nimmst, sag kurz, warum.

## Was in deine README gehört

- wie man die App startet
- welche Sprach- und KI-Dienste du nutzt oder nutzen würdest und warum, in zwei Sätzen, auch zu Kosten und Datenschutz
- welche Rolle was sehen darf und warum, in drei Zeilen
- was passiert, wenn der Sprach- oder KI-Dienst oder das WLAN ausfällt, und wie die Reinigungskraft dann weiterarbeitet
- was du als Nächstes tun würdest

## Worauf wir achten

- **Arbeit mit dem KI-Agenten:** klar zerlegt, geprüft, korrigiert, und du kannst den Code erklären.
- **Pragmatik:** Der Ablauf funktioniert von Anfang bis Ende, nichts ist überbaut.
- **Bedienbarkeit:** Eine Reinigungskraft kommt ohne Lesen zurecht, mit einer Hand am Handy.
- **Betrieb und Support:** Die App startet auf Anhieb, Ausfälle sind bedacht, und die Rezeption versteht deine Antwort.
- **Datenlogik:** Reihenfolge, Zuordnung und Rollentrennung stimmen.
- **Deutsch:** Video und Support-Antwort klingen wie im Arbeitsalltag.

## Abgabe

1. Leg über „Use this template“ ein **privates** Repo an. Bitte keinen Fork, denn Forks sind öffentlich.
2. Lade uns als Collaborator ein. Den GitHub-Account dafür nennen wir dir per Mail.
3. Nimm ein Video von **höchstens 3 Minuten auf Deutsch** auf. Zeig die App, mach eine Meldung und erkläre eine Entscheidung, auf die du stolz bist, und eine, die du mit mehr Zeit anders treffen würdest.
4. Antworte bis zur Frist aus unserer Mail mit den Links zu Repo und Video.

Fragen beantworten wir gern. Schreib uns einfach auf die Mail.

## Hinweise

- Nutze keine echten personenbezogenen Daten und nur eigene Testkonten. Außer Claude Code brauchst du keine kostenpflichtigen Dienste.
- Deine Abgabe gehört dir. Wir nutzen sie nur, um deine Bewerbung zu bewerten, und setzen sie nicht in unseren Produkten ein.
- Nach Abschluss des Verfahrens löschen wir unsere Kopien und entfernen unseren Zugang.
- Die Vorlage darfst du für diese Arbeitsprobe frei verwenden.
