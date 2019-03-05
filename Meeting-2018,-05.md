## Date

The developer meeting will take place in Magdeburg in May 2018. starting on Monday 07.05.18 at about noon and ending on Wednesday, 09.05.18 also about noon.

## Venue

OVgU Gebäude 29  
Mo and Wed: Room 301, Tue: Room 018!  
Universitätspl. 2   
39106 Magdeburg   
<http://www.openstreetmap.org/search?query=geb%C3%A4ude%2029%20Magdeburg#map=19/52.13891/11.64581>

## Agenda

Protocols will be collected here [[https://etherpad.net/p/oemof_dev_may_2018]]. For each session, one person should be assigned that writes a protocol.

Protocol is now also included in this wiki page.

### Monday, 07.05.

12:00 - 13:00 Welcome, presentation of subjects and grouping of sessions.  
13:00 - 14:30 1st session  
14:30 - 14:45 Coffee break  
14:45 - 16:45 2nd session  
16:45 - 17:00 Coffee break  
17:00 - 18:00 3rd session  
18:00 - 18:30 Feedback from the parallel sessions and conclusion

#### Topic: Improving usability

##### Improving the outputlib (uvchik, jnnr, FranziPl, gnn)
 
* Is there a reason why the api of results and param_results differs? https://github.com/oemof/oemof/issues/473
* Node view does not work for parameters   https://github.com/oemof/oemof/issues/475

* Make postprocessing easier with Analyzer object (proposal by Hendrik). https://github.com/oemof/oemof/pull/482
Is there overlap btw. analyser object and outputlib.views.node?
What other postprocessing results could be useful?
**Result:**
Summed operating hours, Summed Production, Mean Production during operation hours, Maximal Production, Minimal Production, Full load hours, Start count, Deckungsgrad Erneuerbare, Summed Excess, max Excess,Summed import, max import

* Why aren't the results written back to the nodes and flows?
**Result:** If you want to solve an energy system several times, you want to know which parameters have been set before, which were optimisation variables set by the solver.

* Is it sensible to ask for a function that gives all sequences as one dataframe?
**Result:** If you need it, implement it.

* What about a unit system, similar to tespy?
  
##### How can we improve the documentation? (FranziPl, c-moeller, fwitte*, gnn)
How can technical and mathematical description of components become more clear? 
Discussion of a proposal from the experiences in oemof_heat:  

**Decision:**
* Solph-doku: Energy technical perspective: Description of a component in continous text, all equations with math. symbols (auch die, die in der API-Doku stehen), translation btw symbol and meaning, example, possibly with pictures.
* API-doku block: only those formulas that appear in the code block (like already done), but with math. symbols, a translation between formulas and meaning and variable name in oemof. Also, a link to the solph-doku should be there.
--> FranziPl will create a PR.
    
Related issues:
  * Add mathematical description to docstrings https://github.com/oemof/oemof/issues/428
  * Docstring of GenericInvestmentStorageBlock  https://github.com/oemof/oemof/issues/479

  

#### Topic: Modeling practice

##### pvlib  (c-moeller, FranziPl, fwitte)
How do people use the pvlib? Are there any experiences in modeling solar thermal plants / Concentrating solar power?
**Result:**
* I think we can calculate the angle of incidence, shadowing and solar losses with the pvlib. For the concentration of solar thermal collectors we should develop an extra module. 
* Where would be the best place: pvlib, solarlib, feedinlib, source in oemof?
Lage am Hang: Verschattung (evtl. besser grob abschätzen)
Uwe has implemented a solar thermal simulation in octave.
TESPy could provide characteristics that could be used in oemof (z. B. conversion factor)
pvlib allows to write a custom model chain, one does not have to use the provided model chain.
Viele Vorberechnungen nötig bei Wärmekomponenten: Herausforderung: Gute Anbindungvon Vorberechnungstools für Zeitreihen abhängig von Temperaturniveaus.
Konzept: Berechnung der eingestrahlten Leistung mit pv-lib (unter Angabe von Nachführung, etc.). Im nächsten Schritt womöglich TESPy, um Charakteristiken zu berechnen. Daraufhin Eingang als Zeitreihe in oemof.
Reflection coefficient is dependent on incident angle. (tau depending on theta) 
Efficiency at constant ambient temperature depends on temperature of fluid. The efficiency curves is provided by the producer of the panel.
**How to proceed**:
Are there existing databases for technical parameters, or do we have to start compiling a collection?
Berechnung des optischen Wirkungsgrades vor TESPy ausgelagert vorschalten.
Pull request auf TESPy

##### Demandlib (jnnr, c-moeller, gnn) Essensthema
* How is the demandlib used currently, what are expectations? What sources for data do people use? Is there open data?

##### TESPy  (jnnr, fwitte, c-moeller, gnn)
* What class of problems can TESPy solve? **Answer:** It can calculate the stationary operation of thermal systems.
* How can TESPy be adopted by a larger community? **Answer:** It can be adopted in oemof_heat and other projects.
* Could there be interfaces with oemof/oemof?
* Can tespy be used in oemof_heat? **Answer:** Yes, it could be of help in many cases.
* How to build a DHN model in TESPy: 
    Vor- und Rücklauf, Drosseln, Verbraucher
    Gruppieren von Komponenten.
    Stückweiser Aufbau des Netzes
    Festlegen der Wärmeverluste: z.B 0.5 K für einen Rohrabschnitt.
    Auslegung für einen Betriebszustand: Dämmungsstärke
    Berechnung des Verhaltens im Offdesign
    
   Anmerkung Uwe: Bei Definition von Parametern in Excel sheets zum Einlesen python verwenden, das verringert Fehlerwahrscheinlichkeit. 
   Auf github als csv-collection.
   Excelreader problemspezifisch designen.


##### Other
* Component for a stratified thermal storage. (jnnr, twitte, gnn)
* Representing nonlinear relations in LP/MILP (twitte, jnnr, gnn)
  **Results:**
  piecewise linearisation with SOS2, treating bilinear terms with McCormick envelopes.
  Reference: Steck 2013: Entwicklung und Bewertung zur Einsatzplanung von virtuellen Kraftwerken
  
Bar discussion
* demandlib
* are there better names for TESPy?

### Tuesday, 08.05: House 29 - Room 018
On Tuesday, the [oemof user meeting](https://github.com/oemof/organisation/wiki/oemof-user-meeting,-May-2018) takes place in parallel. Therefore we move to a smaller room on Tuesday. These are the time blocks of the user meeting:

10:00 - 10:30  
10:30 - 11:30  
11:30 - 12:00  
12:00 - 13:00 Lunch break  
13:00 - 15:00  
15:00 - 15:15 Coffee break  
15:15 - 17:15  
17:15 - 18:00  
18:00 - 18:30  

#### Topic: oemof-core

* Are extra constraints created by busses with only one in and outflow a performance issue?
* How could another library parallel to oemof-solph be integrated in oemof? 
* Automatic creating of buses when instantiating components <https://github.com/oemof/oemof/issues/304#issuecomment-370464133>
* How do we see models, scenarios, energy-systems...? <https://github.com/oemof/oemof/issues/140#issuecomment-370465145> What is the status of this discussion?
* Restructuring of `EnergySystem` and `Model` structure
**Result:** A sketch of different design ideas and current usage would be useful for the discussion on further development. We should collect them at one place (or collect links). [[https://github.com/oemof/oemof/issues/315]]

* Why can't we model only one timestep? (c-moeller) - could be interesting for timestep models; according to mloenneberga (Sarah) the problem in oemof is the storage state of charge restriction
**Result:** At the moment, this issue does not bother any of the attendants of the dev or user meeting. 

* Which modes of collaboration can we propose to a project like the MINLP project at TUB? http://www.energietechnik.tu-berlin.de/menue/forschung/laufende_projekte/minlp_optimierung/
* Do we want dictionaries as attribute? In the `param_results` the dictionary is dissolved [PR437](https://github.com/oemof/oemof/pull/437)
* How can dictionary attributes be written in the param_results?
**Results:** 
Francesco uses Data containers, a class he defines in tespy, to handle attributes with several dimensions
results stores all the results, param_results are kind of superflous, as we have all the information in the energy system --> Uwe will speak with Simon on what developments are planned

### Wednesday, 09.05

9:00 - 10:30 Session  
10:30 - 10:45 Coffee break  
10:45 - 12:00 Session
12:00 - 13:00 Lunch  
13:00 - 14:30 Session  
14:45 - 16:00 Extended afternoon session / Goodbye  

#### Topic: oemof cosmos and community

* wishlist and tasks of last developer meeting (<https://github.com/oemof/organisation/wiki/Developer-Meeting:-Protocol-and-Subsequent-tasks>)
* licensing under oemof-developer group (<https://github.com/oemof/oemof/issues/406>).
* We have the possibility to give an introduction into oemof at the Summerschool supported by the WorldBank; who can create a WS/Tutorial... to spread oemof? maybe you can discuss who would join a group to prepare that (topic from Berit who will not be there) **Result:** Actions have already been taken.
* Adapt the oemof.org front page to emphasize more the "uniqueness" of oemof (more community, less technical properties of the energy system modelling ("every model can do that")). The description of oemof here could be a start: https://forum.openmod-initiative.org/t/your-opinion-on-current-open-models/692 (c-moeller)
**Results:** Caro can make a proposal and distibute it for discussion. Discussion via issue (screenshots are also possible).
* Bus/Truck factor: How to practice sustainable software development as a community?

### Feedback
* It was fun. Hopefully TESPy can be further integrated in the oemof cosmos.
* It was a good opportunity to enter the community.
* The meeting made clear that the boundary btw. users and devs are not strict. Maybe the different subjects are more important.
* We have to think about how to handle how much user service we can supply. Maybe more of this can come from the users.
* We could ask beforehand what people are interested in.
* The last session when we split up was maybe most productive.
* Günni could help more with the agenda setup next time.
* Broader introduction, e.g. short presentation of oemof and its background would be helpful.
* Franziska could give an intro to oemof.
* We need time limits on talks.
* The developer meeting got kind of in the background. For next time maybe set better boundaries (maybe: working groups for user and developer specific topics?)
* We could ask the users beforehand, if they already have experience with subjects (e.g. own constraints, MILP, etc.). Then ask for contributions and support to organize the meeting (e.g. introduction talk, how tos: contribute, git, PR) - being part of the community is on the one hand code, and on the other hand to prepare something at the user meeting
* Working groups on modelling techniques (predefined examples --> use the working group to model it)
* More example input would be helpful.
* Hard for complete beginners (concrete modelling example? tutorial?) --> maybe split the meeting: 1) beginner tutorial/newcomer round (prepared by users), 2) modelling practice, 3) advanced modelling (insight into developer group)
* User meeting could be held in Milano (at least six more users would contribute) :-)


## Attendants
* uvchik
* gnn
* fwitte
* c-moeller
* jnnr
* FranziPl