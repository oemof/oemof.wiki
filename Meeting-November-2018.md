## Date

The developer meeting will take place in Flensburg in November 2018, starting on Monday 05.11.18 at about noon and ending on Wednesday, 07.11.18 also about noon.

## Venue

Europa Universität Flensburg, Auf dem Campus 1, 24941 Flensburg, Building VIL1

Recommended accomodation: https://www.flensbed.de/en/homepage/

## Agenda - See topics (in three categories) below!

**For each session, one person should be assigned that writes a protocol.**

# Monday 05.11.

14:00 - 14:30 Welcome, introduction and agenda update

14:30 - 15:30 Joint session (Current and future projects)

15:30 - 16:45 Reproducible workflow / TESPy development / oemof website / Initial storage capacity

16:45 - 17:00 Coffee break

17:00 - 18:30 Decision making process / Video tutorials

19:00 Dinner

# Tuesday 06.11.

09:00 - 09:30 Welcome, collection of additional topics and agenda update

09:30 - 11:00 Parallel Sessions  
| Initial storage capacity | oemof timeline | easy participation |

11:00 - 12:00 First presentation of the results of each group (also from the day before)

12:00 - 13:00 Lunch break

13:00 - 14:30 Parallel Sessions  
| heat components | decision process | node parameters |

14:30 - 14:45 Coffee break

14:45 - 16:15 Parallel Sessions  
| oemof data/reproducible workflow | increase test coverage |

16:15 - 16:30 Coffee break

16:30 - 18:00 Parallel Sessions  
| video tutorials | eu-28-oemof | nonlinear constraints and dynamical simulation |

18:00 - 18:45 Joint session on cosmos topics (e.g. oemof support, project naming, common platform for discussions)

19:00 Dinner

# Wednesday 07.11.

09:00 - 9:30 Welcome, collection of additional topics and agenda update

09:30 - 10:30 Parallel Sessions  
| Peer-to-peer | Financing oemof activities | heat grids |

10:30 - 11:30 Parallel Sessions  
| economics Baum | changing node parameters in pyomo model |  heat grids |

11:30 - 12:30 Presentation of the results of each group (also from the day before)

12:30 - 13:00 Time for more

13:00 - 14:00 Lunch and Goodbye

## Topics


*Oemof cosmos and community*

| Topic | Author | Description and goal | Participants |
| --- | --- | --- | --- |
| Current and future projects | Caro, jnnr | Get an overview about current and future projects | all |
| Decision making process | Caro | This is a topic frequently discussed in the last years, but never really came to an end. I have gathered some information from the last discussions and would like to discuss again :D ... and hopefully bring some main outcomes to a central place (the documentation or oemof.org) | simon, henhuy, jnnr, Caro, Lucas |
| Project naming | uwe | In public oemof is equivalent to solph and also the name of the overall framework. On the web page exists an entry for oemof.network even though this package does not exist as a usable package. What about oemof.db? | - |
| EnergySystem, Model and scenarios | simon | How do we look on the actual structure. How do we would like to have it in the future? Are there concrete tasks to be done for a major release -> [#315](https://github.com/oemof/oemof/issues/315) | simon, uwe, henhuy, Lluis, jnnr |
| oemof-models | simon | Connected to the point above (scenarios etc) is the idea of bringing apps closer to oemof cosmos: How can we do this ? Do we want this? | simon, Bastian |
| oemof website | Caro | Revise frontpage and projects and applications side as described here https://github.com/oemof/organisation/issues/33 It would be good to have a template for the applications sub page. This would hopefully lead to more application examples on the website. And also applications and projects are mixed now. So we might think about an extra project page  | Caro, ... |
| oemof support | uwe | Who will help to give support in the future? At the moment 99% of the support is done by CK, SH and UK | uwe, henhuy |
| Disussion plattform | - | Common plattform for discussion / questions etc.... | simon, Lluis, Caro |
| Reproducible workflow | jnnr | compare common practices on how to make oemof modelling replicable and reproducible. Outcome: A presentation on our shared best practices | simon, uwe, jnnr |

*Discussions about modelling topics*

| Topic | Author | Description and goal | Participants |
| --- | --- | --- | --- |
| Major release? | uwe | When? Do we have API-changes? | uwe |
| Error handling | simon | How can we collect error messages to improve usability and model development? | - |
| Sequences | uwe, henhuy | Decision on how to go on with the Sequence class (needs gnn!) [s. PR #477](https://github.com/oemof/oemof/pull/477) | uwe, henhuy |
| Offset-Transformer | uwe | Do we want to move offset-Transformer to components? What are the rules to move a class from custom to components? (Docstring, Tests, Example, Support) -> see Hands-on | uwe, Lluis |
| oemof data | simon | modelling without data is not possible and takes a major share of the work and effort. It would be great if we can provide a structured way of organizing data. we do not to host the data ourself. However it might be nice to look at different options and provide a workflow (zenodo, openmod-initiative, osf, oep ...etc)? | SabineH, henhuy, jnnr |
| EU-28 oemof model?! | simon | - | SabineH, Lluis |
| heat grids | jnnr and Francesco | Discuss interfaces for heat grid simulation. Input/Output/Graphical representation/interface to sincal. Discuss differences in problem formulation and simulation methods | jnnr, fwitte, Bastian, Patrik, Lucas |
| Analyzer | Henhuy, jnnr | Feature to easily gather aggregated results from oemof results and parameters) [PR #482](https://github.com/oemof/oemof/pull/482) | Henhuy, jnnr, Bastian, Lucas |
| solph speed-up | ? | Discuss solph speedup/current status of the Julia initiative [#505](https://github.com/oemof/oemof/issues/505) | Patrik |
| TESPy development | fwitte | feedback/ideas/new stuff/... | fwitte, Christian, Lluis, jnnr |
| Peer 2 Peer simulativ energy sharing | Bastian | Goal: discuss possible control mechanisms | Bastian, Lucas |
| Initial storage capacity | Bastian | Goal: Decouple last and first timestep of the storage capacity #493 | Bastian, Patrik |
| Non-linear constraints | Patrik | Discuss approaches for invest optimization with non-linear constraint | Patrik, jnnr, (Caro) |
| Heat component capabilities | cord | How can future district heating systems be modelled with solph? Which components are missing on the supply/distribution/storage/demand side? Can we already model seasonal storage and solar thermal plants? If not, let's discuss how we fill the gaps! | cord, Steffen, Jann, Franzi, Jakob, Simon, (Caro) |
| Temperature effects | Lluis |Could/should "advanced component models" be created, in which temperature also enters to play as an independent variable? Temperature affects greatly storage degradation, performance and efficiency of inverters, heat pumps, and many others | - |

*Hands-on sessions*


| Topic | Author | Description and goal | Participants |
| --- | --- | --- | --- |
| Tests - Increase test coverage to >90% | uwe | Start with an introduction and go on with concrete PRs. (views.py, groupings.py, network.py, models.py, plumbing.py) | uwe, SabineH, Lluis |
| Offset-Transformer | uwe | Moving the offset-Transformer to components (s. above)| uwe |
| Video tutorials | Jakob-wo, Sarah |make at least one video tutorial (e.g. install and use oemof, use github to correct docu mistakes, introduction to the basic concept of oemof (I frequently explain this to people, but I do not want to anymore ;-))) and document all necessary steps to make a video tutorial | Jakob, Sarah, Christian, SabineH, ... |
| jupyter tutorials | jnnr, Sarah | Bring existing oemof jupyter tutorials to GitHub | Lluis |
| GenericCHP docu | jnnr | Merge pull request [#525](https://github.com/oemof/oemof/pull/525) | jnnr, CK...? |
| Outputlib docu | - | [#500](https://github.com/oemof/oemof/issues/500) | Lluis |
| Node parameters | jnnr | Change node parameters after creation of nodes [#528](https://github.com/oemof/oemof/issues/528) | jnnr |
| economics_BAUM | Caro | understand the economics tool of B.A.U.M and decide on how to integrate it, see https://github.com/baumconsult/gridcon/blob/master/economics_BAUM_171221.py; see also https://github.com/oemof/organisation/wiki/oemof-user-meeting,-May-2018 and https://github.com/baumconsult/gridcon | Caro, Lluis, Lucas |
| oemof timeline | jnnr,c-moeller | Make a timeline describing the history of the oemof development which would be quite helpful for presentations in oemof related projects  | - |

## Attendants

* c-moeller, uwe, cord, simon, gnn, FranziPl, Jakob-wo, fwitte, jnnr, Lluís, SabineH, Bastian, Hendrik (henhuy), Sarah, Inia, Patrik, Lucas, Steffen, Johannes, Christian


# Protocol
## Monday 5.11.

### Oemof website
Participants: Caro, Patrik, Inia, Sabine, Jakob, Steffen
Screenshot of the proposal for "Applications" and "Projects" are now in the cloud
* seperate applications and projects (now they are on the same page)
    * on page of applications: link to OEP
    * note: explain application
* which is the purpose of the gathering of projects and applications
    * more external relations (Außenwirkung) than project partners searching for similar appilcations/ synergies between project partners
* template for projects includes - "Add your own project" --> link to template and example
    * project name
    * time period
    * main institutions 
    * project website or contact
    * description maximum 400 characters
    * optional: picture/graph (small - limited by standard)
    * tags (electrical, heat, .....) --> will not work with static sites
    * To make projects sortable, the current wordpress plan is not sufficient (no custom themes or plugins allowed)
* template for applications
    * short explanation maximum 400 characters
    * link to OEP
    * link to repository (github or similar)
    * contact data
    * optional: link to project (oemof.org)
    * optional: picture
* Frontpage:
    * all information should be gathered there - people working with oemof for more than a year didn't know the tags on OEP

### TESPy development
Short introduction who is using TESPy in what purposes:
* Francesco (HS Flensburg):
    * ANGUS II -> district heating systems and compressed air energy stoarge, interface with subsurface energy storage models
    * Master-Thesis of a studend at HS Flensburg: Simulation of heat pump for heating of trains (validation of simulation with experimental data)
* Christian (TH Köln):
    * Calculation of heating grids (central/decentral feed in), import from pss sincal
* Johannes (Uni Bremen):
    * Starting a project on simulation and control of heating systems, is TESPy an option?

Ideas for new features
* generic interface for different systems/programs
* visualisation
* GUI
* dynamic simulation, system control
* generating graph model with TESPy
* bidirectional mass flow
* zero mass flows
* different types of heat exchangers/detailed heat exchanger design
* mixtures of fluids, mixtures of liquids and gases (non pure fluids)

-> A concept for developers must be provided

### reproducible Workflow
Everyone is doing it his own way. Aim should be, to bring it in line as much as possible
important: 
separation of data and code
metadata
output file format

How can oemof contribute to a good practice?
* One example should show a structure similar to the one jann showed (separation of code and data)
* Structure should be part of the documentation
* It's possible to use existing software/tools (for example "cookiecutter"), to provide the folder structure defined once for all new models

reproducible WF would be the basis for data-packages (cause with the reproducible WF, it is known, where the users store their data)

logging:
* How should data/metadata from the WF be logged?
* should logging be used for reproducible WF, or just for the software development?

Output format:
* Output data: put into oemof-data workshop

Transparency of energy system optimisation:
* Günni and Simon are creating a python package, which allows to assemble all constrains used, depending on given parameters, to show, how the optimisation probleme looks like.

summary:
* tomorrow: all problems should be named and preferably specified or solutions for some of the problems shoud be found
* possible topics: logging, ouptut format, example with structure, versioning
* in a next Workshop everyone will present briefly the way he/she is doing it right now

## Tuesday 6.11.

### 9:30 - 11:00 Easy participation and oemof-support
Participants: Franziska, Jakob
* Problem: For absolut beginners, who find small errors like typos in the documentation, it's difficult to report them. There is no simple way to participate or give feedback.
* Existing Process: github - big barrier for users
    report it to one of the developers - not comfortable for the developer, informal, can be forgotten,...
* Goal: simple feedback (without any registration or barrier) for errors, feedback, suggestions for new features,...
* support and feedback shouldn't be mixed up (could be the same platform, but different functions)
* Reporting (no login) vs. Support

overview of existing platforms:
* openmod forum - support
* github - developing process, experienced users - not adequate for users (unexperienced python/programmers/not developers)
* read the docs - just information, no interaction
* website -  just information, no interaction
* informal emails - support

there should be one central element where the information can be found, where special information are, and from where all the other places are linked

* two topics:
1. technical solution for feedback, etc,...
2. support

**technical solution for feedback (easy participation)**
* make a form on oemof webpage which automatically creates an issue on github (how: form sends an email to a bot or a post request is send to the github API), the link to the form should be clearly visible on every page. Issues get a label called "user report" automatically (to provide the possibility to filter). Additionally the users can select 2 or 3 labels within in the input form on the webpage that will appear with the issue. Regarding Spam Protection: we can always disable/shut down the form if missused [Hendrik is going to do it]

**Support**
* Currently openmod forum used, 
* Needs transparent and clear where information can be found (link on website). One solution for 'oemof-community'  would be good, because it's easier for users and clear what it is and what it is not . 

Criteria:
* ....

Options: 
* mailing list 
    * alternative solution to google mailinglist --> libre list http://librelist.com/
    * users can help users
    * no categories possible (maybe 'tags') 
    * librelist seems cryptic for non-computer scientist
    * google is better - but it's google 
* forum 
    * Openmod forum looks good but difficult to host https://www.discourse.org/
    * self-hosted:  a lot of work - probably not possible? On the website (wordpress)
    * hosted: Funding needed (might be possilbe, but difficult)
    * Pro: Categories possible
* Reddit -- https://www.reddit.com 
    * cathegorization may be an advantage vs. mailing list
    * OseMosys is using it
    * Subscription via Mail without login possible
    * for free
    * contra: you have to log in into the forum to help others - it is easier to answer in a mailing list

Summary:
+ no mailing list (because of the missing cathegories)
--> There is no agreement, which forum should be used, it has to be done some research. self-hosted forum on the website (worldpress) is maybe possible
* We had an decision process based on criteria:
    * ...
    * ...
--> As categories and code highlighting were voted as being important forum is the more convenient solution.

### 13:30-14:30 Heat components
Participants: Cord, Uwe, Franceso, Bastian, Franziska, Jakob
* collection of technologies
    * generation:
        * CSP
        * Flat collector
        * electrolyzer
        * fuel cell
        * methanization
        * heat pum
        * geothermal
    * Storage:
        * Hot water storage
        * Pit hole storage
        * Borehole storage
        * Aquifer storage
        * Salt storage
        * PCMstorage
        * Hight temperature storage
        * (Ice storage)

* experiences in modelling this components:
    * Electrolyser, Francesco: piecewise linear efficiency with integer variabes
    * Methanization, Franceso: heat-up-time, because has a minimal temperature to run. Implemented heating- and cooling-curve as a conservativ linear curve
    * Heat Pump of Cord: Offset-transformer, COP as a  time series
    * Electrolyzer, Bastian: minimal up- and downtime. When electrolyzer is working, electricity for compressor is needed
    * Fuel cell: maximum cycles, number of stacks (discrete amount of power), maximum runtime
    * uwe: pressure less hot water tank with dh system. Temperature in dh system was been calculated before from a dataset (weather). Storage was modeled isotherm and with perfect stratifaction. Losses where just energy losses, no temperature drop
    * uwe, heat pump: calculated the efficieny before
    * uwe, flat collector: in other program precalculation of output curves of typical systems. Combine them to get a output curve for a big system (like a city) depending on the iradiation as a source.

* interesting papers, cord mentioned:
    * Hendrik Lund: 4th generation district heating
    * Wärmenetze 4.0
    * Dissertation about CSP at their institut

* Idea for aquifer storages:
    * combine several storages with different temperature-niveaus

* methods are fixed in linear optimisation. Thus to model all this different heat components, the question is to set the parameters. 
* Coupling TESTy and solph: TESPy can provide parameters for solph components. A good way to communicate between these two would be helpful

* How to continue?
    * We should be stay in touch, share information.
* Where could we gather the information?
    * heat component repository (sandbox)
    * structure: folder for each technology, use "typical" python repo structure within this folders

* Agreement:
    * to Do: see issue

### 14:45 - 16:15 oemof-data
How are different people handling data?
* Simon -- data packages -- https://github.com/znes/renpass /  https://github.com/ZNES-datapackages/e-highway
    * devided into elements and sequences
    * scripts: processing raw data to be appropriate to feed the model
    * meta data in datapackage.json
    * folder structure --> archive: raw data, data: processed data, cache: downloads
* Hendrik -- module to store and restore data in oemof.db

Common output structure?
* specific examples for the outputlib
* functionalities for slicing etc. 
* .... see issue

### Test coverage
Participants: Patrik, Jakob

(Input from Uwe)
* Definition: Testcoverage indicates the share of codes/files that where tested
* there is a program running on github called "Coveralls" that executes/runs the tests and documents the testcoverage of each file
* there is another programm, called "Travis CI", that checks pullrequests: are they mergeable and if yes Travis CI runs test on the last commit
* most of the uncovered code lines are exceptions or warnings
* oemof uses nosetests package
* during testing its possible to create a file, read/write to a file etc. (the files will be deleted afterwards as nose creates a virtual machine to run the test)
* optimal test checks a tiny, single, independent functionality. Try to make tests run fast
* oemof tests are written in:
    * docstrings of each of the functions definition (now not many included, rather simple/integral tests)
    * in oemof/tests folder (nosetests defined by def test_XXX)

### oemof - EU28
possible synergies:
* data for PyPSA (Christian) and oemof  (Simon,Martin + RLI)
* conversion of data to energy system (oemof)
common ideas/needs:
* perfect foresight 
* greenfield
* investement optimization

* Simon und Martin do not work with databases and are working with atlite for generating feed-in time series.
* Christian will go to a workshop about heatmaps 

### Dynamic Simulation / Solph-speedup / NL-constraints 
Participants: Patrik, Cord, Johannes, Jann, Uwe

Invest optimization with NL constraints
* Johannes: Investment costs or efficiency as a function of size/investment objects/flows? -> Cord suggest to use special ordered sets (sos1/sos2). Pyomo already provides functionalities to adopt this functionality (piecewise approximation of functions). There is already an open branch. 
    * -> Cord, Johannes, Jann would like to work on this topic.
    * Docu for Special Ordered Sets is not pyomo-related but rather related to LP problems.
* It is possible to optimize the dispatch as MILP with NL constraints and to do the investment optimization in an outer loop. (Patrik and Cord do this. Cord's method is more elaborated, see below.)
* Incompatibility between nonlinear constraints and the investment option might be less grave then assumed (e.g. by Patrik after reading the docs): https://github.com/oemof/oemof/issues/535 

Solph-Speedup
* Julia's Jump seems much faster than python implementation of pyomo. Uwe suggests that a possibility may be to translate the "translation of the model to pyomo" to Julia, but maintain all the rest in Python, in order not to translate everything. https://github.com/oemof/oemof/issues/505
* Linked to NodeParams-sesion: Performing direct small model variations (parameters, in/out constraints) to lp-file would enhance speed-up of pyomo problem set-up. Cord has already done some work on that, he offers help on the topic. Idea: writting a small example or HowTo guide for such workflow implementation.

Dynamic simulation
* Rolling time horizon models seem to be used to avoid perfect foresight. Applications for that would be, e.g., to use imperfect information ("forecast") but compute results with another data set ("reality").
* Cord wants to emphasize the difference between: Optimization vs. strategy-based / perfect-foresight vs. imperfect information/stochastic. Recommendation from Cord: Book from Christoph Webber (University of Duisburg-Essen)
* Parallel to solph, Patrik, Bastian, lmb, johannes think an implemention which uses solph network structure to run energy system based on hierical management strategy could be interesting. An alternative to that is to translate the "management strategy" into system costs, so that pyomo uses this rules to find optimal solutions that comply with this strategy. A branch for this development should be created. The interfaces and boundaries between in/outputs from solph should be maintained for this devs so that both "modes" are compatible and exchangeable. At the moment, the ressources or interests from the core developers do not reach for a wide support. https://github.com/oemof/oemof/issues/536

### oemof timeline 
What should be part of the timeline? All important events in the development of oemof.
It should not give the detail that can be found in "what's new" on the docu. However, it
should represent an overview of the long term development of oemof.

* the birth of oemof
* initial meetings
* Major releases
* new libraries
* major api changes
* developer/usermeetings
* oemof paper

please add your events to this pad:
https://ethercalc.org/q2q82eucgr34

https://github.com/oemof/oemof/issues/528

### Node parameters
Participants: Patrik, Cord, Günni, Sebastian, Martin

can be further discussed in this issue: https://github.com/oemof/oemof/issues/528

Possible features:
* Update objective function in the model
* Remove components
* Remove investment object of a flow
* Change parameter values
    
Todos:
* Node removal
* Parameter update
    
2nd session on Wednesday:
* example of how to access pyomo Model parameters directly (code snippet will be shared on the cloud), see also: https://github.com/oemof/oemof/issues/531
* solver interfaces: persistant interfaces vs. lp files

frameworks for evolutionary optimization:
* pygmo 
* deap

### Decision making process
Participants: Caro, Lluis

background:
* different tools were investigated in OpenEgo, no clear option is preferrable/was chosen
* at the moment, the process which uses mainly issues and the oemof teams is the following: https://github.com/oemof/oemof/wiki/Rules-for-decision-making

main problems:
* there is no tool nor established process for making decisions.
* the process described on the wiki is not used by the majority.
* maybe it's unclear, what belongs to decision making (Pull requests are also a kind of decision making?)

Todos:
* place information on decision making process in a more accessible place, for example: --> could be easy done on this meeting
    * documentation (for example in: Join the developers --> issue management) --> das machen wir erstmal (Caro)
    * oemof.org
    * leave it in the wiki?
    * ....?
* make clear, when it is necessary to use the rules for making decisions - there is for example also tag called "feedback wanted" --> do we have to discuss this point? And when/where?
* make clear, who can see and enter the teams and if this automatically means that you have write access to the oemof repository (boundary between decision related issues (teams are necessary) and pull requests (write access is necessary), because both are related to write access) --> overview --> do we have to discuss this point? And when/where?
* create a template (similiar to the Pull request template) which has for example a section "Decision/Result" at the top which has to be filled, when the decision was made

How to become a member of a team: https://github.com/oemof/organisation/issues/26

* Workflow von Osemosys angucken, in einem Paper von denen (Chartflow, Community building) 
* Vorarbeit von open_ego (Issue-Diskussion vor allem in Redmine) öffentlich machen?

### economics_BAUM
see also: https://github.com/oemof/oemof/issues/431

expand the economics tool

has been started on the developer meeting --> PR is coming soon

### Video tutorials
Participants: Franziska, Jakob, Caro, Andrew

How to make a video tutorial
* First step: make a storyboard (or just a sketch)
* Second step: write a script and make the video
--> Both steps do not have to be done by the same person. If one has only time to create a storyboard, this would be great already!

What topics do we want to cover in video tutorials?
* how to install and use oemof
* how do I get the examples, execute them and get the results
* (introduction into the basic concept of oemof (the oemof cosmos) --> not really a tutorial, more an explanation video)

Where do we want to publish them? Are there copyright issues? Under which license will we publish the videos?
* youtube
* vimeo
unter oemof-community (Name des Channels)

Software solutions:
* OBS Studio/Kazam/the new Windows Power Point: can be used for recording the desktop (screen capture), OBS is for Windows/Mac/Linux https://obsproject.com/de/download
* Open Shot Video: is for cutting and editing (adding background music or logos/watermark)
    
* Maintenance is important: are the explanations in the videos still up to date
* Always mention in the videos: if something does not work, please contact us by ....

## Wednesday 7.11.

### Heat grids
Participants: Francesco, Christian, Inia, Simon, Jakob, Steffen
    
Problem formulations:
* Heat loss calculation knowns: Heat demand, temperature level of feedin (Heizkurve), and temperature of backflow
* decentral feedin and optimisation
* grid planning/extension
    * stationary summer/winter case
    * max pressure losses
    * max flow rates
    * stanet (stationary simulation of heat networks)
    * simultaneous vector
* dynamic problems
    * storages
    * thermal inertia
       
* Master Thesis Peter Lorenzen
* Todo: contact P. Lorenzen
    
Interfaces:

### Financing and external visibility
External visibility
* until now from outside it is not always clear that oemof is developed by a community instead of single institutes
* This could be changed by
    * using all logos of contributing institutions in presentations/proposals ...etc. 
    * showing all logos of contributing institutions on the oemof website
    * having a list of names of contributors below these logos (would be updated at every developer meeting)
* Simon will make a proposal on how to integrate that into the oemof website

Idea of founding an association
* contributing institutions would fincance the association -- could be used for servers, forum, ... things no institution would finance on their own
* Simon offers that ideas could be sent to him and he may think of a process on how to take this comparison/decision process forward.

free software foundation europe (FSFE) is a charitable registered association (eingetragener Verein).
Just to point out that the Open Energy Modelling Initiative (“openmod”) is currently not incorporated under law, nor is it engaged in “economic activity” as defined by European Union jurisprudence. Rather, the openmod can be seen as a collection of internet services.

### Feedback session

* What was good?

    * to see all the faces
    * we could get quite some stuff done
    * very motivating
    * nice to see the dev community growing

* What could be improved? What was missing?

    * work with tracks e.g. for TESpy or solph components
    * give responsibilities for tracks/sesstions
    * prepare program and tracks in single groups (see interest groups on  top of this file)
    * "register" for sessions in advance to minimize workshop allocation time during the meeting
    * schedule for the next major release

* Vorschläge für Verbesserung der Struktur des oemof developer meetings:
    * Verantwortliche für die einzelnen Tage festlegen
    * Agenda und Themen nicht im Wiki (wegen Schreibrechten), sondern vielleicht in einem Pad
    * Zettel vor Ort für die Organisation der Workshops ist gut
    * Vorarbeit der einzelnen Gruppen im Vorfeld des Treffens (z. B. Telko, Emails, Team, Repository) - vorfiltern, was wirklich vor Ort gemacht werden soll (derzeitige Interessensgruppen oben bei Kontakten)
    * Anmeldeliste mit Email-Adresse, damit Kontakt im Vorfeld aufgenommen werden kann

### Additional info
* Gathering of topics that will be work on
* Joint session (Current and future projects) --> project template (timeline, institutions, topic, oemof related issues, contact, picture)
    * etherCalc for listing projects represented at this meeting: https://ethercalc.org/gojw9o1wji8t
* Parallel sessions:
    * reproducible workflow
    * oemof website
* For sharing slides etc. we can use this cloud storage: https://cloud.rl-institut.de/index.php/s/a2ETAX6Yw48Nyjn

### Interessensgruppen:
* changing node parameters: Jann, Hendrik, Cord
* heat components: Jann, Franziska, Jakob, Sabine (heat pumps), Cord, Uwe, Steffen
* heat grids: Jann, Johannes, Steffen
* quartier storage: Patrik, Caro, Steffen, Lluís
* dynamic modeling: Johannes, Patrik, Bastian, Lluís
* Video Tutorials: Jakob, Franzi, Andrew, Steffen
* EU28: Simon, Martin, Christian, Sabine, Inia