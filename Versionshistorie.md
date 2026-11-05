**XSchule - Versionshistorie**

<!-- TOC start -->

- [Version 1.3 Pre-Release](#version-13)
- [Version 1.2](#version-12)
- [Version 1.1](#version-11)
- [Version 1.0](#version-10)
- [Version 0.7](#version-07)

<!-- TOC end -->

<!-- TOC --><a name="version-13"></a>
# Version 1.3 Pre-Release
 
Veröffentlichungsdatum: 05.11.2026
 
## Änderungen an Codelisten
 
Mit der Version 1.3 wurden alle Typ 1-Codelisten auf Typ 3-Codelisten umgestellt, sodass diese nun unabhängig von Releases angepasst werden können. Mit dieser Änderung wurde zudem das URI-Konzept der Code-URI dahingehend angepasst, dass die Version aus der URI entfernt wurde und die Reihenfolge zunächst den Artefakttyp (code) und danach den Herausgeber nennt.
 
## Aufnahme des generischen Abschlusszeugnisses
 
Das generische Abschlusszeugnis wurde mit Version 1.3 neu in XSchule aufgenommen.
 
**Angepasste Elemente**
 
Gegenüber der vorab veröffentlichten generischen HZB wurden folgende Änderungen vorgenommen:
 
- Umbenennung in generisches Abschlusszeugnis.
- Die Angabe zur `artDerHZB` ist nun optional mit 0..1.
- Aufnahme von Geburtsmonat- und Jahr.
- Aufnahme von Staatsangehörigkeiten.
- Aufnahme von Land, Kreis und Jahr des Erwerbs einschließlich des Staates des Erwerbs und verwaltungspolitischer Kodierung.
- Aufnahme des EQR-Niveaus.
 
## Anpassungen an der Schulbescheinigung
 
**Angepasste Elemente**
 
Folgende Elemente wurden angepasst:
 
- Die Beschreibung der Schulbescheinigung wurde vereinheitlicht.
- Aufnahme der Klasse `Beurlaubung` mit Kardinalität 0..* mit Beginn- und Enddatum.
- Die Beschreibung der Eigenschaft `bildungsgang` war fehlerhaft und wurde korrigiert.
- Die Eigenschaft `klasse` zur Angabe der besuchten Klasse wurde als String.Localized hinzugefügt.
- Das Geschlecht des jungen Menschen wurde zur Schulbescheinigung als optionales Element hinzugefügt.
- Das Lernzeitmodell kann in der Schulbescheinigung erfasst werden. Bei einem Schulbesuch in Teilzeit ist die Angabe von Stunden pro Woche möglich.
 
## Anpassungen am Abiturzeugnis
 
**Angepasste Elemente**
 
Folgende Elemente wurden angepasst:
 
- Die Beschreibungstexte im Abiturzeugnis wurden vereinheitlicht.
- Der Beschreibungstext für die Angabe des Bundeslandes wurde überarbeitet.
 
## Anpassungen am Wechseldokument
 
**Angepasste Elemente**
 
Folgende Elemente wurden angepasst:
 
- Anpassung beim gesetzlichen Vertreter: Bislang konnte zwischen einer Organisation und einer natürlichen Person unterschieden werden. Die Differenzierung wurde angepasst und unterscheidet nun zwischen juristischer und natürlicher Person.
- Aufnahme zur Angabe der besuchten Klasse in `SchuleBesucht` mit 0..1.
 
## Sonstige Änderungen
 
Die Nachrichten und Nachweise wurden nach dem Vorbild von XHochschule umbenannt zu `schulwechsel`, `abiturzeugnis`, `zeugnis`, `schulbescheinigung`, `bvjzeugnis` und `abschlusszeugnis`.
 
Die Nachrichten und Nachweise wurden konsistent als Dokument umbenannt.
 
Die Klasse `AllgemeinerName` wurde angepasst. Die `AlternativeRepraesentation` wurde aus den Kernkomponenten entfernt. Die Beschreibung wurde angepasst. Der Datentyp ist String.
 
Vereinheitlichung der Ortsangabe. Die Ortsangabe wird nun einheitlich über die Eigenschaft `ortsangabe` eingebunden.
 
## Liste der umgesetzten Tickets
 
Folgende (intern dokumentierte) Tickets wurden umgesetzt:
 
- XSC-418 Anpassung GesetzlicherVertreter:organisation
- XSC-461 Aufnahme Lernzeitmodell in Schulbescheinigung
- XSC-462 Aufnahme Klasse als Freitext
- XSC-463 Aufnahme Geschlecht in Schulbescheinigung
- XSC-467 Überarbeitung Beschreibungstext Abiturzeugnis
- XSC-469 Anpassung der Beschreibung für das Bundesland bei Abiturzeugnis
- XSC-472 Vereinheitlichung AllgemeinerName
- XSC-475 Aufnahme von Anforderungen aus dem Hochschulstatistikgesetz
- XSC-476 Umbenennung der Nachweise nach Vorbild XHS
- XSC-477 Vereinheitlichung der Bezeichnung: Dokument statt Nachricht
- XSC-478 Generische HZB zu Abschlusszeugnis umbenennen und `artDerHZB` auf 0..1 setzen
- XSC-481 Aufnahme Beurlaubung in Schulbescheinigung
- XSC-482 Vereinheitlichung der Beschreibung Schulbescheinigung/Schulbesuchsbescheinigung
- XSC-485 Umstellung der Codelisten auf Typ3
- XSC-486 Aufnahme von Fachrichtung im Abschlusszeugnis
- XSC-488 Aufnahme von Staatsangehörigkeit in Schüler
- XSC-489 Vereinheitlichung der Kernkomponente Ort über ortsangabe
- XSC-490 Anpassung der Beschreibung bildungsgang in Schulbescheinigung
- XSC-491 Einbindung der neuen Version XBildung 1.3
- XSC-495 neues Kapitel zur Nutzung von Codelisten angelegt.
- XSC-504 Aufnahme von Angaben zur Klasse in Wechseldokument

<!-- TOC --><a name="version-12"></a>
# Version 1.2
**Veröffentlichungsdatum:** 13.11.2025

## Änderungen am Abiturzeugnis

Im Rahmen der Pilotierung wurden Anpassungen am Bildungsnachweis "Abiturzeugnis" vorgenommen. Besonders betroffen war der allgemeine Teil, der überarbeitet wurde, um die Anforderungen aus der praktischen Erprobung besser abzubilden und die Verständlichkeit sowie Nachvollziehbarkeit zu erhöhen.

### Gelöschte Elemente

Folgende Elemente wurden aus dem allgemeinen Teil gelöscht, um eine einheitliche und einfache Erfassung der Daten zu erleichtern:

- `jahrgangsstufe`
- `nachweiszeitraum`
- `nachweispreiode`

### Angepasste Elemente

Folgende Elemente wurden angepasst:

- Felder geerbt von `xbd:Dokument`: Verbindlichkeit beschrieben.
- `ardDesZeugnisses`: Festgelegt, welcher Code-Wert zu verwenden ist.
- `bundesland`: Umsetzungshinweis, dass die Verwendung stark empfohlen wird.
- `niveauEQR`: Umsetzungshinweis, dass die Verwendung (von Niveau 4) stark empfohlen wird.
- `artDerHZB`: Umsetzungshinweis, dass die Verwendung stark empfohlen wird.
- `artDesSchulabschlusses`: Feld verpflichtend gemacht. Zudem Umsetzungshinweis, welche Werte üblicherweise verwendet werden.
- `erwerb`: Feld verpflichtend gemacht und `verwaltungspolitischeKodierung` optional hinzugefügt.
- Prüfungsergebnisse vom Typ `besondere Lernleistung` müssen keinem Abiturfach zugeordnet werden.
- Prüfungsergebnisse können einem `aufgabenfeld` zugeordnet werden und explizit als `berechnungsgrundlage` ausgezeichnet werden.
- Block I und II erhalten in Anlehnung an Block III ein Feld `beschreibung`, in dem Gewichtungen, Normierungsfaktoren, Rechenwege, etc. des Blocks beschrieben werden können.

## Weitere Änderungen

Die Codeliste Versetzungstyp wurde um neue Werte erweitert.

Die Klasse Fehltage wurde in Fehlzeiten umbenannt und ermöglicht nun die Angabe von `tageGesamt`, `tageEntschuldigt`, `stundenGesamt` und `stundenEntschuldigt`. Diese Eigenschaft wurde dem generischen Zeugnis (`schueler.zeugnis.0003`) hinzugefügt.

## Änderungen im Kontext der XÖV-Zertifizierung

Im Kontext des Antrags zur XÖV-Zertifizierung wurden einige Änderungen vorgenommen, um Konformität zu den Kriterien des XÖV-Handbuchs und des XÖV-Codelisten-Handbuchs herzustellen. Die Änderungen haben keine fachlichen Auswirkungen.

## Liste der umgesetzten Tickets

Folgende (intern dokumentierte) Tickets wurden umgesetzt:

- XSC-409 mehrfache Angabe der "Beschreibung" im Block III des Abiturzeugnisses erlauben
- XSC-430 Kapitel "Hintergrund zu XSchule" aktualisieren
- XSC-432 Angabe zu Fehltagen in generisches Zeugnis aufnehmen
- XSC-433 "allgemeineAbgaben" im Abiturzeugnis überarbeiten
- XSC-434 Weitere Fächer-Codeliste erstellen
- XSC-435 Errata in Dokumentationstexten der Felder "Gesamtnote" (BVJ-Zeugnis) und Note (generisches Zeugnis) anpassen
- XSC-436 "Nachweisperiode" aus dem Abiturzeugnis entfernen
- XSC-437 "Jahrgangsstufe" aus dem Abiturzeugnis entfernen
- XSC-438 Anpassung der Meta-Daten des Standards (K7, Beschreibung)
- XSC-439 Language-Eigenschaften in Codelisten umsetzen (NDR-33/K-11)
- XSC-440 Aktualisierung auf gültige XÖV-Konfiguration / XÖV-Profil 3.0.3
- XSC-441 Prüfen, ob bereitgestellte Bestandteile autonom validieren
- XSC-442 Nutzung der XÖV-Kernkomponenten inkl. Abweichungen im Modell dokumentieren
- XSC-443 "Fehltage" in "Fehlzeiten" umbenennen und "Fehlstunden" aufnehmen
- XSC-444 Beschreibungen der Blöcke im Abiturzeugnis präzisieren
- XSC-445 Besondere Lernleistung ohne Abiturfach im Abiturzeugnis ermöglichen
- XSC-446 "Berechnungsgrundlage" in "Pruefungsergebnis" des Abiturzeugnisses aufnehmen
- XSC-447 "Erwerb" im Abiturzeugnis verpflichtend machen und um verwaltungspolitische Kodierung ergänzen
- XSC-448 Angabe zur Art der HZB im Abiturzeugnis empfehlen
- XSC-449 "Prüfungsergebnis" um "Aufgabenfeld" erweitern
- XSC-450 Nutzung der Klasse "Dokument" in der Beschreibung des Abiturzeugnisses präzisieren
- XSC-451 Eigenschaft „artDesZeugnisses“ mit dem Default-Wert „Abschlusszeugnis“ im Abiturzeugnis vorsehen
- XSC-452 Eigenschaft "nachweiszeitraum" aus dem Abiturzeugnis entfernen
- XSC-453 Eigenschaft "artDesSchulabschlusses" im Abiturzeugnis erforderlich machen
- XSC-454 Eigenschaft "bundesland" im Abiturzeugnis erforderlich machen
- XSC-455 bei der Eigenschaft "niveauEQR" im Abiturzeugnis das Niveau 4 empfehlen


<!-- TOC --><a name="version-11"></a>
# Version 1.1
**Veröffentlichungsdatum:** 25.02.2025

## Aufnahme des BVJ-Zeugnisses

Es wurde ein neuer Nachweis aufgenommen; das Zeugnis des berufsvorbereitenden Jahres (kurz: BVJ-Zeugnis). Die Modellierung des Nachweises wurde zusammen mit XBerufsbildung erarbeitet. In einem gemeinsamen Workshop wurden hier mit den Stakeholdern beider Teilvorhaben die Anforderungen an das BVJ-Zeugnis erhoben und diskutiert.

Das BVJ-Zeugnis wurde initial anhand des generischen Zeugnisses erstellt und die spezifischen Anforderungen wurden im Verlauf der Modellierung geschärft. Die allgemeinen Angaben auf dem BVJ-Zeugnis enthalten neben der Art des Schulabschlusses, der Nachweisperiode und der Zeugnisart auch sehr spezifische Angaben, wie z. B. den Berufsbereich, die Fachrichtung, die Art der Berufsreife und den Schwerpunkt. Die Angaben zum Schüler im BVJ-Zeugnis enthalten Namen, Geburtsort- und Datum sowie die Möglichkeit eine Identifikationsnummer anzugeben.

Einige Anpassungen für das BVJ-Zeugnis haben Auswirkungen auf das generische Zeugnis. Diese sind im folgenden Abschnitt beschrieben:

## Änderungen am generischen Zeugnis

Das generische Zeugnis wurde um einige Elemente ergänzt, die als Anforderungen an das BVJ-Zeugnis Eingang bei XSchule erhalten haben. Auch für das generische Zeugnis kann nun ein Schwerpunkt des Bildungsgangs angegeben werden. Zudem kann nun gekennzeichnet werden, in welchem Lernzeitmodell ein Bildungsgang absolviert wird (z. B. in Voll- oder Teilzeit). Auch die Angabe zur Art der Berufsreife kann im generischen Zeugnis angegeben werden.

Unabhängig vom BVJ-Zeugnis wurde dem generischen Zeugnis die Eigenschaft Praktikum hinzugefügt. Diese verweist auf die Klasse Praktikum aus XBildung und dient zur Angabe von Daten zu einem absolvierten Praktikum.

## Änderungen an Codelisten

- Die Codeliste ArtDerSchulaufnahme wurde um den Wert flexible Einschulung erweitert.
- In der Codeliste Abiturfach wurden die englischen Beschreibungen der Fächer spezifiziert. Als Quelle wurden hierbei die Werte aus ISCED-F-2013 verwendet.
- Die Codeliste KDS-Fach wurde nach dem Beispiel der Codeliste Abiturfach erstellt. Die Fächer in der Liste wurde auf die Publications Office Liste ISCED-F gemappt.
- Die Versionierung der in Version 1.1 gänderten Codelisten wurde auf die neue Systematik, wie im Kapitel II.4 Code-Datentypen beschrieben, angepasst.
- Die Codelisten ArtDerBemerkung und Gesetzlicher Vertreter sind nicht länger direkt über XSchule eingebunden. Sie werden nun über XBildung bezogen.

## Sonstige Änderungen

Die Klasse Schulkurs wurde um die Angabe der Stundenanzahl ergänzt. Diese Eigenschaft gibt an, in welchem Umfang ein Schulfach gelehrt wurde. Üblicherweise entspricht die Angabe der (Schul-) Stunden dem Zeitrichtwert oder der Stundentafel des jeweiligen Anwendungsfalls.

Das ehemalige Kapitel \"I.1 Vision XSchule\" wurde entfernt. Im Kapitel [II.3 Wichtige Hinweise zur
Implementierung](https://xschule.digital/def/xschule/1.1/spec/xsc_spezifikation_1.1.pdf#spezifikation.wichtigeHinweiseZurImplementierung) wurde ein Abschnitt zu \"grundlegende Designentscheidungen\" hinzugefügt.

## Liste der umgesetzten Tickets

Folgende (intern dokumentierte) Tickets wurden umgesetzt:

- XSC-378 Codeliste für KDS-Fächer erstellen
- XSC-380 Beschreibung des Code-Datentyps \"Foerderschwerpunkt\" anpassen
- XSC-383 Codeliste \"Abiturfach\" überarbeiten
- XSC-387 Codeliste \"ArtDerBemerkung\" über XBD einbinden
- XSC-390 Codeliste \"Gesetzlicher Vertreter\" über XBD einbinden
- XSC-393 \"Praktikum\" in generisches Zeugnis aufnehmen
- XSC-396 \"Stunden\" in die Klasse \"Schulkurs\" aufnehmen
- XSC-397 „Art der Berufsbildungsreife" in die Nachrichten \"schueler.zeugnis.0003\" und \"schueler.bvjzeugnis.0005\" aufnehmen
- XSC-399 \"Lernzeitmodell\" ins generische Zeugnis aufnehmen
- XSC-400 Kapitel \"Kernanwendungsfälle\" überarbeiten
- XSC-401 Abschnitt \"Implementierung\" ergänzen
- XSC-403 \"Anlage\" in die Nachricht \"schueler.zeugnis.0003\" aufnehmen
- XSC-408 Wert \"Flexible Einschulung\" in die Codeliste \"ArtDerSchulaufnahme\" aufnehmen
- XSC-410 BVJ Instanznachricht erstellen
- XSC-422 Versionierung von Codelisten an neue Systematik anpassen
- XSC-425 Änderung von \'Ort\' in \'Ortsangabe\' auf qualified
- XSC-429 Kapitel \"I.1 Vision XSchule\" entfernen

<!-- TOC --><a name="version-11"></a>
# Version 1.0
**Veröffentlichungsdatum:** 28.05.2024

## Neues Konzept zur Einbindung der Kernkomponenten

Die XÖV-Kernkomponenten wurden aus XBildung entfernt und sind mit der Version 1.0 XSchule direkt über die XÖV-Bibliothek eingebunden.

Die Kernkomponente NatuerlichePerson wurde anwendungsfallspezifisch modelliert und wurde dadurch zu Schueler, SchuelerWechselnd und SchuelerAbiturzeugnis. Durch SchuelerWechselnd kann der Anwendungsfall der Wechselnachricht erfüllt werden, SchuelerAbiturzeugnis wird im Abiturzeugnis verwendet. Der Schueler findet im generischen Zeugnis sowie in der Schulbescheinigung Anwendung. Neben der Anschrift wurde zusätzlich die AnschriftSchuelerAbiturzeugnis angelegt. Hierbei handelt es sich um eine reduzierte Anschrift, die lediglich aus Postleitzahl, Ort und Staat besteht und für das Abiturzeugnis verwendet wird.

Im Rahmen der Neueinbindung der Kernkomponenten aus der XÖV-Bibliothek ins XSchule-Modell wurde die Klasse Schule strukturell überarbeitet. Drei Kernkomponenten Schule, SchuleBesucht und SchuleAufnehmend wurden als Kernkomponente \"Organisation\" aus der XÖV-Bibliothek mit fach- und anwendungsfallspezifischen Änderungen ins Modell aufgenommen.

Zu den Kernkomponenten kommt die Ortsangabe hinzu, die als reduzierte Anschrift verwendet wird.

Zudem wurden die Beschreibungstexte der einzelnen Klassen und Attribute der Kernkomponenten angepasst und dadurch auf den jeweiligen XSchule-spezifischen Anwendungsfall zugeschnitten.

## Strukturelle Überarbeitung der Nachricht schueler.wechsel.0001

Die Nachricht schueler.wechsel.0001 wurde strukturell überarbeitet. Die Eigenschaft \"konfession\" vom Datentyp Code.Konfession wurde der Klasse SchuelerWechselnd zugeordnet. Die Eigenschaft \"aufnahme\" wurde der Klasse SchuleAufnehmend zugeordnet. Die Eigenschaft \"artDerSchulaufnahme\" mit der entsprechend hinterlegten Codeliste ArtDerSchulaufnahme wurde aus der Klasse \"Schullaufbahn\" entfernt und als Kindelement der Eigenschaft \"aufnahme\" in der Klasse SchuleAufnehmend hinzugefügt. Die Eigenschaften \"schulformspezifischeZusatzdaten\" vom Datentyp SchulformspezifischeZusatzdaten, \"wahlpflichtkurs\" vom Datentyp Schulkurs und \"fehltage\" vom Datentyp Fehltage wurden der Klasse SchuleBesucht zugeordnet.

## Erweiterbare Codelisten

Die folgenden Codelisten sind zusätzlich zur Erweiterung vorgesehen: *ArtDerPruefung* (genutzt von Pruefungsergebnis), *ArtDerSchule* (genutzt von Schueler, SchuelerAbiturzeugnis, SchuelerWechselnd, Schule und SchuleBesucht) und *ArtDesSchulabschlusses* (genutzt in Schulbescheinigung, Abiturzeugnis und Zeugnis. Wird der Wert \"wert_nicht_in_liste\" ausgewählt, erlaubt die Modellierung nun eine Freitext-Angabe. Für die Modellierung bedeutet das, dass erweiterbare Codelisten nun als anonyme Klasse umgesetzt sind und die Code-Werte zusätzlich in einen \<xsc:code\>-Tag eingeschlossen werden.

## Weitere Änderungen an Codelisten

Die Codeliste Verpflichtungsgrad wurde um die Werte \"außerunterrichtliche Angebote\" und \"freiwillige Zusatzangebote\" ergänzt.

Des Weiteren wurde die Codeliste Versetzungstyp um die Werte \"Schulformwechsel ohne Versetzung\", \"Versetzung mit Überspringen einer Klasse\", \"Versetzung mit Schulformwechsel\" sowie \"Versetzung mit Notenschutz\" ergänzt.

Die Codeliste Jahrgangsstufe wurde im Rahmen der Umstellung auf KDS 4.0 umfassend erweitert.

Da die Codelisten Abiturfach, ArtDerHZB, Foederschwerpunkt und Aufgabenfeld von XSchule technisch zur Verfügung gestellt werden, wurde ihre Version auf 1.0 vereinheitlicht. Das hat auch Auswirkung auf die URI der Codelisten-Werte.

Die Codeliste Kursstatus wurde in den vorherigen XSchule-Versionen über XBildung eingebunden. Mit der Version 1.0 wurde die Codeliste aus XBildung entfernt und wird nun direkt bei XSchule eingebunden.

## Sonstige Änderungen

Es wurde die Klasse Anlage umgesetzt, die eine Übermittlung von Anlagen ermöglicht. XSchule legt sich nicht abschließend darauf fest, wie Anlagen übermittelt werden sollen. Wird die Anlage nicht in die XML-Datei eingebettet, wird davon ausgegangen, dass sie über den Dateinamen und das verwendete Übertragungs- bzw. Auslieferungsverfahren eindeutig identifiziert werden kann.

Die Klasse Schulkurs und die bisher nachgenutzte Klasse Kurs aus XBildung wurden vereint. Die Klasse Schulkurs enthält nun alle Eigenschaften der beiden vorherigen Klassen, wobei die Reihenfolge der Eigenschaften verändert wurde.

Zudem erfolgte eine Umbenennung von \"sonderpaedagogischesGutachten\" in \"anlage\". Die Multiplizität wurde auf \"1..n\" geändert und die Beschreibung angepasst.

Die XSchule-Journey wurde überarbeitet und mit den anderen Teilvorhaben harmonisiert, indem nun jeder einzelne Schritt innerhalb der XSchule-Journey beschrieben wird.

## Liste der umgesetzten Tickets

Folgende (intern dokumentierte) Tickets wurden umgesetzt:

- XSC-150: Rolle der Anschrift bei Unterbringung in Kinderheim / Jugendheim klären
- XSC-249: Kernkomponenten in XSchule anwendungsfallspezifisch einsetzen
- XSC-321: Beschreibung zu sonderpädagogischem Förderbedarf und Förderschwerpunkt verbessern
- XSC-322: Codeliste Verpflichtungsgrad überarbeiten
- XSC-325: Beschreibung und Werte von Codelisten, die auf dem Kerndatensatz 4.0 basieren, vereinheitlichen
- XSC-340: Beispielinstanznachricht für Schulbescheinigung erstellen
- XSC-344: Versionierung von Codelisten prüfen und ggf. anpassen
- XSC-347: Codelisten weitestgehend auf sprechende Werte umstellen
- XSC-348: Wechselinstanz Primarwechsel XSC-Journey: ArtDerSchule auf schulartunabhaengige_orientierungsstufe umstellen
- XSC-350: Klasse Anlage erstellen und nutzen
- XSC-351: Codeliste mit \~wert_nicht_in_liste erweiterbar machen
- XSC-352: xbd:Kurs vollständig in Schulkurs einbauen
- XSC-353: Schule statt ausstellendeSchule in Schulbescheinigung verwenden
- XSC-354: ortFruehererGemeindename aus Anschrift löschen
- XSC-355: Schueler in Schulbescheinigung verwenden und schuljahr hinzufügen
- XSC-357: xbd:Ortsangabe nachnutzen
- XSC-358: Codeliste Versetzungstyp überarbeiten
- XSC-360: Eigenschaft Sonderpädagogisches Gutachten zu Anlage verallgemeinern
- XSC-361: Reihenfolge Eigenschaften Schulkurs optimieren
- XSC-364: Herkunft zusätzlicher Werte in XSC Codelisten dokumentieren
- XSC-365: URI in Codeliste Abiturfächer auf XSC an Spezifikation anpassen und Herkunft dokumentieren
- XSC-366: Codeliste Jahrgangsstufe überarbeiten
- XSC-368: Beschreibung der Kernkomponenten anpassen
- XSC-371: Zweite Beispielinstanznachricht für Schulbescheinigung erstellen
- XSC-372: Schulbescheinigung zu einer Erweiterung vom Dokument machen
- XSC-375: XSC-Journey überarbeiten
- XSC-376: Codeliste Kursstatus erstellen

---

<!-- TOC --><a name="version-07"></a>
# Version 0.7

**Veröffentlichungsdatum:** 10.11.2023

**Veränderungen zur vorherigen Version:** Das Modell wurde so ergänzt, dass es erweiterbar ist. Dadurch können insbesondere die Wechselnachricht und die Schulbescheinigung in spezialisierten, z.B. bundeslandspezifischen Anwendungsfällen verwendet werden.

## Liste der umgesetzten Tickets

Folgende (intern dokumentierte) Tickets wurden umgesetzt:

**Änderungen bezüglich des Schulzeugnis**
- XSC-318: niveau umbennen in niveauEQR
- XSC-255: Umgang mit Jahres-/Zwischenzeugnis als Abiturzeugnis erläutern
- XSC-315: Nachweiszeitraum in Zeugnisse aufnehmen
- XSC-327: Schematron-Regeln für schueler.zeugnis.0003 löschen
- XSC-311: Anforderungsniveaus auf KMK beschränken und als Typ-4 umsetzen
- XSC-314: Codeliste Aufgabenfeld an KMK Vorgaben anpassen

**Änderungen bezüglich des Schulwechsels**
- XSC-297: Nutzung von WechselnderSchueler:kommunikation/kontaktmoeglichkeit überprüfen
- XSC-307: Erstellen Codeliste für Förderschwerpunkt
- XSC-317: Reihenfolge von Bezeichnung und Beschreibung ändern
- XSC-310: Erweiterung-Eigenschaft für Wechselnachricht und Schulbescheinigung hinzufügen
- XSC-316: WechselnderSchueler: xbd:Kurs durch xsc:Schulkurs ersetzen

**Sonstige Änderungen**
- XSC-292: Schulbescheinigung als Dokument und neues Unterkapitel I.4.3 aufnehmen
- XSC-184: Typ-4-Codelisten und Eigenschaften für Profilbildung anpassen
- XSC-309: Codeliste mit \~wert_nicht_in_liste erweiterbar machen
- XSC-294: Codelisten Angleich Name (lang)/Name (kurz)
- XSC-296: Nachweise mit XML-Signatur signierbar machen