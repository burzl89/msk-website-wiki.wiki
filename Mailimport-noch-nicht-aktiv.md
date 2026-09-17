# Interne Mitteilung per E-Mail vorbereiten

> **Aktueller Stand:** Die Funktion ist im Programm vorbereitet, aber beim
> Webhoster noch nicht eingeschaltet. Das Postfach und der automatische Abruf
> fehlen noch. Bis zur ausdrücklichen Freigabe werden interne Mitteilungen über
> **MSK-Verwaltung → Interne Mitteilung** erstellt.

## Was diese Funktion macht

Eine E-Mail an `news@msk.at` kann später einen **Entwurf** für eine interne
Mitteilung anlegen:

- Der Betreff der E-Mail wird zum Titel.
- Der Text der E-Mail wird zum Inhalt.
- Der Entwurf ist zunächst für Mitglieder unsichtbar.
- Vorstand oder Administration prüft ihn und veröffentlicht ihn anschließend
  von Hand.

Diese Funktion erstellt **keine öffentliche Neuigkeit** unter „Neuigkeiten & Berichte“.
Öffentliche Neuigkeiten werden weiterhin direkt in WordPress erstellt. Dadurch
kann eine E-Mail niemals versehentlich sofort öffentlich erscheinen.

## Wer darf den E-Mail-Weg verwenden?

Nur einzeln freigeschaltete Personen aus Vorstand oder Administration. Die
Absenderadresse muss genau mit der E-Mail-Adresse des persönlichen
Website-Zugangs übereinstimmen.

Mitglieder, Redaktion und nicht ausdrücklich freigeschaltete Absender können
über diesen Weg keine Mitteilung anlegen. Zugangsdaten und Sicherheitscodes
werden niemals per E-Mail mitgeschickt.

## So funktioniert es nach der Freigabe

1. Vom persönlich freigeschalteten E-Mail-Konto eine neue Nachricht erstellen.
2. Als Empfänger genau `news@msk.at` eintragen.
3. Einen kurzen, verständlichen Betreff schreiben. Er wird zum Titel.
4. Nur den gewünschten Mitteilungstext in die Nachricht schreiben. Keine
   Anhänge, Bilder oder vertraulichen Zusatzdateien mitschicken.
5. E-Mail absenden.
6. Der automatische Abruf prüft später ungefähr alle fünf Minuten auf neue
   Nachrichten. Vorstand und Administration können zusätzlich unter
   **MSK-Verwaltung** die Schaltfläche **E-Mails manuell als Entwürfe abrufen**
   verwenden.
7. In WordPress links **Interne Mitteilungen** öffnen und den neuen Entwurf
   auswählen.
8. Titel und Text kontrollieren. Bei Bedarf Signatur oder Antworttext entfernen
   und **Wichtig hervorheben** beziehungsweise **Gültig bis** einstellen.
9. Vorschau prüfen und erst danach **Veröffentlichen** wählen.
10. Im Mitgliederbereich unter `/intern/` kontrollieren, ob die Mitteilung
    richtig angezeigt wird.

## Woran erkenne ich, dass es geklappt hat?

Nach dem Abruf steht die E-Mail als **Entwurf** unter **Interne Mitteilungen**.
Sie ist noch nicht im Mitgliederbereich sichtbar. Erst nach der manuellen
Veröffentlichung erscheint sie dort.

Beim manuellen Abruf zeigt WordPress eine kurze Zusammenfassung, zum Beispiel
„Mail-Abruf: 2 Entwürfe, 0 übersprungen.“

## Was wird aus Sicherheitsgründen nicht übernommen?

- Anhänge und angehängte E-Mails;
- Bilder, Trackingelemente und Inhalte, die erst aus dem Internet geladen
  würden;
- Nachrichten, bei denen `news@msk.at` nicht als Empfänger eingetragen ist;
- Nachrichten von nicht freigeschalteten Absendern;
- Nachrichten ohne brauchbaren Text oder mit mehr als 2 MB;
- eine bereits verarbeitete Nachricht ein zweites Mal.

Pro Abruf werden höchstens zehn Nachrichten geprüft. Fehlerprotokolle enthalten
keinen Nachrichtentext und keine Zugangsdaten.

## Wenn kein Entwurf erscheint

1. Nicht mehrfach dieselbe Nachricht senden.
2. Prüfen, ob von der freigeschalteten Adresse an genau `news@msk.at` gesendet
   wurde.
3. Unter **Interne Mitteilungen** nach vorhandenen Entwürfen suchen.
4. Die Administration mit Zeitpunkt, Absenderadresse und Ergebnis des manuellen
   Abrufs informieren. Keine Kennwörter oder Sicherheitscodes mitschicken.

Die technische Einrichtung darf nur die Administration nach
`docs/MAIL-IMPORT-RUNBOOK.md` und nach einer vollständigen Sicherung vornehmen.
