# Rolle: Administration

**Kurz gesagt:** Die Administration darf alle Bereiche der Website verwalten
und hilft anderen Rollen bei Problemen. Bei der Anmeldung wird nach dem
Kennwort zusätzlich ein Sicherheitscode per E-Mail benötigt.

## Wo beginne ich?

`https://wp-native.msk.at/wp-admin/` öffnen. Für die häufigsten Aufgaben links
**MSK-Verwaltung** wählen.

## Laufende Aufgaben

- Seiten, Navigation, Galerie, Medien und globale Einstellungen pflegen;
- Benutzer anlegen, sperren und die kleinste passende Vereinsrolle vergeben;
- Mitglieder-Stammdaten über **MSK-Verwaltung → Mitglieder** suchen,
  anlegen und bearbeiten; der Umbau ab 2.7.0 ergänzt feste Status/Arten,
  Austritt, Wiederaufnahme, Kontoaktionen und geprüfte Löschung. Siehe
  [Mitglieder verwalten](Mitglieder-verwalten) (auf der Testdomain veröffentlicht);
- Redaktion und Vorstand bei Freigaben unterstützen;
- Rechtstexte und Datenschutzangaben nach Funktionsänderungen erneut prüfen;
- Fehler- und Sicherheitsmeldungen untersuchen;
- den vorbereiteten [E-Mail-Weg für interne Mitteilungen](Mailimport-noch-nicht-aktiv)
  erst nach Sicherung, Einrichtung und Funktionstest freigeben.

## Vor risikoreichen Änderungen

1. Zielgrenze auf `wp-native.msk.at` prüfen.
2. Eine vollständige Sicherung von Website, Datenbank und privaten Dateien
   erstellen und kontrollieren.
3. Die passende technische Schritt-für-Schritt-Anleitung unter `docs/`
   verwenden.
4. Änderungen testen und erst danach freigeben.

Plugins, Theme, Serverregeln, Zwei-Faktor-Pflicht, private Speicherpfade,
Cronjobs und Rechtstexte nicht als spontane Redaktionsänderung behandeln.

## Digitale Hangar-Vorschau

Nur Administratoren können die Vorschau im Portal oder über **MSK-Verwaltung**
öffnen. Reale Einladungen, Hangar-Mails, Mitgliederzugriff und öffentliche
Inhalte sind weiterhin deaktiviert. Siehe
[Digitaler Hangar – Administratorvorschau](Digitaler-Hangar-Administratorvorschau).

## Was nicht nebenbei geändert werden darf

Suchmaschinenfreigabe, Hauptdomain, öffentliche Gastdokumente, Mailimport und
Mitglieder-/Hangarfreigaben benötigen jeweils eine ausdrückliche Entscheidung
und vorher eine Sicherung. Eine Änderung auf GitHub aktualisiert nicht
automatisch die Website beim Webhoster.
