**FRIDAY 11 am - GROUP SCREENSHOT!**

## Date

from 2nd to 4th of December, 2020

## Protocol

Please use the following etherpad for notes during the sessions:

[https://etherpad.wikimedia.org/p/oemof-developer-meeting-winter-2020](https://etherpad.wikimedia.org/p/oemof-developer-meeting-winter-2020)

## Agenda

> **Note:** If you do not have write access to the wiki, just add you points at https://github.com/oemof/oemof/issues/80.

Meeting room: https://bbb.zfn.uni-bremen.de/b/uwe-cgt-coo-yn2 (open during the conference hours).

#### Wednesday, 02.12.2020

| Time  | Chair     | Topic                               |   |   |
|-------|-----------|-------------------------------------|---|---|
| 09:00 | uvchik    | Welcome / Reports from the packages |   |   |
| 10:00 | p-snft    | Foundation / association            |   |   |
| 11:00 | p-snft    | Function signatures                 |   |   |
| 12:00 |           | **lunchtime**                       |   |   |
| 14:00 | fwitte    | Integration of TESPy                |   |   |
| 15:15 | c-moeller | Website                             |   |   |
| 16:30 | fhell, e-zolotarevskaya | Multiperiod Optimization |   |   |

#### Thursday, 03.12.2020

|     Time |     Chair      |     Topic                                                        |   |   |
|----------|----------------|------------------------------------------------------------------|---|---|
| 09:00    | p-snft         | Structure   of solph 1                                           |   |   |
| 10:45    | uvchik         | Structure of solph 2: Model   classes and the EnergySystem class |   |   |
| 12:00    |                | **lunchtime**                                                    |   |   |
| 14:00    | gnn/uvchik     | oemof.network                                                    |   |   |
| 15:15    | joroeder, jnnr | DHNx                                                             |   |   |
| 16:30    |                | optional session                                                 |   |   |
| 20:00    |                | virtual social event                                             |   |   |

#### Friday, 04.12.2020

| Time  | Chair       | Topic                                                                                 |   |   |
|-------|-------------|---------------------------------------------------------------------------------------|---|---|
| 09:00 | joroeder    | Plenum   Session: Decisions wanted!                                                   |   |   |
| 10:00 | fwitte      | Using iPython Notebooks in   some parts of the online documentation                   |   |   |
| 11:00 | smartie2076 | Building on experience: What   to take from individual models for the oemof-community |   |   |
| 12:00 |  | Feedback & Closing |   |   |


## Attendees 

* p-snft,
* [joroeder](https://github.com/joroeder)
* c-moeller
* [fwitte](https://github.com/fwitte)
* [uvchik](https://github.com/uvchik)
* jnnr
* cfoth
* baumbude
* ckaldemeyer (only for one session on Friday)
* [Bachibouzouk](https://github.com/Bachibouzouk)
* e-ske
* a-west1
* [jokochems](https://github.com/jokochems)
*  tscherwath (Tim)
* lens17
* [günni](https://github.com/gnn) (First possible attendance: Wednesday, 14:00)
* unndreay
* [steffen](https://github.com/busiing)
* AntonellaConsolinno
* c-koehl

### Collection of Topics

#### Welcome / Reports from the packages
* Welcome and general announcements
* Reports from the packages:
    * oemof-solph:
    * oemof-thermal: c-moeller
    * demandlib:
    * DHNx: joroeder
    * tespy:
    * feedinlib:
    * oemof-tabular:
* Would organise: uvchik
* Interested: uvchik, cfoth, joroeder, c-moeller, e-ske, a-west1, jokochems, lens17, unndreay

#### Foundation/ association
* Included subtopics: Current status of the process
* Would organise: p-snft,
* Interested: joroeder, c-moeller, uvchik

#### Website
* Included subtopics: Self-hosting, Financing, Userforums, Design and Maintenance, Picture licences
* Would organise: c-moeller
* Interested: p-snft, fwitte

#### Function signatures
* Included subtopics: **kwargs vs. explicit args, harmonising oemof packages (e.g. solph and TESPy), https://github.com/oemof/oemof-solph/issues/729, https://github.com/oemof/oemof-solph/pull/727
* Would organise: p-snft,
* Interested: fwitte, uvchik, cfoth, joroeder, e-ske, a-west1, jokochems, lens17, unndreay

#### Structure of solph 1
* Included subtopics: separation into blocks/ components/ custom/ etc.; https://github.com/oemof/oemof-solph/issues/588#issuecomment-686462159
* Would organise: p-snft
* Interested: joroeder, c-moeller, uvchik, jnnr, cfoth, e-ske, jokochems, lens17

#### Structure of solph 2: Model classes and the EnergySystem class
* Is the model part of the energy system or the energy system part of the model?
* Shall we reopen [#315](https://github.com/oemof/oemof-solph/issues/315)
* Why are there no results in the EnergySystem.results attribute?
* How do we want the structure of these classes in the future?
* Would organise: uvchik
* Interested: joroeder, c-moeller, e-ske, jokochems

#### Integration of TESPy
* Included subtopics: using oemof.network base classes in tespy, share plotting capabilities
* Would organise: fwitte
* Interested: p-snft, fwitte, cfoth, joroeder, a-west1, lens17

#### Plenum Session: Decisions wanted!
* Would organise/chair: joroeder
* Pitch your issue! Place for open issues with open decisions
* Procedure (max. 10 min per issue): pitch - discussion - decision 
* If you want to have a feedback/decision on your Issue, please add your Issue and Name here:
   * [#83](https://github.com/oemof/oemof/issues/83) joroeder
   * [#558](https://github.com/oemof/oemof-solph/pull/558) -> uvchik

#### DHNx
* Discussion of further developments/improvements
* Session for people who are interested in the development of DHNx
* Would organize: joroeder, jnnr
* Interested: p-snft, a-west1, lens17

#### Using iPython Notebooks in some parts of the online documentation
* Discussion of up- and downsides, challenges for implementation
* Session for people who are interested or have experience in integration of ipynb into readthedocs
* Would organize: fwitte (no experience, want to see, whether using ipynb for example documentation is beneficial)
* Interested:

#### Multiperiod Optimization
* We want to implement multiperiod optimization covering several different timelines at the same time. A major usecase would be to have sampling based assessments of interventions, like ancillary service demands.
* Would organize: fhell, e-zolotarevskaya
* Interested: c-moeller, joroeder, cfoth, e-ske, a-west1, jokochems, lens17
+ **not possible on Thursday**

#### Building on experience: What to take from individual models for the oemof-community
* Presentation of models based on oemof from a dev perspective - what can we learn from individual projects?
* Structure: Model presentation for 5 minutes, learning outcomes/difficulties/oemof issues/reusable code 5 minutes, 10 minutes discussion how we could create synergies/oemof improvements
* **If you can imagine presenting your model from a dev perspective, please comment in [this issue](https://github.com/oemof/oemof/issues/84)**
* Included subtopics:
    * [Multi-Vector Simulator](https://github.com/rl-institut/multi-vector-simulator/) (smartie2076): ES Graph, drag-and-drop, learning outcomes for tool development
    * ENaQ Meta Model (p-snft): Adapted `solph.custom.Link`
    * Using oemof-solph in real world applications ([Consolinno Energy GmbH](https://consolinno.de/) [c-koehl](https://github.com/c-koehl))
* Would organise: smartie2076 (Martha Hoffmann, RLI)
* Interested: p-snft, cfoth, joroeder, e-ske, a-west1, unndreay
* cannot attend but would be very interested in the outcomes (robbiemorrison)


## Copy of live protocol

emof developer meeting, 2-4.12.2020

Please take minutes for every session. Thank you!! :-)


FRIDAY 11 am - GROUP SCREENSHOT! 
FRIDAY 11 am - GROUP SCREENSHOT! 
FRIDAY 11 am - GROUP SCREENSHOT! 

Please send the presentation files to steffen.wehkamp@offis.de
The Slides will be published on the oemof homepage


Reports from the packages

    - TESPy

    - release v0.4.0 planned for the beginning of 2021

    - broader usage / publications made in 2020

    - DHNx

    - district heating networks

    - v0.0.1 released

    - oemof-visio

    - generalized visualization of oemof.solph networks

    - PyPI installation planned

    - potential generalization -> visualize TESPy netowrks (?)

    - demandlib

    - dynamic function included

    - warning / speed up before making it default

    - release is planned

    - oemof-solph

    - actual version: v0.4.1

    - v0.4.2 in dev status

    - feedinlib

    - package maintained

    - improvements are welcome / wanted

    - oemof-thermal

    - release v0.0.4 is current one

    - next release (after using and testing all components in projects) should be v0.1.0

    - oemof-network

    - release is upcoming

    - oemof-tabular

    - generic interface for data read in from spreadsheets

    - facade components on top of solph components

    - pull request for update to current oemof.solph version v0.4.1

    - paper upcoming

    - windpowerlib

    - v0.2.1 is upcoming

    - code has been sped up



oemof foundation

PR for foundation statute (in German) is here: https://github.com/oemof/oemof/pull/79
Next orga meeting is 14.12.2020 17-18 Uhr --> Please write your name here if you like to join:
    - Caroline Möller
    - Johannes Röder
    - Patrik Schönfeldt
    -
Foundation meeting will be at the next developer and user meeting in spring 2021


Function signatures
- discussion on using args vs. (optional) key word arguments (kwargs) or specifying explicit kwargs
- in existing packages the usage is not completely consistent

    - typos are not caught -> due to using kwargs (example: argument "imputs" is feasible when using kwargs not further specified)

    - TESPy: kwargs spell check included (in setter); elsewhise error is thrown if kwarg is not included

    - oemof.solph: kwargs dict, i.e. kwargs not further specified, are used for some components; kwargs that are not further used by the components won't do anything

- discussion

    - setattr, getattr as generic python approaches for getting / changing attributes of an object after instantiation

    - expected arguments to be explicitly defined within function header -> should be the standard

    - add further (optional) attributes in kwargs

    - use / allow default values for arguments (?)

    - inheritage: problem if there are two base classes -> unclear which base class should get the arguments passed

    - include type checking for kwargs (?)

- conclusion

    - use explicit kwargs specification; drop kwargs dict

    - extra_kwargs or custom_args (https://github.com/oemof/oemof-solph/pull/727#issuecomment-709357527) as a name for additional kwargs (dict structured)



Integration of TESPy
- time step width required by oemof.network and not for TESPy
- oemof.network classes do not have high level functionality
- using the same attribute names in TESPy as in oemof.network might enable plotting etc. defined in oemof.network
- a bus does not connect with a component similar to components with different components, this would not be allowed in graph theory
- what attributes do the oemof.network classes actually need and what attributes should be in the respective package classes
- oemof.network should provide the graph representation
- networkx (or similar) would be nice, using oemof.network as own tool has historical development reasons


oemof Website
https://github.com/oemof/oemof/issues/41#issuecomment-736693396

1) Overview: completed todos since last meeting
Steffen hat eine about oemof Seite erstellt: https://oemof.org/about-oemof/
und bastelt noch etwas dran rum

2) Lean design: Community, Code, News → What do you think?
- Caro hatte individuelles Website-Seminar mit Vorschlag für ein viel schlankeres Design
- Caro: schreibe Vorschläge in Issue
- Relaunch-Termin könnte mit Vereinsgründung passieren
- dafür auch erst Self-Hosting

3) Who can do what? Support by student assistant?

4) Picture licenses
- am einfachsten: alle Bilder der Website mit einer Lizenz --> Rechteinhaber fragen "Inhalt dieser Website kann als CC-BY verwendet werden" (mit Ausnahmen, z. B. für Projektlogos) --> Caro kümmert sich

- Bullet points adapted for oemof framework

Offene Fragen:
    - Newsletter bei Self-Hosting
    - Zeitliche Abfolge: Vereinsgründung erst im Mai, Hosting nur bis Februar
    --> Orga-Termin im Januar, Caro schickt Termin


Multiperiod optimization

-> presentation about how to implement flexibility  -> multi period optimisation
- flexibility options for larger timescales
- multiple copies of the same periods --> couple these periods (inter-period constraints)
- ancillary service --> additional demand as expected
- same copies except for the additional demand - the copies have to talk to each other to optimize the installed capacities
- appending timeseries seems as a solution instead of using multi period optimisation
- timeline for additional demand has to be the same for every day, profile and height is not known before has to be optimized, absolute profile is an output of the optimization
--> implement a new constraint, e.g. as periodic flow
- The level in the storage component should be the same at beginning and end of each period and also at beginning and end of the whole simulation
=> problem can be solved by two features: (multiperiod optimization is not necessary)

    -  periodic profiles

    - periodicially constrained storage

Adding 
Or: create n copies of an energy system within an energy system (with for-loop) and use equate-variables constraint https://oemof-solph.readthedocs.io/en/latest/reference/oemof.solph.html#oemof.solph.constraints.equate_variables
The second approach seems simpler and requires no additional components.
- an (additional) interest in having multiperiod investment support is there, though


Structure of solph

Session 1

- The solph network should be subdivided into components, busses, and flows.
- All components (also Sink/Source/Transformer) including the corresponding Blocks go to the "components" submodule.
- Experimental components will be located in solph.components but can be imported from solph.experimental.
- We will try to derive classes InvestmentFlow and NonConvexFlow from the Flow class, in the process "solph.options" will be removed.
- There will be basically three folders:

    - _components -> contains all components and blocks

    - _flows -> will contain Flow, NonConvexFlow and InvestmentFlow

    - _buses

    - Should these be "private" to show users tey should import from solph?

- custom will become solph-experimental
- solph.Sink (and others) might be just in solph/__init__.py

(cf. https://github.com/oemof/oemof-solph/issues/588#issuecomment-686462159)

Session 2

    Shall we reopen #315 https://github.com/oemof/oemof-solph/issues/315

    What results can be found in the EnergySystem.results attribute?

    EnergySystem (class oemof.network.energy_system.EnergySystem): timeincrement vs. timeincrement and temporal und BaseModel.timeincrement

    at the moment, it is possible that timeindex contradicts timeincrement

    -> decision: either a timeindex OR a timeincrement must be given (pyomo just needs a timeincrement)

    timeindex does not necessarily have to be a mandatory parameter

    Idea: suspicious user warning if timeindex and timeincrement are both set and inconsistent

    Idea: as "quick-fix" write above idea as TODO in docstring so that users can at least find the info that "timeindex and timeincrement are both set and inconsistent" could be a problem (the info that pyomo only needs a timeincrement could also be in the definition of `timeincrement` parameter of `EnergySystem` class)

    Is the model part of the energy system or the energy system part of the model?

    Within oemof.solph.models.BaseModel:

    try to construct timeincrement from timeindex if not explicitly stated -> If timeindex frequency cannot be detected, an Error is thrown; background: all parameters are set per (full) timeincrement

    results processing

    EnergySystem results vs. Model results -> multiple results processing routines for storing the model's result

    EnergySystem attribute results vs. Model method results

    EnergySystem as an attribute of the Model


    Is the model part of the energy system or the energy system part of the model?

    Model --> pyomo 

    EnergySystem --> solph


    Derzeit, Model pack results in EnergySystem


    Should EnergySystem have a compute method? --> Yes!


    Anmerkung als oemof-beginner zum timeIncrement: in meiner Erinnerung ist das teilweise noch nicht konsequent umgesetzt, das müsste man überall nochmal durchgehen. z.B. fehlt es m.E. bei flow hier: _positive_gradient_flow_rule, _negative_gradient_flow_rule, _objectiv_expression -> variable costs



Session: oemof.network

question from the morning sessions:
    - what should stay in the network, and what should be moved to oemof-solph?


- Node = Superklasse
- Klassen Inputs/Outputs: Bookkeeping für garbage collector
- Metaclass: Nur für deprecation warnings


Session: DHNx

- Overview of DHNx library (see presentation)

    - simulation part: checked compatility to tespy, but not followed up


- bidirectional flows:

        - not 100 % tested, some features (e.g. NonConvex) will not work, as flow > min, not |flow| > min


- Interesse an Updates zu Simulation model:
    - Patrik (p-snft), Felix Panitz (baumbude)

Usecase: Finde die niedrigste Vorlauftemperatur, bei der das Netzwerk die geforderte Wärme noch übermitteln kann. Vorschlag: Einfaches Beispiel abgeleitet vom simulation-Beispiel mit iterativer Lösung (oder über verschiedene Snapshots in einem Rutsch).


Social event

https://play.google.com/store/apps/details?id=com.QuantumfrogGmbH.ChangingtheGameNeighbourhoodEdition

Decisions wanted
- issue #83: Permission level of "oemof developer group" team
- issue #558: allow transformer conversion factor = 0
- issue #728: Rename transformer to converter

Using iPython Notebooks in   some parts of the online documentation
- Integration of jupyter notebooks into readthedocs seems reasonable
- Sphinx allows for easy matplotlib integration

What   to take from individual models for the oemof-community
- Multi-Vector Simulator

    - optimizes dispatch of sector-coupled energy system

    - oemof-solph with main components

    - dict + json -> exchange data in json format is made simple

    - csv files used -> thinking of switching back to oemof-tabular

    - pytests -> start pytests from the start! (integration afterwards is not so easy)

    - pytests necessary for journal of open source software

    - workflow: 1. RTD; 2. PR with checkboxes, ...

    - graph plotting integrated in oemof-visio (see reports from the packages)

    - autoreport is implemented (plotly-dash; HTML)

    - GUI will be build around MVS -> drag & drop definition of energy system (drawflow -> JavaScript library)

- ENaQ

    - subsidies

    - CHP modeling faced problems due to changed KWKG (buying and selling one at a time) -> solution: new link component -> two nodes at both sides -> no tranportation from internal to internal; no transportation from external to external (without binary vars)

    - solar thermal infeed at three heat levels possible

    - shared limit between heat storages at the different temperature levels

- oemof in Consolinno Energy GmbH

    - optimization modeling; provided in docker -> Kubernetes

    - idea: automated modeling; issue with modeling buses; intuively only one commodity bus -> determine minimum amount of bussess

    - adjacency matrix used for bus creating

    - schedule for flows (merge request pending, but almost resolved)

    - non-equidistant timeindex included

    - working on further components

    -> future vision: oemof as optimization backend



Feedback round

    Getting into some nerdy-stuff (oemof core) in the specific sessions - need to make new people interested into the core of oemof 

    A lot of new faces

    Nice that a social evening was organized!

    Chance of real-life meeting next winter! Yay!

    Interesting to learn about history/decision structure about oemof, as this eases understanding


Orga-Stuff

    Steffen collects the slides of the sessions -> everyone who agrees to publish them on the website, please send them to him

    Real-life meeting in Bremen still pending

    If it is an online event there should be be a different set of organizers -> spontaneous

    Next meeting 5-7 may 2021? -> user and developer meeting

    If you have new projects/models/publications, you can also have a post on the oemof-website! Please contact Steffen for this.


Maybe some lessons learned for the next digital meeting:

    Fixing the date worked out well in the feedback round

    BBB > DFN as a presentation tool

    Publish meeting link!

    Remember to announce a group photo appointment

    Presenters should indicate their availability to present for the agenda

    Maybe a preliminary agenda 3 weeks before to attract people and 1 week before the final one (so that personal meetings are not during interesting slots)

    Social event is cool: Next time presentation karaoke? (digital)