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