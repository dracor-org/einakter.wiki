Die Datenfelder der [YAML-Datei](https://github.com/dracor-org/einakter/blob/master/data.yaml) kurz erläutert:

* **slug:** Names des Autors und Name des Einakters (in Kleinbuchstaben, Wörter verbunden mit Bindestrichen, wird als URL für die Einzelansicht benutzt)
* **author:**
  * **name:** Nachname, Vorname
  * **pseudonym:** Pseudonym, falls für den Erstdruck verwendet (die Angabe "Anonym" ist auch möglich)
  * **wikidata:** Wikidata-ID des Autors
* **title:** Titel des Einakters (wenn möglich nach dem Erstdruck)
* **subtitle:** Untertitel des Einakters (wenn möglich nach dem Erstdruck)
* **numberOfScenes:** Anzahl der Szenen des Einakters
* **created:** Jahr der Entstehung
* **printed:** Jahr des Erstdrucks
* **premiered:** Jahr bzw. Tag der ermittelten Erstaufführung (1xxx bzw. 1xxx-xx-xx)
* **editions:**
  * **title:** Verlagsort und Verlag, gefolgt vom Erscheinungsjahr (ggf. ergänzt um Seitenzahlen)
  * **url:** Link zu einer gescannten Version der jeweiligen Ausgabe
* **comment:** Freitext für Besonderheiten und andere Kommentare
* **keywords:** Liste mit Stichwörtern (ein Stichwort pro Zeile)
* **ids:** Identifier für DraCor und Wikidata, falls vorhanden
* **cast:** Personenliste gemäß Personenverzeichnis, inkl. Personenbeschreibung, falls vorhanden
  * **name:** Name der Figur
  * **gender:** Geschlecht der Figur (F, M, U)
* **setting:** Angabe zum Schauplatz, wenn möglich zitiert nach der Erstausgabe
