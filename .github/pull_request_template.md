<!-- GENERIERT aus standard/engineering/rules.yml mit tools/engineering/km.py generate — nicht von Hand ändern. -->

## Absicht
<!-- Ein Satz: was nach dem Merge gilt. Copilot prüft den PR gegen Absicht, Abnahmekriterien und Nicht-Ziele
     (km-review), review-gate warnt, wenn einer der vier Abschnitte fehlt. -->

## Abnahmekriterien
<!-- Prüfbare Aussagen, je eine Zeile; jede ist durch einen Test, eine Messung oder einen Lauf belegt. -->

## Nicht-Ziele
<!-- Was dieser PR bewusst nicht tut. -->

## Verworfene Wege
<!-- Welche Alternative verworfen wurde und warum; „keine“, wenn es keine gab. -->

## Warum
<!-- Ein bis zwei Sätze: welches Problem. Titel = Conventional-Commit-Betreff mit genau einem Ticket-Schlüssel des Repo-Teams
     in Klammern am Ende, z. B. fix(contact): Mail-Domain prüfen (KUL-412) (KM-30). Weitere Tickets je eine Zeile
     „Related to <Schlüssel>“; nie Fixes, Closes, Part of oder ref, nie einen OPS-Schlüssel. -->

## Was
<!-- Die Änderung in wenigen Sätzen. Generierte Dateien: mit welchem Befehl erzeugt. Eintrag in CHANGELOG.md
     (Definition of Done), auch in einem Contract-change. -->

## Wie geprüft
<!-- Befehle, Messungen, Bilder. Tests, die vor der Änderung rot waren. -->

## Risiko und Rückweg
<!-- Was kann schiefgehen, wie wird zurückgerollt. Neue Grenze? Dann Link auf docs/threat-model/… (KM-24). -->

## Review-Liste
- [ ] 1 Grenzen · 2 Logik · 3 Vollständigkeit und Zeit · 4 Fehlerpfade · 5 Außenwirkung und Logs
- [ ] 6 Prüfer · 7 Browser · 8 Abgeleitetes und Doku · 9 Sicherheit und Lieferkette · 10 Handwerk und Prozess
<!-- Details: review-checklist.md der Engineering-Norm -->

## Herkunft
<!-- Behebt dieser PR einen Fehler aus einem früheren PR? Dann eine Zeile: Regression-Of: <repo>#<pr> -->

## Ausnahmen
<!-- Jede neue Umgehung (skip, eslint-disable, @ts-expect-error, Snapshot-Update) in der Form: KM-26: <Grund> (<Ticket>), bis JJJJ-MM-TT -->
