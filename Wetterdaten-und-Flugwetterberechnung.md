# Wetterdaten und Flugwetterberechnung

Die Wetterseite soll helfen, die Bedingungen am Platz zu verstehen. Sie verbindet
Stationsmeldungen, Wettermodell und daraus berechnete Kennzahlen. Diese Anleitung
erklärt den implementierten Stand vom **13. September 2026**, Methode **1.0.5**.
Die anschließende Live-Veröffentlichung ist gesondert im Releaseprotokoll dokumentiert.
Die MSK-Bewertungsgrenzen sind experimentell und können nach Erprobung geändert
werden. Eine Bewertung ist keine Betriebs- oder Flugfreigabe.

## 1. So liest man die Seite

Unter [Wetter am Flugplatz](https://wp-native.msk.at/wetter/) stehen Wind,
Thermikpotenzial, beobachtete Entwicklung, Modellausblick und Wetterhinweise.
„Warum diese Bewertung?“ öffnet die Windgründe. „Thermik im Detail“ zeigt die
Rechengrundlagen der ausgewählten Modellstunde. Eine Stunde kann über den Balken
oder die Stundenauswahl gewählt werden. „Höhenprofil & Berechnung“ enthält das
Temperatur-/Luftpaketdiagramm sowie Tabellen mit den verfügbaren Höhenwerten.

Die Thermikübersicht orientiert sich an der nächsten verfügbaren Modellstunde,
ersatzweise an einer noch laufenden Stunde. Um beispielsweise 20:40 Uhr kann sie
deshalb **21:00 Uhr** zeigen. Die angezeigte Stunde steht ausdrücklich dabei.
Nachts sind **0 W/m²** und „unzureichendes Potenzial“ gültige Ergebnisse. Das
bedeutet nicht, dass sämtliche Profilwerte fehlen. Zum Nachmittagsvergleich eine
frühere Stunde auswählen: Diese ist als vergangene Modellstunde gekennzeichnet,
sie ist keine nachträglich gemessene Thermik.

„Messwerte & Verlauf“ enthält 24 Stunden, 7 Tage, 30 Tage und 1 Jahr mit
Messgrößenwahl, Ablesefunktion und Tabelle. Das ist **Stationshistorie**. Der
stündliche Thermikverlauf des heutigen Tages ist ein **Modellergebnis** und
kein mehrjähriges Thermik-Messarchiv.

## 2. Woher stammen die Daten?

| Kennzeichnung | Bedeutung | Beispiele |
| --- | --- | --- |
| Station | Vom Stationssystem gemeldeter Wert oder daraus berechnete Größe | Temperatur, Windmittel, gemeldete Böenspitze, beobachteter Richtungsbereich |
| Modell | Wetterprognose oder Rechnung aus einem zusammengehörenden Modellprofil | Höhenprofil, Strahlungsprognose, Thermal Index, Thermikpotenzial |
| Schätzung | Ersatzannahme ist ausdrücklich nötig | Böen-Seitenwind mit der Richtung einer Stationsmeldung |

Stationsquelle ist **AWEKAS 23888, Neunkirchen Mollram**. Die öffentliche
Stationsseite nennt 366 m Höhe. Das bestätigt eine hinterlegte Höhenangabe,
aber weder Vermessung noch Sensoraufstellung oder Messmittelung.
[Quelle: AWEKAS-Station](https://www.awekas.at/de/instrument.php?id=23888).

Temperatur, Feuchte, relativer Luftdruck, Wind, Böe, Richtung, Niederschlag,
Regenrate, Solarstrahlung und UV werden aus der Stationsantwort übernommen,
soweit gültig vorhanden. Auch Stations-Taupunkt, Windchill und Feuchtkugeltemperatur
werden als bereits gelieferte Größen übernommen; die Website berechnet diese
Stationswerte nicht mit einer eigenen neuen Formel. Fehlt ein Sensorwert, wird
kein Ersatzmesswert erfunden.
[Implementierung: Stationsadapter](https://github.com/burzl89/msk-wordpress-native/blob/f49cb6a970b0907714ceeed61c7cd77ed7872b4f/wordpress/wp-content/plugins/msk-core/includes/class-msk-core-weather-data.php).

Modellquelle ist **DWD ICON über Open-Meteo**, explizit `icon_seamless`.
Open-Meteo verbindet hierfür ICON-Produkte. MSK verwendet stündliche Werte,
sieben Prognosetage, Oberflächenwerte und Druckflächenprofile. Druckflächen sind
keine festen Höhen über dem Platz; ihre geopotenziellen Höhen werden mitgeliefert.
Niveaus können interpoliert sein. Die gelieferte Geländehöhe wird als
Provider-Gelände geführt, nicht als vor Ort gemessene Platzhöhe.
[Quelle: Open-Meteo ICON-Dokumentation](https://open-meteo.com/en/docs/dwd-api).

Die Datenerfassung erledigt der bestehende Collector. Modellabrufe erfolgen
normalerweise stündlich. Seitenbesuche und REST-Leseaufrufe verwenden vorhandene
Daten und lösen **keine Abfrage beim Wetterprovider** aus. Die Bewertung wird
lesend mit der aktuellen Zeit neu berechnet, damit ein alter Stand nicht
unbegrenzt als aktuell erscheint. Stations- und Modellprobleme bleiben getrennt.

### Messfenster und Übertragung sind verschiedene Takte

Für die eingesetzte Station sind das **12-Sekunden-Windmittel** und die
**höchste Böenmeldung aus demselben 12-Sekunden-Fenster** vom Nutzer bestätigt.
Diese beiden Messdefinitionen stammen aus dieser Bestätigung. Das offizielle
Bresser-Handbuch belegt für den 7-in-1-Sensor ein **RF-Übertragungsintervall von
12 Sekunden**, aber an dieser Stelle keine 12-Sekunden-Mittelungs- oder
Böendefinition. Aus dem Funktakt allein werden die Messfenster deshalb nicht
abgeleitet.
[Offizielles Handbuch, Abschnitt 7-IN-1 FUNKSENSOR, gedruckte Seite 33 / PDF-Seite 72](https://www.bresser.com/media/1a/74/14/1681197587/Manual_WSX3001000000_WIFI-Weather-Station-Pro-7in1_en-de_BRESSER_v042023b.pdf#page=72).

| Takt / Zeitfenster | Bestätigter oder geplanter Wert | Was daraus folgt |
| --- | --- | --- |
| Windmittel und Böenfenster der Station | Je 12 Sekunden, Nutzerbestätigung | Bedeutung der beiden empfangenen Windgrößen |
| Sensor → Basisstation per Funk | 12 Sekunden, Handbuch | Übertragungstakt; kein eigenständiger Beleg der Mittelung |
| Stationsupload → AWEKAS | 15 Sekunden laut bereitgestellter Stationsbeschreibung; aktuelle Konsoleneinstellung nicht aus API bestätigt | Nicht gleichbedeutend mit vollständiger Übermittlung jedes Sensorfensters |
| MSK-Collector → AWEKAS-API | Eingestellt alle 30 Sekunden: Minutenlauf mit zweitem Slot nach 30 Sekunden | Die API kann trotzdem nur einen neuen Stationszeitstempel pro Minute liefern |
| Browser → vorhandene MSK-Auswertung | Etwa alle 30 Sekunden bei sichtbarer Seite | Liest gespeicherte Daten; fragt keinen Wetterprovider ab |

Bei den gezielten Abrufen am **12.09.2026** wurde trotz zweier erfolgreicher
Abrufslots pro Minute derselbe Stationszeitstempel innerhalb dieser Minute
beobachtet; er wechselte erst minütlich. Das ist ein beobachteter Betriebsstand,
keine Zusicherung, dass die API dauerhaft genau diesen Takt liefert.

Ein API-Abruf zählt nicht automatisch als neue Stationsmessung. Wiederholte
Antworten mit demselben Stationszeitstempel erzeugen keine zusätzlichen
Messfenster. Die Folge aus 12-Sekunden-Quellfenstern, 15-Sekunden-Upload und
30-Sekunden-Abrufen darf deshalb **nicht als lückenlose Sensoraufzeichnung**
ausgegeben werden. Seit Methode 1.0.1 kennzeichnet MSK den bestätigten Betrieb mit
**„Messdefinitionen bestätigt · lückenhafte Stichprobenfolge“**. Ein höheres
Datenalter oder fehlende Werte bleiben zusätzlich als veraltet bzw. nicht
beurteilbar sichtbar.

## 3. Einheiten, Zeit und Datenqualität

Im neuen Rechenkern gelten Wind in m/s, Temperatur in Kelvin, Druck in Pascal
und Höhe in Metern. Die Anzeige wandelt beispielsweise `m/s × 3,6` in km/h
und `K − 273,15` in °C um. Zeitstempel sind intern UTC-Sekunden; die Anzeige
verwendet `Europe/Vienna`, einschließlich Sommerzeit und örtlichem Kalendertag.

Eine Kennzahl enthält Wert, Einheit, Zeitfenster, Herkunft, Qualitätsstatus,
Berechnungsgrund, Methoden- und Regelversion. **Unbekannt ist nicht null:**
Ein Strich oder „nicht beurteilbar“ bedeutet fehlende Grundlage; die Zahl 0
bedeutet ein tatsächlich vorhandenes Nullergebnis.

| Status | So ist er zu verstehen |
| --- | --- |
| Aktuell | Die technische Grundlage erfüllt die Anforderungen dieser Kennzahl. Das beweist keine vollständige Sensorkalibrierung. |
| Eingeschränkt beurteilbar | Werte sind verwendbar, aber Definitionen, Modellauflösung oder Annahmen begrenzen die Aussage. Thermikmodellwerte sind grundsätzlich experimentell. |
| Veraltet | Das zulässige Datenalter ist überschritten; ein vorhandener Zahlenwert kann noch als alter Stand erkennbar sein. |
| Nicht beurteilbar | Die Größe kann aus den vorliegenden Daten nicht ausreichend bestimmt werden. |

Standardmäßig liegt die Frischegrenze der Stationsauswertung bei **180 Sekunden**,
die Ablaufgrenze bei **1.800 Sekunden**. Nach Überschreiten der Frischegrenze
gibt es keine aktuelle Windbelastungsstufe. Die übrige Messwertanzeige weist
veraltete Meldungen aus und blendet ihre Werte nach Ablauf aus. Der Modellausblick
und die Thermik werden nach **3 Stunden seit Abruf** als veraltet geführt;
nach **12 Stunden** wird dieser Modellstand nicht mehr ausgewertet. Abrufzeit
ist kein Beweis der Modelllaufzeit: Ein nicht gelieferter Modelllauf bleibt
unbekannt.

Stationsdaten werden feldweise auf gültige Zahlen und plausible technische
Bereiche geprüft. Zukunftsmeldungen werden nicht für die aktuelle Auswertung
verwendet. Identische Zeitstempel zählen einmal; widersprüchliche Duplikate
werden verworfen. Stundenimporte gehören zur Langzeithistorie und ersetzen
keine hoch aufgelösten Meldungen für die rollierenden Windfenster.

## 4. Windstärke und Böigkeit

### Zehnminutenfenster und Zeitgewichtung

Die aktuelle Bewertung verwendet die letzten **600 Sekunden**. Eine Meldung
gilt bis zur nächsten Meldung, höchstens jedoch **120 Sekunden** weiter. Ihre
gültige Dauer innerhalb des Fensters ist das Gewicht `Δt`. Damit wird ein
Wert bei unregelmäßiger Lieferung nicht allein deshalb stärker gewichtet,
weil er häufiger wiederholt wurde.

```text
Windmittel = Σ(vᵢ · Δtᵢ) / ΣΔtᵢ
Varianz    = Σ(vᵢ² · Δtᵢ) / ΣΔtᵢ − Windmittel²
CV         = √max(0, Varianz) / Windmittel
```

Es wird die **skalare Geschwindigkeit** gemittelt. Wind aus entgegengesetzten
Richtungen hebt die Geschwindigkeit daher nicht auf. Pro Feld werden Abdeckung,
größte unbedeckte Lücke, Anzahl eindeutiger Meldungen und gegebenenfalls zeitlich
getrennter Messfenster ausgewiesen. Geeignete Mittelwerte verlangen standardmäßig
**mindestens 80 % technische Abdeckung** und **höchstens 120 Sekunden größte Lücke**.
Diese Abdeckung entsteht aus der begrenzten Fortschreibung empfangener Werte;
sie ist kein Prozentsatz tatsächlich erfasster 12-Sekunden-Sensorfenster. Auch
100 % technische Abdeckung schließen ausgelassene Quellfenster nicht aus.
Ein separates Sensorabdeckungsprozent wird nicht erfunden.

Die Böenspitze ist das Maximum der **empfangenen** Böenmeldungen im passenden Fenster.
Bei ausgelassenen Quellfenstern kann die vollständige Sensorspitze höher
gewesen sein; die Anzeige garantiert nicht das Maximum aller Sensormessungen.
Die neueste Böe am Auswertezeitpunkt wird unmittelbar einbezogen. MSK rekonstruiert
keine Drei-Sekunden-Böe aus Minutenmeldungen.

```text
Bewerteter Böenaufschlag = Maximum(Böe_i − Wind_i), jeweils dieselbe Meldung
Fensterabstand = höchste empfangene Böe − Zehnminuten-Mittelwind
Gust-Faktor (Fenster) = höchste empfangene Böe / Zehnminuten-Mittelwind
```

Seit **Methode 1.0.2** bewertet die Böigkeit nur den **zeitgleichen Aufschlag**.
Wind und Böe müssen aus derselben Meldung und aus bestätigten identischen
Quellfenstern stammen, hier jeweils 12 Sekunden. Das Maximum dieser empfangenen
Paare ist der Bewertungswert. Fehlende oder widersprüchliche Paare (Böe kleiner
als Wind) werden verworfen. Auch gemeinsam sind mindestens 80 % technische
Abdeckung und höchstens 120 Sekunden Lücke nötig; getrennt ausreichende Kanäle
beweisen noch keine ausreichende Paarfolge. Ohne diese Grundlage bleibt der
Aufschlag unbekannt und wird nicht durch den Fensterabstand ersetzt.

**Korrigierter Fehler:** Bei gleichmäßig fallendem Wind konnte früher die ältere
Fensterspitze über dem inzwischen gesunkenen Mittel liegen und dadurch eine
Böigkeitsstufe auslösen. Wenn jede Meldung dieselbe Wind- und Böengeschwindigkeit
enthält, ist der zeitgleiche Aufschlag dagegen 0 km/h. Die Belastungsgrenzen
wurden bei dieser Korrektur nicht geändert.

Fensterabstand und Gust-Faktor bleiben **rein beschreibend**, ohne zusätzliche
Belastungsstufe. Beide können bei fallendem Mittelwind steigen. Die Werte beziehen
sich ausschließlich auf empfangene Meldungen; bei unvollständiger Übertragung
bleibt ein Hinweis sichtbar. Seit Methode 1.0.3 erzeugt die bekannte Stichprobenfolge allein keinen eingeschränkten Qualitätsstatus. Tatsächliche Ausfälle, fehlende Werte und Datenalter werden weiterhin bewertet. Die Meldungen rekonstruieren weder fehlende Böen noch
die vollständige Sensorverteilung. Bei Mittelwind unter **5 km/h** bleiben
Gust-Faktor und CV unbewertet. CV beschreibt Geschwindigkeitsschwankungen, keine
gemessene Luftfahrt-Turbulenz oder EDR.

Bei der bestätigten, aber lückenhaften Stichprobenfolge bleibt die zusätzliche
**Zweiminutenauswertung deaktiviert**. Zwei zeitlich getrennte Meldungen reichen
bei ausgelassenen Quellfenstern dafür nicht aus. Allgemein setzt diese Auswertung
eine nicht als unvollständig markierte Erfassung, bestätigte Quellfenster von
höchstens 120 Sekunden und mindestens zwei entsprechend zeitlich getrennte
Wind- und Böenmeldungen voraus. Diese Trennung beweist keine statistische
Unabhängigkeit.
[Implementierung: Windrechnung](https://github.com/burzl89/msk-wordpress-native/blob/main/wordpress/wp-content/plugins/msk-core/includes/class-msk-core-flight-wind.php).

### Vier Belastungsstufen

Die **höchste verwendbare Teilstufe** bestimmt den Windstatus; es gibt keine
Addition von fünf Risikopunkten. Vier zunehmend große Kreise zeigen die Stufen
gering, mäßig, hoch und sehr hoch. Erreichte Stufen sind gefüllt, übrige umrandet.

| Kennzahl | Gelb / Stufe 1 ab | Orange / Stufe 2 ab | Rot / Stufe 3 ab |
| --- | ---: | ---: | ---: |
| Mittelwind | 10 km/h | 20 km/h | 30 km/h |
| Gemeldete Böenspitze | 20 km/h | 30 km/h | 45 km/h |
| Zeitgleicher Böenaufschlag | 5 km/h | 10 km/h | 15 km/h |

Unter der ersten Grenze liegt Stufe 0. Dies sind **MSK-Startgrenzen**, keine
von DWD, NWS oder FAA veröffentlichten Modellfluggrenzen. Gust-Faktor, CV und
Richtungsstreuung erklären die Situation, erzeugen derzeit keine eigenen roten
Gesamturteile. Wind und Thermik bleiben eigenständige Bewertungen: Gute Thermik
macht starken Wind oder Niederschlag nicht günstig.

Eine Verschlechterung wird sofort berücksichtigt. Eine Verbesserung verlangt
standardmäßig **300 Sekunden** anhaltende gültige Entlastung mit neuen Meldungen.
Datenverlust oder ein Regelwechsel gelten nicht als Verbesserung. Fehlt ein
wichtiger Kanal, darf ein überlebender niedriger Windwert keine günstige
Gesamtaussage erzeugen; belastbare hohe Belastung kann weiterhin sichtbar bleiben.
„Starker, aber gleichmäßiger Wind“ verlangt einen ausschlaggebenden hohen Mittelwind
und einen berechenbaren niedrigen zeitgleichen Böenaufschlag.

Während dieser Bestätigung erklärt bereits die geschlossene Windkarte:
„Entlastung erkannt; vorherige Einstufung wird noch bestätigt.“ Die gerade
niedrigen Teilwerte werden nicht als Ursache der noch gehaltenen Stufe bezeichnet.
Ein Vorzustand mit geänderter Windmethode wird nicht übernommen:
Die falsche Böigkeitsstufe aus 1.0.1 fällt beim Wechsel auf 1.0.2 automatisch weg,
ohne Änderung der Konfigurationsrevision. Beim reinen Thermik-/Darstellungswechsel
von 1.0.4 auf 1.0.5 läuft die Wind-Entlastungsfrist dagegen unverändert weiter.

## 5. Richtung, Streuungssektor und Pistenwind

### Kreisstatistik statt normalem Winkelmittel

350° und 10° ergeben Nord, nicht 180°. Die Richtungsmittelung benutzt daher
zeitgewichtete Sinus-/Cosinussummen:

```text
S = Σ(sin(dᵢ) · Δtᵢ)       C = Σ(cos(dᵢ) · Δtᵢ)
Mittelrichtung = atan2(S, C), umgerechnet auf 0–360°
R = √(S² + C²) / ΣΔtᵢ
Kreisstreuung = √(−2 · ln(R)), als Winkel in Grad
```

Ein `R` unter 0,01 liefert keine eindeutige mittlere Richtung. Für die
Richtungsauswertung werden nur zeitgleiche Meldungen mit mindestens **5 km/h**
Wind berücksichtigt; auch das gesamte Mittel muss diese Grenze erreichen.
Die nötige Richtungsabdeckung muss erfüllt sein.

Der transparente Sektor ist der **kleinste Kreisbogen um alle verwendeten
Richtungen**: Man sucht die größte Winkellücke und verwendet ihren Gegenbogen.
Er ist ein beobachteter Bereich, weder Prognose noch statistisches Konfidenzintervall.
Eine einzelne abweichende Richtung kann ihn verbreitern.

Bei Schwachwind darf die Windfahne in ihrer letzten Stellung bleiben. Deshalb
ist eine fehlende mittlere Richtung kein Beweis eines defekten Sensors. Die
Anzeige kann dann die **letzte gültige Meldung aus dem Zehnminutenfenster** als
Zeiger und Zahl verwenden, gekennzeichnet als **Einzelwert** mit Uhrzeit.
Das ersetzt keine Mittelrichtung und erzeugt keinen Sektor. Veraltete oder
nicht verfügbare Ersatzmeldungen werden nicht als aktueller Zeiger angezeigt.

### Komponenten zur Piste

Pistenachse, geografischer Nordbezug und Standortangaben sind getrennte
Konfigurationen. Die Nordrichtung des Webcam-Bildes bestätigt keine Pistenachse.
Ohne bestätigte Achse gibt es keine Pistenbewertung.

Bei Windgeschwindigkeit `v`, Herkunftsrichtung `d` und Betriebsrichtung `r` gilt:

```text
Gegenwindkomponente = v · cos(d − r)
Seitenwindkomponente = v · sin(d − r)
```

Positive Gegenwindkomponente bedeutet Gegenwind, negative Rückenwind; positive
Seitenkomponente bedeutet Herkunft von rechts. Winkel werden für die Rechnung
in Radiant umgewandelt. Beide Richtungen `r` und `r + 180°` werden berechnet.
Im festen Modus ist eine ausgewählt. Beobachtete Spitzen entstehen nur aus
zeitgleichen Wind-/Richtungspaaren. Eine Böe mit der Richtung ihrer Meldung
ergibt ausdrücklich geschätzten Böen-Seitenwind, weil die tatsächliche Richtung
der Böenspitze unbekannt ist. Separate Seiten-/Rückenwindgrenzen sind zunächst
unbelegt (`null`). Erst hinterlegte Grenzen erzeugen entsprechende Teilstufen;
Rückenwind wird nur für die feste gewählte Richtung als Belastung verwendet.

## 6. Rückblick und Zweistundenausblick

Der Rückblick besteht aus sechs auf den Auswertezeitpunkt bezogenen
Zehnminutenfenstern. Mittelwind und Böenspitzen werden getrennt verglichen.
Die letzten zwei Fenster werden den vorhergehenden zwei gegenübergestellt.
Alle vier müssen gültige Werte liefern. Eine Änderung gilt erst ab **3 km/h**
absolut **und 15 %** relativ als zunehmend oder abnehmend; bei einem alten
Nullmittel genügt die absolute Schwelle. Die jüngsten beiden Fenster werden
zusätzlich verglichen, damit eine frische Verschlechterung sichtbar bleibt.

Der Ausblick verwendet unveränderte Modellwerte für **120 Minuten**. Er setzt
den Stationstrend nicht einfach fort und verschiebt die Prognose nicht um die
aktuelle Stationsabweichung. Modellwind liegt in 10 m über Modellgelände;
der hinterlegte Stationswindmesser liegt bei 5 m und ist noch vor Ort zu
bestätigen. Diese Werte sind deshalb nicht unmittelbar gleichzusetzen.

Zeitpunktwerte und Stundenintervalle bleiben getrennt: Modellböen sind das
Maximum der **vorangegangenen Stunde**, Niederschlag deren Summe und normale
Solarstrahlung deren Mittel. Die Instant-Strahlung gehört zum angegebenen
Zeitpunkt. Eine am Rand überlappende Modellstunde wird nicht als vollständig
innerhalb des Zweistundenfensters ausgegeben.
[Zeitdefinitionen: Open-Meteo](https://open-meteo.com/en/docs/dwd-api#hourly-parameter-definition).

## 7. Wie das Thermikmodell rechnet

### Profilgrundlage und Höhenbezug

Thermik braucht **Erwärmungsantrieb und passende Schichtung**. Eine hohe
Bodentemperatur allein genügt nicht. Das Grundprinzip ist der Vergleich eines
aufsteigenden Luftpakets mit seiner Umgebung. Ein wärmeres Paket hat unter
vereinfachten Voraussetzungen Auftrieb; Inversionen können den Aufstieg begrenzen.
[Fachlicher Hintergrund: FAA Glider Flying Handbook, Kapitel 9](https://www.faa.gov/regulations_policies/handbooks_manuals/aviation/glider_handbook/gfh_chapter_9.pdf).

MSK verwendet die Modelltemperatur in 2 m, Modelloberflächendruck, Modellfeuchte
und Höhenwerte derselben Stunde. Verwendete Druckflächen sind 1000, 975, 950,
925, 900, 850, 800, 700 und 600 hPa, soweit oberhalb von Gelände und Platz sowie
unterhalb des Oberflächendrucks verfügbar. Mindestens zwei geeignete Druckniveaus
sind nötig. Fehlendes Gelände, Temperatur oder Druck sperrt die Profilrechnung;
fehlende Bodenfeuchte sperrt insbesondere Taupunkt und Feuchtepotenzial. Mehr als
150 m Unterschied zwischen Modellgelände und Platz sperrt die Thermikauswertung.

Höhe über Platz ist `Meereshöhe − hinterlegte Platzhöhe`. Der Modellstart bleibt
`Modellgelände + 2 m`. Bei Modellgelände 361 m und Platzhöhe 366 m liegt dieser
Start rechnerisch 3 m unter dem Platz; er wird ausdrücklich als Modellstart
geführt, nicht als dortiger Sensor. Das Profil wird nicht pauschal nach der
Stations-Temperaturabweichung verschoben.
[Implementierung aller folgenden MSK-Thermikformeln](https://github.com/burzl89/msk-wordpress-native/blob/f49cb6a970b0907714ceeed61c7cd77ed7872b4f/wordpress/wp-content/plugins/msk-core/includes/class-msk-core-flight-thermal.php).

### Luftpaket und Thermal Index (TI)

Für ungesättigte Luft auf einer Druckfläche wird gerechnet:

```text
Tpaket(p) = T₀ · (p / p₀)^(R_d / c_p)
R_d = 287,05 J/(kg·K)       c_p = 1004 J/(kg·K)
TI = Tumgebung − Tpaket
```

`T₀` ist die **Modelltemperatur der gewählten Stunde in Kelvin**, `p₀` der
Modelloberflächendruck in Pa. Beispielsweise bedeutet Umgebung 18 °C und Paket
20 °C einen TI von **−2 K**. Negative Werte beschreiben ein wärmeres Vergleichspaket;
positive Werte eine gegenüber diesem Paket wärmere, stabilisierende Umgebung.
TI wird immer mit der zugehörigen Höhe gezeigt; es gibt keinen höhenlosen
„Thermikstärkewert“.

Die NWS-Definition verwendet beim klassischen TI eine Trockenadiabate vom
prognostizierten **Tagesmaximum**. MSK benutzt stattdessen die jeweilige Stunde.
Auch die NWS-Auslösetemperatur für 4.000 ft wird nicht unverändert übernommen.
[Quelle und Abgrenzung: NWS Albuquerque](https://www.weather.gov/abq/aviation_newpage).

Temperaturwerte in 80, 120 oder 180 m ergänzen die Prüfung auch zwischen
Druckflächen. Alle Temperaturen werden gemeinsam nach Höhe geordnet; bei
gleicher Höhe hat die Druckfläche Vorrang. Die Zusatzhöhen verwenden:

```text
Tpaket(z) ≈ T₀ − (g / c_p) · (z − z₀)
g = 9,80665 m/s²       z₀ = Modellgelände + 2 m
```

Das entspricht rund **9,77 K Abkühlung pro Kilometer** und ist als Höhen-Näherung
gekennzeichnet. Druck oder Feuchte für diese festen Höhen werden nicht erfunden.
Die Rechnung berücksichtigt weder reale Paketmischung noch eine vollständig
feuchtadiabatische Aufstiegsbahn oder eine numerische Aufwindgeschwindigkeit.

### Inversion und trockene Konvektionshöhe

Steigt die Umgebungstemperatur zwischen zwei benachbarten Modellniveaus,
wird eine Inversion mit Höhenbereich und Temperaturanstieg ausgewiesen. Keine
erkannte Inversion bedeutet nur: Auf den verfügbaren Niveaus ist keine erkannt;
eine dünne bodennahe Sperrschicht kann trotzdem fehlen.

Die Konvektionsprüfung beginnt unten und verfolgt eine zusammenhängende trockene
Schicht. Das erste Niveau mit **TI > +0,05 K** begrenzt sie; die kleine Toleranz
ist Teil der implementierten Methode. Eine stabile Schicht wird nicht
übersprungen, selbst wenn darüber wieder günstigere Werte liegen.

Liegt die Grenze zwischen Niveaus, erscheint ein **Höhenbereich**. Bleibt das
Paket bis zum höchsten geprüften Niveau günstig, erscheint nur eine Untergrenze
„mindestens …“. Die trockene Grenze wird gegebenenfalls am geschätzten LCL
begrenzt. Das Ergebnis ist weder eine genaue nutzbare Flughöhe noch eine
statistische Unsicherheitsspanne. Besonders grobe Modellniveaus können breite
Bereiche ergeben.

### Taupunkt, LCL, CCL und Auslösetemperatur

Der Modell-Taupunkt wird aus Temperatur und relativer Bodenfeuchte mit der
inversen Magnus-Gleichung ermittelt. Der Code verwendet:

```text
e_s(T) = 611 · 10^(7,5 · T / (237,3 + T)) Pa
x = log10(RH / 100) + 7,5 · T / (237,3 + T)
T_d = 237,3 · x / (7,5 − x)
```

Hier sind `T` und `T_d` in °C, `RH` in Prozent. Die Dampfdrucknäherung wird im
Code auf −40 bis +50 °C begrenzt; 0 % Feuchte liefert keinen endlichen Taupunkt.
Der Faktor 611 ergibt Pa, entsprechend 6,11 hPa in der NWS-Formel.
[Quelle: NWS-Dampfdruckgleichungen](https://www.weather.gov/media/epz/wxcalc/vaporPressure.pdf).

Das **LCL** schätzt, wann ein gehobenes Paket Kondensation erreicht:

```text
LCL über Modellboden ≈ 125 · max(0, T − T_d) m
```

Bei 20 °C und 10 °C Taupunkt ergeben sich ungefähr **1.250 m über Modellboden**.
Das wird in Meereshöhe und Höhe über Platz umgerechnet. Es ist eine grobe
MSK-Näherung, kein Nachweis einer Wolkenbasis.

Für das **CCL**, ein Kondensationsniveau bei ausreichender Erwärmung von unten,
wird zuerst das Bodenmischungsverhältnis berechnet:

```text
w₀ = 0,622 · e_s(T_d) / (p₀ − e_s(T_d))
w_s(z) = 0,622 · e_s(Tumgebung(z)) / (p(z) − e_s(Tumgebung(z)))
```

Gesucht wird der erste eingeklammerte Schnittpunkt `w_s = w₀` auf benachbarten
geeigneten Profilniveaus; Höhe, Druck und Temperatur werden zwischen ihnen
linear interpoliert. Kein Schnittpunkt bedeutet „im Profil nicht erreicht oder
nicht beurteilbar“, nicht CCL = 0. Die verwendete Bodenfeuchte ist eine Vereinfachung
gegenüber Verfahren mit gemitteltem Mischungsverhältnis einer tiefen Bodenschicht.

Die **CCL-Auslösetemperatur** wird trocken zur Modelloberfläche zurückgerechnet:

```text
Tauslösung = TCCL / (pCCL / p₀)^(R_d / c_p) − 273,15 °C
```

Diese Temperatur beschreibt das Modellkriterium für dieses CCL. Sie garantiert
weder reale Ablösung noch Wolkenbildung. LCL, CCL und Auslösetemperatur sind
verschiedene Größen und dürfen nicht gleichgesetzt werden.

### Potenzial und mögliche Thermikart

Die Kategorie kombiniert die von unten erreichbare trockene Schicht mit der
modellierten **Instant-Solarstrahlung** und der Tag-/Nachtinformation.

| Potenzial | Experimentelle Mindestbedingungen |
| --- | --- |
| Unzureichend | Nachts oder bei gültiger Grundlage unter den folgenden Mindestbedingungen |
| Schwach | Tag, mindestens 100 m zusammenhängende trockene Schicht und 100 W/m² |
| Mäßig | Tag, mindestens 300 m und 200 W/m² |
| Gut | Tag, mindestens 600 m und 400 W/m² |
| Nicht beurteilbar | Wesentliche Eingaben fehlen, etwa das erforderliche Profil, Strahlung, Bodenfeuchte oder Tag-/Nachtinformation |

Das sind **konfigurierbare MSK-Hypothesen**, keine amtliche Thermikskala und
keine Vorhersage eines Steigens in m/s. Die stärkste erfüllte Kategorie gilt.

„Cumulusthermik möglich“ verlangt ausreichendes Potenzial, berechenbares CCL
und Auslösetemperatur, eine mindestens so warme Modelloberfläche sowie eine
erreichbare Schicht bis zum CCL. Bei vorhandenem CCL, aber nicht erfülltem
Cumuluskriterium kann „Blauthermik möglich“ erscheinen. Fehlt das CCL,
bleibt die Thermikart **unklar**; es wird nicht automatisch Blauthermik behauptet.

Mögliche Thermikfenster bestehen aus zusammenhängenden Stunden mit mindestens
mäßigem Potenzial. Zusätzlich verlangt der Code für die Stunde und folgende
Stunde die gültigen Wettercodes 0–3 sowie null modellierten Niederschlag
für das Intervall; dessen Menge steht am folgenden Stundenzeitpunkt. Das ist eine konservative MSK-Auswahlregel und keine
minutengenaue Auslöse- oder Überentwicklungsprognose. Vergangene Fenster werden
als vergangen gekennzeichnet.

### Einstrahlung und Energie

Strahlung in W/m² ist Leistung pro Fläche, Energie in J/m² oder MJ/m² die
über eine Zeitspanne eingestrahlte Menge:

```text
Stationsenergie = Σ(Sᵢ · Δtᵢ)
Modellenergie einer Stunde = vorangehender Stundenmittelwert · 3600 s
MJ/m² = J/m² / 1.000.000
```

Beispiel: **400 W/m² über eine Stunde ergeben 1,44 MJ/m²**. Das Modell integriert
die verfügbaren Stunden des örtlichen Tages und weist deren Abdeckung aus.
Stationsenergie in den Details ist dagegen das **aktuelle Zehnminutenintegral**,
auch wenn eine frühere Thermikstunde gewählt wird; ihre eigene Uhrzeit steht
dabei. Diese beiden unterschiedlichen Zeitfenster sind kein direkter Modellvergleich.
Lücken werden nicht mit erfundener Einstrahlung gefüllt. Strahlung ist weder
gemessene Bodentemperatur noch fühlbarer Wärmefluss und kein direkter Aufwindwert.

### Höhenwind und Scherung

Die Tabelle verwendet verfügbare Höhenwinde in 10/80/120/180 m über Modellgelände
und auf Druckflächen. Meteorologische Herkunftsrichtungen werden in Vektoren
umgerechnet:

```text
u = −v · sin(d)       Nordkomponente = −v · cos(d)
Scherung = Länge der Windvektordifferenz / Höhendifferenz
```

Die Anzeige „m/s je km“ ist die Scherung pro Meter mal 1.000. Damit werden
Änderungen von Geschwindigkeit **und Richtung** berücksichtigt. Bei fehlenden
Nachbarn gibt es keinen erfundenen Scherungswert. Höhenwind beschreibt möglichen
horizontalen Versatz; eine konkrete Driftbahn oder Thermikneigung wird ohne
bekannte Aufstiegsgeschwindigkeit nicht berechnet.

## 8. Regen, Nebel und Gewitterhinweise

Die Station meldet beobachteten Niederschlag, wenn eine ausreichend frische
Meldung Regenstatus oder eine positive Regenrate enthält. Modellhinweise werden
aus dem Wettercode beziehungsweise Niederschlag gebildet: Codes ab 95 liefern
einen Gewitterhinweis; 45/48 einen Nebelhinweis; sonstige passende Niederschlagscodes
oder positive Modellmengen einen Niederschlagshinweis. CAPE wird als Modellfeld
erfasst, löst derzeit allein **keinen** Gewitterstatus und keine Thermikstufe aus.
[Implementierung: gemeinsame Auswertung und Hinweise](https://github.com/burzl89/msk-wordpress-native/blob/f49cb6a970b0907714ceeed61c7cd77ed7872b4f/wordpress/wp-content/plugins/msk-core/includes/class-msk-core-flight-weather.php).

Modellhinweise sind **keine amtlichen Warnungen**. Fehlende Hinweise sind keine
Wetterfreigabe; gute Thermik hebt Hinweise nicht auf. Der Stations-Tagesregenzähler
wird in der Historie über gültige Zählerdifferenzen ausgewertet, mit Berücksichtigung
des örtlichen Tageswechsels. Lücken bleiben als eingeschränkte Regenabdeckung
erkennbar.

## 9. Was muss bestätigt oder noch erprobt werden?

Die Wind- und Böenfenster sind für die aktuelle Station mit jeweils 12 Sekunden
vom Nutzer bestätigt. Die Stichprobenfolge bleibt dennoch als unvollständig
gekennzeichnet; das ist eine andere Einschränkung als eine unbekannte
Messdefinition.

Falls eine Konfiguration **„Messdefinitionen noch unbestätigt“** zeigt, ist nicht geklärt,
über welchen Zeitraum Stationswind gemittelt wird und welchem Fenster die
gemeldete Böe entspricht. Deshalb bleiben insbesondere Böenaufschlag,
Gust-Faktor und die schnelle Zweiminutenbewertung gesperrt. Es bedeutet nicht,
dass alle gelieferten Zahlen ungültig sind.

Die Administration findet die Konfiguration unter **Werkzeuge → Wetteraufzeichnung**
im Bereich **Flugwetter**. Bestätigungen erst nach Prüfung von Stationsmodell,
Logger-/Upload-Einstellungen, Sensormontage und Pistenvermessung setzen.
Die JSON-Felder `source_window_s`, `gust_window_s`, `windows_confirmed`, `sampling_incomplete`,
`site_height_m`, `sensor_height_m`, `site_confirmed`, `runway_deg` und
`runway_confirmed` bezeichnen diese getrennten Angaben. Windgrenzen werden
intern in m/s gespeichert. Änderungen erhalten eine neue Regelrevision und
einen Zeitstempel; Messzugänge werden dafür nicht ersetzt.
[Konfigurationsfelder und Startgrenzen](https://github.com/burzl89/msk-wordpress-native/blob/main/wordpress/wp-content/plugins/msk-core/includes/class-msk-core-flight-config.php).

Der relative Stationsluftdruck `airpress_rel` darf **nicht** als absoluter
Oberflächendruck für den Luftpaketvergleich verwendet werden. Die Modellrechnung
benutzt ihren eigenen Oberflächendruck. Kleine bodennahe Inversionen,
Geländeunterschiede, lokale Abschattung, reale Paketmischung und Modellauflösung
begrenzen weiterhin die praktische Aussage.

Ein begrenztes Archiv bewahrt Modellstände mit ihrem damaligen Abrufzeitpunkt
für spätere Vergleiche auf. Die neue Rohdatenaufbewahrung ist auf höchstens
72 Stunden, Prognose-/Bewertungsstände auf 30 Tage und Zusatzarchive zusammen
auf 64 MiB begrenzt. Ein rückblickender Prognosevergleich darf nur einen Stand
verwenden, der damals bereits vorlag. Eine später verbesserte Prognose ersetzt
keine damalige Vorhersage. Lokale Prognosekorrekturen sind derzeit nicht aktiv.

### Bestätigte Höhen und geografische Pistenrichtung

Der Benutzer hat 366 m Platzhöhe und 5 m Windmesserhöhe bestätigt. Die lange
Piste wurde im [nordorientierten Google-Maps-Satellitenbild](https://www.google.com/maps/@47.766,16.097,18z/data=!3m1!1e3)
an den Mittellinienpunkten SW `(47.765383, 16.097198)` und NE
`(47.765867, 16.097654)` geprüft: geografisch 32,345° beziehungsweise 212,345°.
Das vorhandene Luftbild mit bestätigtem Nord bei 58° ergibt unabhängig aus
den Bildpunkten `(350,366)`→`(944,364)` eine Pistenrichtung von 31,807°.
Damit werden **32°/212°** gerundet verwendet, Standardrichtung links nach rechts
im vorhandenen Bild (SW→NE), fester Pistenmodus, Ende 0. Geschätzte
Bildableseunsicherheit: etwa 1–2°, keine Vermessung.

Diese Standort-/Pistenbestätigung ist von Bild-Nord und Wind-/Böen-Quellfenstern
getrennt. Die Angaben wurden am 12.09.2026 auf wp-native.msk.at gespeichert und mit
Regelrevision 5 live geprüft. Weitere Herleitung im
[Methodenblatt](https://github.com/burzl89/msk-wordpress-native/blob/main/docs/FLIGHT-WEATHER-METHODS.md).

## 10. Quellen und Nachvollziehbarkeit

Die fachlichen Quellen erklären die Grundlagen. **Die konkreten MSK-Schwellen,
Auswahlregeln und Vereinfachungen stammen aus der Implementierung** und werden
nicht den Fachquellen zugeschrieben. Quellen geprüft am 12.09.2026:

- [AWEKAS: Station Neunkirchen Mollram, ID 23888](https://www.awekas.at/de/instrument.php?id=23888) – Herkunft der Stationsmeldungen und veröffentlichte Standortangabe.
- [Open-Meteo: DWD ICON API](https://open-meteo.com/en/docs/dwd-api) – Modellprodukte, verfügbare Größen, Druckflächen und Zeitdefinitionen.
- [NWS Albuquerque: Aviation Decision Support](https://www.weather.gov/abq/aviation_newpage) – Definition von Thermal Index und NWS-Auslösetemperatur; MSK-Abweichungen sind oben benannt.
- [NWS: Vapor Pressure, PDF](https://www.weather.gov/media/epz/wxcalc/vaporPressure.pdf) – Dampfdruckgleichungen und Zusammenhang mit relativer Feuchte.
- [FAA: Glider Flying Handbook, Kapitel 9, PDF](https://www.faa.gov/regulations_policies/handbooks_manuals/aviation/glider_handbook/gfh_chapter_9.pdf) – Luftpaketvergleich, Schichtung, Inversionen und thermischer Auftrieb.
- [MSK-Methodenblatt](https://github.com/burzl89/msk-wordpress-native/blob/main/docs/FLIGHT-WEATHER-METHODS.md) – Gleichungen und Referenzfälle der Methode 1.0.5 einschließlich zeitgleichem Böenaufschlag und unvollständiger Stichprobenfolge.
- [Implementierter Referenzstand](https://github.com/burzl89/msk-wordpress-native/tree/f49cb6a970b0907714ceeed61c7cd77ed7872b4f/wordpress/wp-content/plugins/msk-core/includes) – Ausgangsbasis der Darstellung und Thermikrechnung. Die Ergänzungen zur Stichprobenfolge stehen im aktuellen Methodenblatt 1.0.5; gespeicherte Konfigurationswerte können von Startwerten abweichen.

[Zurück zum Wiki-Einstieg](Home)


Seit Methode 1.0.4 wird die bekannte Quellabtastung in der öffentlichen Wetteranzeige nicht erläutert. Sie bleibt intern dokumentiert und als technische Metainformation erhalten. Es erfolgt keine Qualitätsabwertung allein durch diese Abtastung. Tatsächliche Messlücken, Datenalter und fehlende Berechnungsgrundlagen bleiben qualitätswirksam. Die Zweiminutenauswertung bleibt deaktiviert; fehlende Sensorspitzen werden nicht rekonstruiert.

Die öffentliche Darstellung zeigt Werte, Bewertungen und den zugehörigen Zeitpunkt.
Technische Angaben zu Verarbeitung, Modellstart und Definitionen stehen in dieser
internen Dokumentation und der Administration. Fachliche Detailwerte wie Thermal
Index, Kondensationsniveau und Höhenwind bleiben erreichbar. Dieser Stand wurde
am13.09.2026 mit Methode1.0.4/Regelrevision5 auf wp-native.msk.at live geprüft.
Der Stundenrückblick bleibt unverändert; die Pistenwindanzeige verwendet weiterhin
die bisherigen Vorzeichen im Assessment-Vertrag; die Anzeige verwendet nun positive Beträge mit Gegen-/Rückenwind und Seitenangabe.
## Darstellung B, Revision b6 (13.09.2026)

Die grüne Windstufe heißt „Windbedingungen günstig“. Die Berechnungen und
Grenzen bleiben unverändert. Die Pistenanzeige nennt die Startrichtung mit
Himmelsrichtung und Gradangabe. Gegen- oder Rückenwind sowie Seitenwind von
links oder rechts werden mit positiven Beträgen angezeigt; die Vorzeichen im
Assessment-Vertrag bleiben erhalten. Spitzenwerte sind zunächst eingeklappt.
Die größere Windrose zeigt Richtung und Sektor; die letzte Meldung steht einmal
separat darunter. Kurze Erklärungen hinter ⓘ lassen sich anklicken, antippen
und per Tastatur öffnen. Außerhalb tippen oder Escape schließt sie. Geöffnete
Erklärungen, Detailbereiche und Fokus bleiben bei Datenaktualisierungen erhalten.
Stundenrückblick und alle vier Historienzeiträume bleiben erhalten.
## Thermik-Tagesanzeige, Revision b7 (13.09.2026)

Die große Thermikangabe verwendet die laufende Modellstunde anhand ihrer
UTC-Zeitgrenzen, statt die nächste Stunde vorzuziehen. Eine fehlende laufende
Stunde bleibt nicht beurteilbar. Eine separate Tagesaussicht zeigt bei abweichender
Einstufung die beste verfügbare Tagesstufe; veraltete oder fehlende Stunden werden
hierfür nicht verwendet. Alle Stunden des lokalen Tages sind ohne horizontales
Abschneiden erreichbar und sichtbar, einschließlich Nachtstunden und abweichender
Stundenzahl bei Zeitumstellung. Die laufende Stunde ist hervorgehoben.
Die Kategorie insufficient erscheint als „Kaum Thermik zu erwarten“, weak als
„Schwache Thermik möglich“, moderate als „Mäßige Thermik möglich“ und good als
„Gute Thermik möglich“. Das bisherige Modellfenster heißt „Bessere Thermikaussichten“:
es umfasst weiterhin nur moderate/gute und wetterseitig geeignete Abschnitte.
Schwache Thermik außerhalb dieses Fensters bleibt im Stundenverlauf enthalten.
Diese Änderung betrifft die Anzeige; Luftpaketrechnung, Grenzwerte und API-Kategorien
bleiben unverändert. Die Tagesaussicht ist eine Modellprognose, keine Messung.

## Ergänzung 13.09.2026: Wetterhinweise und verständliche Thermikschätzung

Die Thermikstufen und Höhenbereiche bleiben erhalten. Die Infohilfe der Hauptkarte erklärt die Modellschätzung und die mögliche Abweichung am Platz. In den Details bezeichnet „Thermikhöhe“ die
**geschätzte trockene Konvektionsgrenze**, keine zugesicherte nutzbare Flughöhe.
Eine fehlende erkannte Inversion bezieht sich nur auf die ausgewerteten Niveaus.

Niederschlag, gefrierender Niederschlag, Schnee, Nebel und Gewitter werden nun
auch bei der aktuellen Aussage, den Stundenbalken und der Tageszusammenfassung
berücksichtigt. **!** bedeutet: Wetter begrenzt die nutzbare Thermik; **?** bedeutet:
nicht beurteilbar. Durch Antippen der Stunde erscheinen die konkrete Ursache
und das weiterhin getrennt ausgewiesene trockene Modellpotenzial. Veraltete
Werte werden nicht als aktuelle günstige Aussicht dargestellt.

Die Wetterhinweise unterscheiden eine vollständige hinweisfreie Zweistundenprognose
von fehlenden oder veralteten Modelldaten. „Keine Hinweise“ ist keine allgemeine
Entwarnung. Gefrierender Regen wird in der Tagesprognose ausdrücklich benannt.
Die Tages-Niederschlagswahrscheinlichkeit bezeichnet den höchsten Stundenwert,
nicht automatisch die Wahrscheinlichkeit für den gesamten Tag.

Bei der Thermik stehen ICON über Open-Meteo und die Abrufzeit. Das ist keine
Modelllaufzeit. Die Abfrage-Geländehöhe ist die von Open-Meteo zur Höhenanpassung
verwendete DEM-Höhe; ursprüngliche Modellgitterhöhen können davon abweichen.
Ein Vorhersagevergleich über längere Zeit und eine praktische Thermikkalibrierung
am Platz stehen weiterhin aus. Keine Stationsparameter oder Windgrenzen geändert.

## Kompakte Wetteranzeige und Thermikkarte (13.09.2026)

„Wetter jetzt“ steht auf der Wetterseite und im Webcam-Kopf. Temperatur und
Niederschlagsmeldung stammen aus der Station; Sonnenschein, Bewölkung und
Wetterart aus der bereits gespeicherten ICON-Vorhersage für die laufende Stunde.
Gemeldeter Regen ersetzt eine gleichzeitig trockene Modellbeschreibung.
Nicht beobachteter prognostizierter Niederschlag und Gewitter heißen „möglich“.
Nachts erscheint bei klarem Himmel ein Mond. Die Anzeige ist keine zusätzliche
Wolkenmessung und löst keine Providerabfrage beim Seitenbesuch aus.
Die Infohilfe nennt Herkunft, Abrufzeit und Open-Meteo/CC-BY-4.0-Quellen.
Veraltete oder fehlende Werte werden weiterhin erkennbar dargestellt.

Die Thermikkarte zeigt die aktuelle Aussage, „Thermikart“, „Beste Zeit heute“
und den vollständigen stündlichen Tagesverlauf. Erklärungen und Modellherkunft
stehen in den anklickbaren Infohilfen. Detailprofil und Messwerthistorie bleiben
verfügbar. Die Berechnungen, Wetterbegrenzungen und Methode 1.0.5 ändern sich
hierdurch nicht; eine praktische Kalibrierung am Platz steht weiterhin aus.


Auf Smartphones steht die Webcam-Wetteranzeige als schmale Zeile zwischen Kamerabild und Windkarte. Auf größeren Geräten bleibt sie im Kopf. Die Thermikkacheln zeigen blaue Aufwind- und Uhrsymbole links neben ihren Angaben; schmale Ansichten ordnen die beiden Kacheln untereinander. Diese Symbole stellen die jeweilige Informationsart dar und ändern keine Berechnung.
