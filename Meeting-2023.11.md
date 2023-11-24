# Place, Date, How to get there

- Place: Fraunhofer UMSICHT, Osterfelder Straße 3, 46047 Oberhausen; Co-working Space in Building A
- Date: 22.-24.11.2023

To register, you can write an email to [meetings@oemof.org](mailto:meetings@oemof.org). Please tell your name and (if applicable) your institution, your nationality, your GitHub user name, and if you want to present something.

- *Note that meals are self-paid as there is no conference fee*

# Documentation

The Etherpad for this meeting is available under this link: https://yopad.eu/p/oemof-dev-meeting-11_2023-365days
Unfortunately, it will be deleted after 365 days of inactivity.

# Agenda

(The current agenda lists a lot of "tutored hackathlon", just meaning that we will have hands-on sessions where we can help each other.)

## Wednesday, 22nd of November

* **13:00** Welcome
* **14:00** Build and test systems (of the oemof packages)
* **15:00** Tutored hackathon
* **17:00** Issue auction
* **18:00** Leaving for dinner (self-paid)

## Thursday, 23rd of November

* **09:00** Recap of Wednesday, Group picture
* **09:30** Tutored hackathlon pt. 2
* **12:00** Lunch break (self-paid)
* **13:00** Tutored hackathon pt. 2 (cont.)
* **16:00** Status of the packages
* **18:00** Leaving for dinner (self-paid)

## Friday, 24th of November

* **09:00** Recap of Thursday
* **09:30** Tutored hackathon pt. 3
* **11:30** Summary and lessons learned

# Suggested topics

## Package report

Please write your name in the paranthesis if you can prepare and share a short report

- solph (?)
- network (@p-snft)
- DHNx (?)
- thermal (?)
- tabular (@nailend)
- demandlib (?)
- feedinlib (?)
- windpowerlib (?)
- TESPy (@fwitte)
- marketlib (?)


## Suggested topics for deeper discussion

- Harmonising packages
  - Upgrade/update all build and test systems of the oemof packages (e.g. pyproject.toml)?
     - https://ianhopkinson.org.uk/2022/02/understanding-setup-py-setup-cfg-and-pyproject-toml-in-python/
     - https://venthur.de/2021-06-26-python-packaging.html
     - https://github.com/carlosperate/awesome-pyproject
  - Explicit kwargs instead of `(*args, **kwargs)` fetch-alls
  - Version 1.0 (According to https://semver.org/, we should be beyond 1.0 for many packages.)
  - Align documentation layout/style of all oemof packages
- Solph
  - Advancement of the multi-period feature, e.g. [discounting](https://github.com/oemof/oemof-solph/pull/993)
  - Working with aggregated time-series, e.g. [using TSAM](https://github.com/oemof/oemof-solph/pull/980)
  - ["nominal_value"](https://github.com/oemof/oemof-solph/issues/991)
  - Inconsistencies in minimum uptime/ downtime (time steps are counted, disregarding their length)
  - implementation of [facade classes](https://github.com/oemof/oemof-solph/issues/594)
  - refactor/merge duplicated [investment functions](https://github.com/oemof/oemof-solph/issues/958)
  - Robust Optimization (@leroum)
  - Improved results processing (i.e. allow access using Nodes and their labels)
  - Simplification and refactoring:
     1) multi-period model with just one period
     2) no investment is fixed investment
     3) Cellular models using tuples
- oemof.network
  - Implementation of [custom_attributes](https://github.com/oemof/oemof-network/issues/22) and possible explicit arguments [cell_list](https://github.com/oemof/oemof-network/pull/18), [position](https://github.com/oemof/oemof-network/pull/19)
  - Remove possiby unused code ([sub-classes to Node](https://github.com/oemof/oemof-network/issues/29), [Blinker](https://github.com/oemof/oemof-network/pull/27))
- Code "duplication" &rarr; Can we encapsulate more overarching functionality?
- Code Review of thermal 5RC building model with side question &rarr; What is the right place for this addon (solph, thermal..) (@Maxhi77)
- Website (replace pages by posts with tags or categories?)
- oemof.tabular
  - how to add specific additional constraints within a facade
  - refactor reading.py? (less list comprehension?)
  - when to have a major or minor release?
  - split facades into separate "facades" repo? (similar to "facades" in solph)
- Video tutorials for the most relevant examples for beginners (e.g. [here](https://www.youtube.com/watch?v=whKClwI7Kvk), it is pretty basic, or [this](https://www.youtube.com/watch?v=tQTspUZ-lVo))

## Suggested topics for hackathon

- oemof.solph docs &rarr; bug fixing, checking equations / rendering, prettyfying
- oemof.solph tests &rarr; clean up & re-structuring


# Participants
- Lennart Schürmann, Fraunhofer UMSICHT (@lensum)
- Patrik Schönfeldt, DLR (@p-snft)
- Maximilian Hillen, DLR (@Maxhi77)
- Johannes Kochems, DLR (@jokochems); remote only
- Antonella Giannitelli, Consolinno Energy (@AntonellaConsolinno)
- Michel Braun, (@Siebenfurcht)
- Abhay Bajaj, Hochschule Nordhausen
- Julian Endres, RLI (@nailend)
- Hendrik Huyskens, RLI (@henhuy); remote if possible
- Lena Rosin, Fraunhofer UMSICHT (@leroum)
- Pierre Krisam, Fraunhofer UMSICHT (@krpium)
- Mohamed Eldakadosi, Fraunhofer UMSICHT (@eldmum)
- Eva Schischke, Fraunhofer UMSICHT (@esske)
- Francesco Witte, DLR (@fwitte); remote and Thursday after 5pm only
- Matteo Catania, Politecnico di Milano; remote only
- Stephan Günther, Uni Bremen (@gnn)
- Daniel Niederhöfer, FH Münster (@Danielnied)

# Protocol
## Welcome
* Introduction Round
* Presentation / Discussion of the agenda
* Discussion on versioning/semantic versioning, have a release v1.0(?)
* Further development / restructuring

## Issue Auction
Price for the person with the most issues!

### Revise internal handling of timeincrements/timesteps -> Günni
* oemof implicitly seems to use hours (maybe?)
* Issue: https://github.com/oemof/oemof-solph/issues/892
* Participants: Günni

### Improving the results processing and handling -> Patrik
* Make it easier to use the results
* Participants: günni, Antonella, Johannes

### Nominal_value vs nominal_capacity -> Patrik

* Should include better documentation either way!
* Should discuss proper / generic naming
* Participants: Johannes, Julian

### Future of facades
* Owner: Lennart
* https://github.com/oemof/oemof-solph/issues/594
* Where should they go, what should they look like?
* Participants: Max, Antonella, (Günni?)

### Thermal building model
* Owner: Max
* Where should it go?
* Participants: Max, Julian, Patrik, Günni

### Discounting in Multi-Period Investment
* Owner: Julian
* https://github.com/oemof/oemof-solph/issues/992
* Where should it go?
* Why is it done the way it is currently implemented?
* Participants: Julian, Patrik, Johannes, Matteo, Mohamed

### Duplicates in Investment Models
* Owner: Julian 
* https://github.com/oemof/oemof-solph/issues/958
* Doesn't need to be done tomorrow
* Participants: Julian, Patrik, Johannes

### Improve example for the GenericStorage
* Owner: Lennart
* Are they fitting to the current code version?
* Could they be better structured?
* Participants: Michel, Lennart

### GenericStorage and Investments
* Owner: Lennart
* Unnecessary code?
* Implicit/undocumented functionality
* Option to transfer it to Multi-Period Investment?
* Participants: Patrik, Günni, Lennart, Johannes

### Documentation Improvement
* Typos, unrendered equations
*Participants: Abhay, Max, Daniel


### Result handling
* Costs time series per flow
* Still post-processing or
* Cost flows
* Simple flow labels; manually given, not only (from_label, to_label)
* Label with from/to or use multi-index DF
* Filter for entries with specific entry in a tuple (e.g. results[(("Cell2",None,None), ("Cell1",None,None))] would give all flows from cell2 to cell1)
* Accumulate indirect flows (e.g. results[(coal, heat)], coal-> TPP -> electricity -> HP -> heat)?
  * results.get_timeseries(from=coal, to=heat)
  * Naive user implementation: from a source node loop to get all the nodes connected to this node, then repeat the loop until there are no more nodes in the system
  * What to do with loops in the graph? --> Loops should only be closed in ill-defied problems, when low efficiency is a good thing.
  * Solph does not force to use consistent units, e.g. hard coal in might be in t/h, gas flow in m³/s, electricity in MW.
* more on the speed up and less on the handling afterwards: https://github.com/oemof/oemof-solph/issues/794 -> not dicussed in round, but still might be worthwile addressing
* A lot of people are not aware of elegant solutions like this one from Uwe: https://github.com/oemof/oemof-solph/blob/dev/examples/tuple_as_labels/tuple_as_label.py -> drawback: would need to be stored into a multi-indexed pd.DataFrame
* Example for Sankey diagram --> Diagram will only be meaningfull if same unit is used for all flows
  * example: https://plotly.com/python/sankey-diagram/
  * https://python-graph-gallery.com/sankey-diagram-with-python-and-plotly/

### Facade class
* move facade class and dataclass_facade to `solph` or `network`
  * What would be the functionality of a sub-graph in network?
* Evtl separates Repository mit vordefinierten Facaden
* To-Dos:
  * Check usage examples from consolinno, DLR, or UMSICHT and see if they can be implemented with (one of) the existing facade classes
  * Compare functionality of facade classes of thermal and tabular and unify them into one
  * Unified facade class should move to network and/or solph
  * Create concrete facade examples or link to repositories that already use the facade class
  * Improve documentation: put simple examples in docstrings, put complex examples into their own documentation section, put links between them and have references to other facades.n

### Multi-Period Model, Discounting and Single-Period Model

* Discounting could move from PyomoBlocks network child classes or to user code
* Actually, e.g. price prognosis are often given in discounted price, so we should not forcibly discount
* remarks jokochems who was not able to attend discussion:
  * you are not forced to discount; in fact, you could change the default discount_factor to 1, i.e. use costs in real terms
  * my idea is to better capsulate repeated routines spread among the investment classes, similar as p-sfnt suggested here: https://github.com/oemof/oemof-solph/issues/958
* Single-period investments could move from ep_costs to investment, age, and remaining value
  * This should be compatible to multi-period.
  * It is actually more intuitive (at least for some).
  * Include "remaining value" in the Single-Period Investment
* Behaviour of storage level in the beginning of the optimization is different for MPI and SPI
* Is the storage balanced over all periods or within each period in MPI?
* Multi-period Generic Storage
  * relativ storage level is transfered into next period regardless of decommissioning or invest
  * leads to either absolute storage gain or loss
  * could be fixed by transfering the absolute level of last timestep to next period
  * initial storage level is currently fixed to 0
  * balancing is not possible


### Minimum up/downtime
### Multi-Period Q&A + bugs


### TSAM Integration
* Could it be done in a more generalway?
* Actually reduces the number of variables, yay :)
* Could be moved into "experimental"


# Report from the Packages
## tabular
* contains standard data structure to create solph models from tabular shaped data as well as facades
* v0.0.4 does now support oemof.solph v0.5.1
* support multi-period; planned: time series aggregation support
* documentation needs an update: code improvements as well

## solph
* Faster releases: dev versions introduced
  * Latest from August
* Greater functionality (e.g. cellular modelling, multi-period modelling, ...) at the cost of maintainability
* Refactoring is thus needed
  * Especially the unit tests
  * New unit testing package would allow for more standardized testing
* Refactoring should happen soon before new functionality is added?
 * TSAM and Multi-Period optimization have similarities that could be combined

## network
* historically: graph thing in the background that few people cared about
* cleanup done by p-snft
  * Tests updated
  * Introduction of submodules
  * Edge used to be a node (historically)
    * It's an edge now! Yay!
    * It inherits from "entity"
  * Possibility to add a flow between two nodes
  * Will be documented in upcoming release
  * Make it easier to find nodes using their label
  * network.sink/.source/.transformer are removed
    * Might be ruled back by Günni
      * Especially the converter should get more functionality according to günni
      * Long term goal

## tespy

* recently released v0.7.0
* refactored fluid property backend
* Can use any data you like
* Custom mixture routines possible
* Previously only worked for gasses, now you can write your own
* Incompressible fluids were ported from some guys in Denmark
* Network container refactored
* Controls the solution of the equations?
* Lot of refactoring, only little API changes
* Planned implementation: sorption machines
* TU Munich are working on this
* Idea: extend the examples
* More non-heatpump advanced examples planned
* Monthly meetings online are arranged via jitsi
* Example implementation of a Banner on the website: Updated from dedicated announcement feature branch

## demandlib
* Seems to be working
* provides standard load profiles (SLP)
* external interest to increase possibilities:
* Other options than SLP
* not actively maintained, but stable/frozen
* Mark as frozen?
* Patrik volunteers to fix typos if PRs are presented on it:)

## DHNx
* Seems to be used and/or developed
* A tool to plan district heating networks
* Investment in district heating pipes

## tools
* A place no one nows that it exists
* Annuity calculation is done there
* Is used in Multi-Period models nowadays
* Why isn't a simple discounting routine there?
* And than import it in solph for Multi-Period models
* Contains logging functions and warnings as well
* Release needed

## oemof
* Meta-package: `pip install oemof` will install all packages
* Documentation links to other packages
* Also used for the associations documents etc.

## feedinlib
* Broken :(
* Fixing it has really low priority
* Maybe an example for the underlying packages makes more sense
* Maintaining it is cumbersome because pvlib changes continuosly
* Will be archived if noone comes up as a volunteer to support it

## thermal
* Has great working functionality
* Might be converted to something more generic once the facades are implemented

## heat-pump-tutorial
* Tutorial to combine TESpy and oemof.solph
* Jupyter Book 
* Different complexity levels of heat pump modelling

## cydets
* Complementary functionality to TSAM
* Searches for cycles in the supplied timeseries
* Length and depths (what's this?)
* Translated from matlab
* Paper is linked there (paywalled -> ask authors on researchgate)
* Might gain traction if TSAM is implemented in solph
* No automatic tests

## examples
* Contains examples for some oemof packages
* Could be improved to something similar like the heat-pump-tutorial
* Archive it!
* Make a note in the readme first.

## marketlib
* Probably working
* Will be presented next meeting
* Artificial price series for market model
* (Not agent based)

## visio
* two example ploting scipts: how to plot stuff
* Delete/Archive

## db
* should be archived


# Retrospective
## (Personal) highlights:
* Very good location, many new faces
* Both, abstract high-level brainstormin about future developlemts and in-depth discussions about possible bug fixes
* Found people who want to work on existing problems, e.g. storage investment
* 5RC Model decision: will be example model in its own repository
* Abstract concepts: Facades, time indexes, cost flows
* Learning about in-depth details
* Steps to harmonize single- and multi- period models
* Being a silent observer works, still able to participate without much prior knowledge.
* Learning that others have similar problems and learning from the people around.

## What to improve?
* Structure: Workflows unclear to new developers. Maybe reserve group spot in the beginning for teching the way we do it.
* Especially the contribution workflows
* More info on how to contribute (beforehand).  -> CONTRIBUTING.rst
* Communicate options for accomodation
* Put that in the guide for future organizers
* Keep the wiki page up to date (especially where and when to meet)
* Mind the wording to make it clear what will happen (No presentation slot at the dev meeting)
* Point out in the wiki page that the hackathons will be filled by the topics suggested by participants
* The welcoming should be a kind of "buffer" for people to arrivet
* Communication:
  * Did you know what to expect? Yes: 5 (expierenced users), No: 5 (others)  -> should be improved
  * Was it clear that you can bring your topic? Yes: 8, No: 3
