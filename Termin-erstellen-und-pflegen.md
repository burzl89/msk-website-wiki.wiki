# Termin erstellen und pflegen

Termine sind für alle Besucher sichtbar. Redaktion, Vorstand und Administration
können sie eintragen.

## Neuen Termin eintragen

1. `https://wp-native.msk.at/wp-admin/` öffnen und anmelden.
2. **MSK-Verwaltung → Termin hinzufügen** wählen.
3. Den Namen des Termins als Titel eingeben, zum Beispiel
   „Sommerfest 2026“.
4. Bei Bedarf ausführliche Informationen in das große Textfeld schreiben.
5. Unter **Termindetails** die Terminart **Einzeltermin** wählen und Beginn und Uhrzeit eintragen, zum Beispiel
   `20.09.2026, 10:00`.
6. Optional Ende, **Ganztägiger Termin**, Ort, Kurztext und weiterführenden Link
   erfassen.
7. Prüfen, dass das Ende nach dem Beginn liegt.
8. **Vorschau** kontrollieren und anschließend **Veröffentlichen** wählen.
9. Danach auf der Website **Termine** öffnen.

Der Kurztext erscheint in der Terminübersicht. Der nächste Termin steht bei den
kommenden Terminen immer zuerst.

Redaktion kann eigene Termine pflegen; Vorstand und Administration können auch
Termine anderer Bearbeiter korrigieren.

## Wöchentliche Terminserie

Für einen regelmäßigen Frühschoppen genügt ein Termin, nicht ein Beitrag pro Sonntag:

1. Einen Termin anlegen oder öffnen und unter **Termindetails → Terminart**
   **Wöchentlich** wählen.
2. **Beginn** auf das erste tatsächliche Auftreten setzen, zum Beispiel
   Sonntag, `20.09.2026, 09:00`. Daraus ergeben sich Wochentag und Uhrzeit aller
   Wiederholungen. Alle Zeiten gelten in Europa/Wien; bei Sommer-/Winterzeit
   bleibt die lokale Uhrzeit gleich.
3. Das optionale **Ende** bezeichnet nur das Ende des ersten Auftretens,
   etwa `20.09.2026, 12:00`. Ein Auftreten muss kürzer als eine Kalenderwoche
   sein. Das Ende ist nicht das Serienende.
4. Optional ein **Serienende** als Datum eintragen. Die Serie gilt bis
   einschließlich dieses Wiener Datums. Leer bedeutet ohne festes Serienende.
5. Vorschau prüfen und veröffentlichen oder aktualisieren.

Die veröffentlichte Serie steht unter **Regelmäßige Termine** zwischen kommenden
und vergangenen Terminen, auch wenn der erste Sonntag bereits vorbei ist.
Die Karte und Detailseite nennen beispielsweise „Jeden Sonntag ab 09:00 Uhr“
und zusätzlich den Serienbeginn und ein vorhandenes Serienende. Noch nicht
begonnene Serien werden mit ihrem Beginn angekündigt. Nach dem Serienende
verschwindet die Serie aus der regelmäßigen Übersicht; ihre Detailseite bleibt
erreichbar. Serien stehen nicht zusätzlich in den Einzelterminlisten.
Auf der Startseite wird separat das nächste konkrete Auftreten angekündigt.
Bestehende Termine bleiben Einzeltermine.

Bei der Umstellung zurück auf **Einzeltermin** werden Wiederholung und
Serienende entfernt; Beginn und Ende bleiben als Einzeltermindaten erhalten.
Ungültige Termindetails werden nicht übernommen; ein Hinweis bittet um Korrektur,
vorhandene Termindetails bleiben erhalten. Titel und normaler Seiteninhalt werden
unabhängig davon durch WordPress gespeichert.

Monatliche Regeln und einzelne ausgefallene oder verschobene Sonntage sind in
dieser ersten Stufe nicht verfügbar. Für eine Absage der gesamten Serie die
Veröffentlichung beenden oder das Serienende setzen. Einzelne Ausnahmen bitte
nicht durch eine zweite wöchentliche Serie abbilden.

## Termin ändern oder absagen

1. In WordPress links **Termine** öffnen.
2. Den gewünschten Termin anklicken.
3. Datum, Text oder Ort ändern.
4. Bei einer Absage das Wort **Abgesagt:** an den Anfang des Titels setzen und
   den Grund kurz im Text erklären.
5. Rechts oben **Aktualisieren** wählen und die öffentliche Seite prüfen.

Einen Termin nur löschen, wenn er irrtümlich angelegt wurde. Abgesagte Termine
sind für Mitglieder meist weiterhin wichtige Informationen.

## Woran erkenne ich, dass es geklappt hat?

Ein **Einzeltermin** steht auf `/termine/` beim richtigen Datum. Die nächste
Veranstaltung erscheint zusätzlich auf der Startseite unter **Nächste Termine**.

Eine **wöchentliche Serie** steht auf `/termine/` unter **Regelmäßige Termine**
mit dem richtigen Wochentag, der Uhrzeit und dem Serienbeginn sowie einem
gegebenenfalls gesetzten Serienende. Sie erscheint nicht zusätzlich in den
Einzelterminlisten. Auf der Startseite steht unter **Nächster regelmäßiger Termin**
das nächste konkrete Auftreten der zeitlich nächsten Serie, nicht ihr erstes Datum.

Die Startseite zeigt höchstens zwei Karten: **Nächste Veranstaltung** und
**Nächster regelmäßiger Termin**. Ohne Eintrag in einer Kategorie gibt es keine
leere Karte; **Alle Termine** führt weiterhin zur gesamten Übersicht.
Mit eingetragenem Ende bleibt ein heutiger oder mehrtägiger Termin bis zu
diesem Ende sichtbar. Ohne Ende lautet die Anzeige am Wiener Auftretenstag
**Heute ab …**; das behauptet keine Laufzeit. Danach folgt bei Serien die
nächste Woche. Bei mehrtägigen Serien darf das letzte Auftreten noch nach dem
Serienende enden; das Serienende begrenzt den letzten Beginn.
