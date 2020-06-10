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
* **formalia:** Liste mit Formalia (ein Stichwort pro Zeile, etwa "Prosa", Blankvers", "Alexandriner")
* **basedOn:** Angabe zu literarischen (meist wohl fremdsprachigen) Vorlagen, falls vorhanden.
* **dictionaries:**
  * **bibliographia:** Bibliographia dramatica et dramaticorum. {+ Abteilungs-, Band- und Seitenangabe}
  * **dramenlexikon:** [Dramenlexikon des 18. Jahrhunderts](https://de.wikipedia.org/wiki/Dramenlexikon_des_18._Jahrhunderts) (2001). {+ Seitenangabe}
  * **kotzebue:** [Kotzebues Dramen – Ein Lexikon](https://de.wikipedia.org/wiki/Kotzebues_Dramen_–_Ein_Lexikon) (2011). {+ Seitenangabe}
* **editions:**
  * **title:** Verlagsort und Verlag, gefolgt vom Erscheinungsjahr (ggf. ergänzt um Seitenzahlen)
  * **url:** Link zu einer gescannten Version der jeweiligen Ausgabe (falls vorhanden, sonst leer)
* **comment:** Liste mit Besonderheiten und anderen Kommentaren (ein Kommentar pro Zeile)
* **keywords:** Liste mit Stichwörtern (ein Stichwort pro Zeile)
* **ids:** Identifier für DraCor und Wikidata, falls vorhanden
* **cast:** Personenliste gemäß Personenverzeichnis, inkl. Rollenbeschreibung, falls vorhanden
  * **name:** Name der Figur
  * **isGroup:** (optional: "true", wenn es sich um eine Gruppe von Personen handelt)
  * **role:** Rollenbeschreibung (optional)
  * **gender:** Geschlecht der Figur (f, m, u)
  * **castGroup:** (falls gemeinsame Rollenbeschreibung von Figuren)
    * **name:** Name von Figur 1
    * **gender:** Geschlecht der Figur (f, m, u)
    * **name:** Name von Figur 2
    * **gender:** Geschlecht der Figur (f, m, u)
    * **role:** gemeinsame Rollenbeschreibung (etwa "beider Kinder")
* **setting:** Angabe zum Schauplatz, wenn möglich zitiert nach der Erstausgabe
