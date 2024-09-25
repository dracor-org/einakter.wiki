Die Datenfelder der Datei ["data.yaml"](https://github.com/dracor-org/einakter/blob/master/data.yaml) kurz erläutert:

- **slug:** Names des Autors und Name des Einakters (in Kleinbuchstaben, Umlaute aufgelöst, Wörter verbunden mit Bindestrichen, wird für die URL der Einzelansicht benutzt)
- **author:** (Angabe mehrerer Autoren ist möglich)
  - **name:** Nachname, Vorname
  - **pseudonym:** Pseudonym, falls für den Erstdruck verwendet (die Angabe "Anonym" ist auch möglich)
  - **wikidata:** Wikidata-ID des Autors
- **title:** Titel des Einakters (wenn möglich nach dem Erstdruck)
- **subtitle:** Untertitel des Einakters (wenn möglich nach dem Erstdruck)
- **numOfScenes:** Anzahl der Szenen des Einakters
- **yearWritten:** Jahr der Entstehung
- **yearPrinted:** Jahr des Erstdrucks
- **datePremiered:** Jahr bzw. Tag der ermittelten Erstaufführung (1xxx bzw. 1xxx-xx-xx)
- **formalia:** Liste mit Formalia (ein Stichwort pro Zeile, etwa "Prosa", Blankvers", "Alexandriner")
- **basedOn:** Liste mit literarischen (meist wohl fremdsprachigen) Vorlagen, falls vorhanden.
- **dictionaries:**
  - **bibliographia:** [Bibliographia dramatica et dramaticorum](https://www.degruyter.com/view/mvw/BDD-B). {+ Abteilungs-, Band- und Seitenangabe}
  - **corvey:** [Die Dramen der Fürstlichen Bibliothek Corvey, 1805–1832](https://nbn-resolving.de/urn:nbn:de:bvb:12-bsb00040797-1) (2000). {+ Seitenangabe}
  - **dramenlexikon:** [Dramenlexikon des 18. Jahrhunderts](https://de.wikipedia.org/wiki/Dramenlexikon_des_18._Jahrhunderts) (2001). {+ Seitenangabe}
  - **iffland:** [Ifflands Dramen – Ein Lexikon](http://d-nb.info/992367107) (2009). {+ Seitenangabe}
  - **kotzebue:** [Kotzebues Dramen – Ein Lexikon](https://de.wikipedia.org/wiki/Kotzebues_Dramen_–_Ein_Lexikon) (2011). {+ Seitenangabe}
  - **boerne:** [Ludwig Börne: Dramaturgische Blätter](https://archive.org/details/LudwigBrneSmtlicheSchriftenBd1/page/n231/mode/2up) (1818–1828). {+ Nr., Seitenangabe}
- **editions:**
  - **title:** Verlagsort und Verlag, gefolgt vom Erscheinungsjahr (ggf. ergänzt um Seitenzahlen)
  - **url:** Link zu einer gescannten Version der jeweiligen Ausgabe (falls vorhanden, sonst leer)
- **reviews:** Liste mit zeitgenössischen Besprechungen oder Erwähnungen (eine Besprechung pro Zeile)
- **comments:** Liste mit Besonderheiten und anderen Kommentaren (ein Kommentar pro Zeile)
- **keywords:** Liste mit Stichwörtern (ein Stichwort pro Zeile)
- **ids:** Identifier für DraCor, Wikidata und Weber-Gesamtausgabe, falls vorhanden
- **cast:** Personenliste gemäß Personenverzeichnis, inkl. Rollenbeschreibung, falls vorhanden
  - **name:** Name der Figur
  - **isGroup:** (optional: "true", wenn es sich um eine Gruppe von Personen handelt)
  - **role:** Rollenbeschreibung (optional)
  - **gender:** Geschlecht der Figur (f, m, u)
  - **group:** (falls gemeinsame Rollenbeschreibung von Figuren)
    - **name:** Name von Figur 1
    - **gender:** Geschlecht der Figur (f, m, u)
    - **name:** Name von Figur 2
    - **gender:** Geschlecht der Figur (f, m, u)
    - **role:** gemeinsame Rollenbeschreibung (etwa "beider Kinder")
- **settings:**
  - **description:** Angabe zum Schauplatz, wenn möglich zitiert nach der Erstausgabe
  - **location:**
    - **wikidataId:** Wikidata-ID des Handlungsortes, falls angegeben

Zum Copy-Pasten:

```YAML
---
slug: nachname-titel-des-stuecks
author:
  name: Nachname, Vorname
  pseudonym: Anonym
  wikidata: Q1xxx
title: Titel des Stücks
subtitle: Ein ... in einem Aufzug
numOfScenes: 0
yearWritten: 1xxx
yearPrinted: 1xxx
datePremiered: 1xxx-xx-xx
formalia:
  - Prosa/Blankvers/Alexandriner?
basedOn:
  - Autor, Titel (etc.).
dictionaries:
  bibliographia: 2. Abteilung, Band xx, S. xx–yy
  corvey: S. xx–yy
  dramenlexikon: S. xx–yy
  iffland: S. xx–yy
  kotzebue: S. xx–yy
  boerne: Nr. xx, S. xx–yy
editions:
  - title: "Ort: Verlag 1xxx"
    url: https://books.google.com/books?id=XXXXXXXXXXXX&printsec=frontcover
reviews:
  - Beispielbesprechung mit [Link](https://example.org).
  - Besprechung Nr. 2.
comments:
  - Beispielkommentar mit [Link](https://example.org).
  - Kommentar Nr. 2.
keywords:
  - …
ids:
  dracor: ger000xxx
  wikidata: Qxxx
  weber: Axxxxxx
cast:
  - name: Frau
    role: seine Frau
    gender: f
  - name: Mann
    role: ihr Mann
    gender: m
  - group:
    - name: Kind 1
      gender: f
    - name: Kind 2
      gender: m
    role: ihre Kinder
  - name: Gruppe unbekannten Geschlechts
    isGroup: true
    gender: u
settings:
  - description: >-
      Beschreibung des Schauplatzes (meist unterhalb der cast list), falls vorhanden.
    location:
      wikidataId: Q1xxx
```

Zum Copy-Pasten für (meist aus dem Französischen) übersetzte Titel ("originals.yaml"):

```YAML
---
id:
author: (or authors)
  name:
  wikidata:
title:
subtitle:
language:
yearWritten:
yearPrinted:
datePremiered:
fulltextUrl:
ids:
  dracor:
  wikidata:
```
