#### Elisa

Ostdeutschland-Modell
- wurde im Projekt SmartEnergy Ostdeutschland (SmEnOs) erstellt
- Eines der ersten oemof-Anwendungsprojekte
- 6 Knoten auf Bundeslandebene (Strom und Wärme)
- Im status quo werden die Erzeuger aus Kraftwerksdatenbank und energymap abgebildet
- Dispatch-optimierung, keine Investitionsoptimierung
- Fragestellung, die wir beantwortet haben: wie groß ist der EE-Überschuss im Status Quo und in zwei Zukunftsszenarien?

Brandenburg-Modell  
Basis für die Studie „Untersuchungen zur Energiestrategie Brandenburgs“:  
http://reiner-lemoine-institut.de/untersuchungen-zur-energiestrategie-brandenburgs-gaudchau-et-al-2017/  
Im Wesentlichen haben wir die Strom- und Wärmeversorgung in Brandenburg für 2030 simuliert (mit Berücksichtigung der Ziele des Landes für 2030 aus der Energiestrategie) mit besonderem Augenmerk auf die CO2-Emissionen um zu zeigen, dass die Braunkohlekraftwerke nicht einfach weiterbetrieben werden können wie bisher, wenn die Ziele erreicht werden sollen.

- 6-Knoten Modell auf Basis der 5 regionalen Planungsgemeinschaften + Berlin (Strom und Wärme)
- Dispatch-Optimierung
- Nebenbedingungen: Minimum-Export + Maximum-CO2-Emissionen
- Zu diesem Modell gibt es ein git-repository und eine ausführliche Dokumentation: https://github.com/rl-institut/appBBB
- Die Daten sind auf der OEDB

Quartierspeicher-Modell
- Abwandlung von Caros Quartierspeiche-App (auch in SmEnOs bearbeitet)
- 1 Knoten-Modell: Quartier mit x Haushalten, von denen y% eine PV-Anlage haben
- Eigentlich 2 Modelle / Fragestellungen:
- 1. Investitionsoptimierung für jeden Haushalt mit PV: wie groß ist eine kostenoptimale Batterie aus Sicht des HH?
- 2. Investitionsoptimierung für das Quartier: wie groß ist eine kostenoptimale Batterie, wenn die HH sich eine teilen würden (ohne Umlagen für gespeicherte Energie gerechnet)


PTH Grevesmühlen
- Auch in SmEnOs entstanden
- 1-Knoten Modell (Strom und Wärme) der Gemeinde Grevesmühlen (da hatten wir auch Daten bekommen)
- Fragestellung: wie groß sind jeweils Auslastung der Anlagen und Gesamtsystemkosten ggü. status Quo wenn Power to Heat oder Wärmepumpe zugebaut wird?
- Hier haben wir uns außerdem 2 Varianten angeschaut:
- 1. Exportierter Strom wird gemäß intraday-Preisen vergütet
- 2. Exportierter Strom wird nicht vergütet
- Auch hier haben wir umlagen auf strom für PTH nicht berücksichtigt

PTH Potenzial Energievantgarde
- 1-Knoten Modell (Strom und Wärme) der Region Anhalt-Bitterfeld-Wittenberg
- Szenarien: jeweils ambitioniert undd moderat: EE-Zubau sowie Energieeinsparung
- Fragestellungen  
  - Wie groß ist das theoretische Potenzial für PTH in der Region?
  - Wie groß ist das technisch-wirtschaftliche Potenzial für PTH in der Region? (aus Systemsicht in Konkurrenz zu Wärme aus Gas)
  - Wie können PTH und Speicher sinnvoll dimensioniert werden? -> statt Investitionsoptimierung haben wir jeweils PTH und Speicher in 10 Schritten variiert und dann 100 dispatch-Optimierungen pro Szenario durchgeführt (Beispielergebnisgrafiken siehe anbei)

Upcoming:  
WindNODE Energieavantgarde  
- Anknüpfend an die PTH-Analyse
- Die Region in 29 Knoten (Verteilnetzgebiete, hier profitieren wir von openego)
- Fragestellungen: für Zukunftsszenarien: wie viel Netzausbau auf 110 kV-Ebene kann durch Einsatz von Flexibilitätsoptionen vermieden werden?

WindNODE Uckermark  
- Abbildung des Regionalkraftwerks Uckermark (1 Knoten, vorrrangig Strom + Wärme als Senke für PTH)
- Fragestellung: sind die regelungen der Sinteg-VO geeignet, um die systemdienliche Nutzung von abgeregeltem Strom aus EE in bspw. PTH-Anlagen betriebswirtschaftlich darzustellen? Welche anderen rechtlichen Rashmenbedingen werden ggf. benötigt?


#### Birgit

ich bin hauptsächlich gerade an den libs zur Generierung von Einspeisezeitreihen im Rahmen von open_FRED. Das Projekt habe ich schon auf die Homepage gestellt.

#### Hendrik

Ich entwickle ein Stakeholder-Empowerment-Tool.
Das Tool ist Web-basiert (Django) und nutzt Oemof (eventuell auch noch andere Tools) als Simualtions-Backend.
Damit sollen anhand von vordefinierten Szenarien Fragestellungen diskutiert/schnell nachgerechnet/visualisiert werden.
Die Szenarien können mit dem Tool geladen werden, teilweise angepasst werden und anschließend simuliert/optimiert werden.
Der Ablauf ist ungefähr folgender:

Szenario auswählen:
- alle Szenarien in einem Ordner (später eventuell auch DB) werden angezeigt und können ausgewählt werden
- Modul wird dynamisch importiert (spezieller Aufbau nötig: das Modul muss mindestens die Funktion "create_energysystem(**parameter)" enthalten, anhand derer später das Energysystem erstellt wird)
- (wenn vorhanden) wird eine zugehörige Config geladen (im selben Ordner mit demselben Namen + ".cfg", statt ".py")

Parameter anpassen (nur mit gültiger Config-Datei):
- anhand der Configdatei werden "Formwidgets" für die Einstellung von Parametern erzeugt und angezeigt
- die eingestellten Parameter werden in der anschließenden Erstellung des Energysystems genutzt (Beispiel: Dropdownmenü für Auswahl eines bestimmten Lastgangs - dieser Lastgang wird anschließend bei der Erstellung des Energysystems als "Demand-Zeitreihe" verwendet)

Setup des Energysystems (noch nicht komplett implementiert - aufwendiger!):
- das Energiesystem wird mit obigen Parametern erstellt
- für jede Komponente des Energiesystems wird ein Formwidget erstellt, indem die Defaultwerte und -zeitreihen angezeigt und editiert werden können
- verändert man Komponenten, werden diese anschließend Energiesystem angepasst

Ergebnisse:
- das Energiesystem wird mit seinen Anpassungen optimiert
- für die Optimierung wird (falls vorhanden) die Funktion "simulate(energysystem, **kwargs)" aus dem Modul verwendet (muss als Rückgabewert das results-dict haben), oder eine default-Funktion verwendet
- verschiedene Ergebnisfunktionen werden berechnet
- noch nicht implementiert: für die Ergebnisfunktionen kann (falls vorhanden) die Funktion "get_results()" (oä.) aus dem Modul verwendet werden (es müssen pandas.Series oder Dataframes + layout übergeben werden), andernfalls wird eine default Funktion (LCOE, Investment, Energieflüsse, usw.) verwendet.
- die pandas werden mittels Highcharts visualisiert


#### Sarah

im  Bereich Systemauslegung und -Optimierung von Micro-Grids oder Mini-Grids gibt es Bedarf für ein neues Tool. Die Hauptprobleme der weit verbreiteten Tools liegen vor allem in der fehlenden Transparenz, den fehlenden Erweiterungsmöglichkeiten/Anpassbarkeit und Verfügbarkeitgrenzen von freizugänglichen Daten.  Da zurzeit kein Tool existiert, welches allen Anforderungen gerecht wird, werden an vielen Stellen ähnliche Codes geschrieben, was zur kontinuierlichen Wiederholung ähnlicher oder teilweise sogar identischer Arbeitsabläufe führt .  Ich benutze nun Oemof, da es wichtige Anforderungen bereits erfüllt (zB dass es open-source ist sowie modular und generisch ist; kollaborativ entwickelt wird; in eine community eingebettet ist, die sich mit Open-Access beschäftigt ; usw. ) und prüfe, inwieweit es den weiteren speziellen Anforderung für Mini-Grids gerecht wird. Aktuell baue ich ein reales Inselsystem nach und evaluiere aktuell Dispatch Strategien (Controller Strategien). Außerdem habe ich eine neue Komponente zu Oemof hinzugefügt, die einen linearen Zusammenhang mit offset zwischen Input- und Outputströmen zulässt und somit gut geeignet ist um Kraftstoffverbrauch von Dieselgeneratoren zu modellieren.

Kurz: Will ich Oemof als Basis für eine Micro-Grid App/Libary benutzen.


#### Jonathan

Wir setzen oemof in WindNODE ein, in 2 verschiedenen Regionen für unterschiedliche Fragestellungen. Hier die wichtigsten Punkte:

1) Kraftwerk Uckermark
- Wieviel Abregelung lässt sich vermeiden durch den Einsatz von Flexibilitätsoptionen? Welche Flex.opt. und wie zu betreiben? (PTH, PTG, DSM, ...)
- Wie kann abgeregelter Strom aus energetischer u. ökonomischer Sicht sinnvoll genutzt werden?
- Abbildung von Märkten: Spotmarkt, Regelleistungsmarkt, Angebote am Spotmarkt und Regelleistungsmarkt unter Berücksichtigung von Portfoliosicherheit, evtl. zukünftige Märkte
- Auswirkungen auf den Eigenverbrauch in der Region

2) Region Anhalt-Bitterfeld-Wittenberg
- Modellierung einer 30-Knoten Region
- Kombination von oemof mit unseren Verteilnetzen (dingo/edisgo)  -> mehrstufiges Verfahren: erst mit oemof für gesamtes, reduziertes Regionsmodell, dann detailliert mit AC-Lastflussberechnung
- Ermittlung von Netzausbaubedarf
- Wieviel Netzausbau kann durch Flex.opt. vermieden werden?
- Auswirkungen von Flex.opt. auf den Eigenverbrauch in der Region​
- Investitionskosten


#### Sabine

ich arbeite nicht direkt mit Oemof, sondern mit der Windpowerlib. Sie ist eine Library von Oemof - mit ihr können Einspeisezeitreihen von Windenergieanlagen erzeugt werden, welche dann ein Input für Oemof sein können.

#### Caro

- Berechnung von Speicherkapazitäten in Abhängigkeit von Autarkiegrad und Systemgröße (Region, Stadt, Stadt-Umland, Kommune, Quartier) für regionale Stromversorgungsszenarien (Energieregionen), Region Osnabrück-Steinfurt
- Berechnung von Wirtschaftlichkeit von Quartierspeichern mit Vergleich zu einzelnen Haushaltsspeichern --> Quartierspeicher-App, s. Elisa

#### open_eGo

Für das open_eGo Projekt verwenden wir RenpassG!S für eine einfache Marktsimulation die auf oemof basiert. Das Modell ist unter: https://github.com/znes/renpass_gis zu finden und verwendet folgendes Szenario-Setting: https://github.com/znes/FlEnS/tree/features/ego-timeseries/open_eGo. 
Im wesentlichen werden hierbei stündliche Kraftwerkseinsätze für die weitere Netzberechnung berechnet und vorgegeben.