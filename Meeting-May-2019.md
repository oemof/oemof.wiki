## Date

The meeting is suggested to take place in Oldenburg in May 2019, starting on Wednesday 05/15/1019 at about noon and ending on Friday, 05/17/2019 also about noon.

## Venue

DLR-Institut für Vernetzte Energiesysteme (Bldg. A), Carl-von-Ossietzky-Str. 15, 26129 Oldenburg (see https://www.openstreetmap.org/way/29584820)


## Suggested Accommodation

* [B&B Hotel Oldenburg](https://www.hotelbb.de/de/oldenburg/), 10 minutes (by foot) from Oldenburg central station

## Invitation

The next oemof meeting will take place in Oldenburg from 15th to 17th of May. The event is hosted by the DLR Institute of Networked Energy Systems. It will combine the 3rd annual user meeting and the 10th biannual developer meeting. The developer meeting aims at the specification of upcoming features and functions within oemof. The user meeting gives the opportunity to improve and accelerate your work by exchanging with other users. This second part officially starts on Thursday after lunch. It will include an introduction to oemof v0.3.

Anyone who is interested is cordially invited to participate. Please find detailed information and the topics we collected up to now at https://github.com/oemof/organisation/wiki/Meeting-May-2019. If you want to register or have topics to add, please contact us at https://github.com/oemof/organisation/issues/43 or via email (<patrik.schoenfeldt@dlr.de>). We will develop the agenda based on your input.


## Agenda

Protocols will be collected here [[https://etherpad.net/p/oemof_meeting_may_2019]]. For each session, one person should be assigned that writes a protocol.

### Timetable

#### Wednesday

 Time | Chair | Topic
------|-------|-------
13:00 | Steffen, Patrik | Welcome and recap of previous meeting(s)
13:45 | Steffen | Presentation of and (possible) amendments to the agenda
14:00 | Uwe | 0.3 release plan and upcoming milestones
14:30 | | Parallel sessions
-| Steffen | Organisational: Legal Framework ("oemof foundation")
-| Günni | API Decision: Kwargs, mandatory or optional parameters
-| Patrik | Roadmap: Possible solph-speedup (cvxpy & rolling horizon)
15:30 || Coffee Break
15:45 || Parallel sessions
-| Uwe | Organisational: Use of pull requests and issues, Branching and release strategies
-| Günni | API Decision: Directed or mixed graph
-| Patrik | Roadmap: Dynamic simulation
16:45 || Coffee Break
17:00 | Steffen | Plenum: presentation and decision making
18:00 | Steffen, Patrik | Issue assignment
19:00 || Transfer to Dinner (possible Hotel check-in)
20:00 || Dinner

#### Thursday

 Time | Chair | Topic
------|-------|-------
09:00 | Steffen | Plenum discussions: License, Consistent docstrings
09:30 || Parallel hands on sessions: Getting "stuff" done - Issue work
11:30 | Steffen | Dev recap + Lessons Learned
12:00 || Lunch break
13:00 | Steffen, Patrik | Welcome user (including presentation first agenda topics)
13:30 | Steffen | Dev meeting recap for users
14:00 | Patrik | Speed poster session: projects related to oemof
14:XX | Patrik | Presentation of agenda, including possible amendments to the it
15:00 || Coffee Break
15:15 || Parallel sessions
-|Patrik| Introduction to oemof: installation & trouble shooting
-|Uwe| Switching from 0.2 to 0.3: What's new? & What's planned?
-|| (Flexible)
16:45 || Coffee Break
17:00 || Parallel sessions
-| Uwe | Core concepts of oemof
-| Steffen | Best practise hands on
-| Jakob, Patrik | Design of new custom components
18:30 | Steffen | Plenum
19:00 || Transfer to Dinner (possible Hotel check-in)
20:00 || Dinner

#### Friday

 Time | Chair | Topic
------|-------|-------
09:00|Patrik| Morning briefing
09:15||Parallel Session
-|Francesco|Tutorial: TESPy
-|Johannes|SIG: Approaches to optimise integrated energy systems in residential areas
-||(Flexible)
10:15||Coffee Break
10:30||Parallel Session
-|Uwe|Tutorial: oemof.Solph
-|Francesco, Patrik| SIG: Heat in Solph
-||(Flexible)
11:30|Steffen| User recap and leasons learned
12:00|| End


**Dev**
- Consistent docstrings
- Who feels responsible to review PRs?
- 0.3 release?
- kwargs, mandatory or optional parameters (s. [Improve handling of kwargs #560](https://github.com/oemof/oemof/issues/560))
- License - change to a more open license (BSD, MIT) ?
- TESPy: Improve architecture of residual value vector and Jacobian matrix.
- [Dynamic simulation](#dynamic-simulation)
- Possible speedup of rolling horizon simulations
- cxvpy: An alternative to Pyomo?
- Subnetworks
- [Directed or mixed graph](#directed-or-mixed-graph)
- Use of pull requests and issues
- Legal framework ("oemof foundation")
- Branching and release strategies (Currently, dev is API-compatible to stable.)

**Mixed interest**
- Status of heat components

**User**
- [Speed poster session: projects using oemof](#speed-poster-session-projects-using-oemof)
- Simulating heat supply in oemof TESPy and solph
- Optimization of integrated energy systems of residential areas
- Applicability of windpowerlib for small scale wind turbines (in residential areas)


### Detailed description of topics

#### Dynamic simulation

Instead of minimizing the cost function, dynamic simulation allows simulation of dispatch following a set of rules. In the last dev meeting, a SIG has formed to discussed implementing that approach as an alternative to solph. Here, the considerations will be presented to decide how to continue.


#### Directed or mixed graph

Originally, oemof was designed using the concept of directed graphs. However, there are problems that could be modelled easier allowing also undirected edges (e.g. the one in [issue 567](https://github.com/oemof/oemof/issues/567). An example implementing a mixed graph is using [BIDIRECTIONAL_FLOWS](https://github.com/oemof/oemof/blob/dev/oemof/solph/models.py#L283-L286), where negative `actual_value`s are allowed.




#### Speed poster session: projects using oemof

(Planned for Thursday.)

A speed poster session combines a poster session with a very brief presentation. Every participant may bring one slide (PDF, no animations) and a poster (optional, max. A1) which serves as an introduction to the topic presented in the poster. During the introduction of participants, the corresponding slide is displayed. So, the others also get visual impressions of the corresponding topic. This way, it is much easier to memorize the interests and topics of the fellow participants: Topic and person are automatically linked in the audience's minds. When the floor is then opened, the posters can help inducing productive discussions. (For those, who do not bring a poster, the slide will be printed and used instead.)


## Attendants

1. [fwitte](https://github.com/fwitte), Fr
2. [Patrik Schönfeldt](https://github.com/p-snft), Mi, Do, Fr
3. Sunke, Fr
4. Steffen, Mi, Do, Fr
5. Lucas
6. Peter
7. Uli
8. [jnnr](https://github.com/jnnr)
9. [FranziPl](https://github.com/FranziPl)
10. [jakob-wo](https://github.com/jakob-wo)
11. [Alex-89](https://github.com/Alex-89) (BU Wuppertal), Th, Fr
12. Björn (BU Wuppertal), Th, Fr
13. Christian (FH Münster)
14. [birgits](https://github.com/birgits)
15. [Uwe (Uni Bremen)](https://github.com/uvchik)
16. [gnn](https://github.com/gnn), We, Th
17. Eva, Th, Fr
18. [Johannes (Uni Bremen)](https://github.com/joroeder)
19. [Okan (RLI)](https://github.com/oakca)
20. Lena (Fraunhofer IFAM), Th, Fr
21. Lukas (HS Pforzheim)
22. Benedikt (Uni Bremen), User-Part
23. David (Uni Bremen), User-Part

## Notes at the meeting

### Wednesday, 15.05.2019

**14:00 0.3 release plan and upcoming milestones (Uwe)**

Introduction to the logic of version numbers: Example 1.3.5
* major release: i.e. 1.3.5 becomes 2.0.0 (API changes possible)
* minor release: i.e. 1.3.5 becomes 1.4.0 (downward and upward compatibility must be given)
* fixes: i.e. 1.3.5 becomes 1.3.6
* in our case the second digit is the major release: i.e. 0.2.3 becomes 0.3.0 (API changes are possible, i.e. corresponds to the above change from 1.3.5 to 2.0.0)

Release Plan: Target date: end of May;
basically: dev branch can make any "minor" release (e.g. from 0.2.3 to 0.2.4)
Every issue should have a milestone (either next major or minor release)
Objective: when 0.3.0 is released, there should be no more issues that have a 0.2.x or 0.3.0 milestone left

Relationship of issue to pull-request at oemof: Create issue with information about the project to get the okay from the community; then create a pull-request; request review if you think you're done;

**14:30 Parallel Sessions: Organisational: Legal Framework ("oemof foundation") (Steffen)**

Benefits of a foundation:
* Representation of oemof as an organisation that is independent from the participating institutes.
* Fixing the non-valid copyright as "oemof developer".
* A foundation would be able to accept donations.
* A foundation would give an additional trust in the stability of the oemof group
* People would feel more responsible
* 5 euro Conference fee could be collected for dev/user meetings

Open questions:
* How would decisions be made?
* Could only members decide?
* Who would be allowed to become a member under which conditions? 
* Or would the decision process be separated from the foundation and go on as usual?

Arguments against a foundation:
* It is not clear how the foundation would alter the representation of the institutes. The website oemof.org already equally presents the participating institutes.
* Much work to establish institutionalized structures.
* It would not be possible to donate from project.
* It is much easier to finance something like "homepage hosting" in projects.

Examples of foundations:
* Eingetragener Verein (Example: FSFE (Free Software Foundation Europe) e.V., open EMS)
* openEMS as an example for a software foundation

Website oemof.org:

oemof.org | Projects  could name the partners of the listed projects
Who is represented on the website?
* Openstreetmap has "copyright osm contributors"
* Förderverein 

Speculation: Change of license could be possible if the existing license is non-valid

**Financing / giving paid support and tutorials**

Do we want to offer paid support and tutorials? If yes, do we want to offer them on our website and decide together who gets the job? Can an institution offer them on their website and take on a job without consultation with other developers?
Everybody can legally give oemof tutorials and sell support, but it might be a good idea to have a self-commitment that e.g. 10% of the money go into financing maintenance (documentation, website, development, ...) of oemof.

To-Dos:
* Find other projects, which are in a similar situation, and find out, how they do
* Johannes: ask and collect information from start-up supporting initatives about foundation (Bremen Starthaus, etc.)
* Jann: Will follow the issue and keep the contact to his RLI's colleague with expertise in foundations & business models
* Steffen: opens [issue](https://github.com/oemof/organisation/issues/44) for oemof foundation 
* Jann: financing. (Create an Issue to discuss the topic and collecting arguments) I will summarise the documented protokoll and ask the contributing institutions to give a statement.

**14:30 Parallel Session: CVXPY**

* Probably not a way to speed up `solph` but an alternative module
* Also probably even an easier entry point to writing a solph alternative than a dynamic optimisation module
* Needs contact persons with `solph` and `core` knowledge: @gnn & @uvchik can answer questions but don't have coding capacity
* Fix a workshop date to build a prototype

**14:30 Parallel Session: Kwargs, mandatory or optional parameters (s. Improve handling of kwargs #560)**

* Günni and Patrik develop concept/idea for some kind of validation function (or similar) that checks for wanted/unwanted keywordarguments until mid June.
* will also solve problem with inconsistent signatures of constructors

**16:00 Parallel Sessions: Organisational: Use of pull requests and issues, Branching and release strategies**

initial remark: The current workflow can be adapted, if the community decides to do so
Workflow with issues and pull requests:
    PR
* if you want to change some part of the code.
* Start pull request at the beginning of a new development. This invites comments and help at an early stage
* If you start a PR late in the process, feedback might be to change most of the work you already did, may lead to disappointment.
issues 
* for questions, problem, general remarks, bug reports
    
Roles:
* Better distribution of tasks would help oemof
* intermediately experienced devs can help moderate PRs of newbie devs, this take workload from "core devs (?)"
* for important decision, core devs can be consulted
* For this aim, we already have the teams with their respective responsibilities
* It seems to be relatively easy to get more devs, but much harder to get new maintainers
* Maintainers are responsible for a team and are the contact person for that team.
* Releasing is one of the maintainer tasks.
* In general, we need people that feel responsible for something

Naming:
* oemof could be renamed to solph.
* So oemof would be all of: solph, feedinlib, demandlib, TESPy
    
Requirements to a dev-chat solution for solph:
* nothing that has to be started and checked manually
* nothing that intervenes with private life
* mobile & desktop

Proposals:
* Rocketchat
* gitter

Wrap-up:
* There should be three layers: users, devs and "maintainer (?)"
* maintainers are contact persons within the teams (https://github.com/orgs/oemof/teams )
* Each team can decide to have a chat communication channel.
* Participants have to be made aware of the teams at the dev meetings.
* It is easy to step out of a team. It is no problem to re-enter a team.
* oemof/oemof could be renamed to solph

Todos
* Join links to "how-to-develop": Uwe
* Establish a communication channel for the solph-team
* Update team membership by writing to the issue https://github.com/oemof/organisation/issues/26
* Update developer docu: Describe process of becoming a member of the oemof organisation and teams: Johannes

**16:00 Bipartite directed graph**
* bipartite not important(?) -> delete from documentation
* directed -> probably important, delete bidirectional option? (currently in custom)

* 16:00 Parallel Session: Roadmap: Dynamic simulation:
    
Motivation:
* for some problems, generating a linear program is more effort than necessary in order to solve the problem; following an ordered set of rules can generate a solution for such problems much faster and in a more versatile manner
* sometimes it would be nice to directly compare rule based strategies
Problem: with non-cyclic graphs (cyclic) it is not possible to define the rule without further ado.
* Otherwise: flow maximizer/ minimizer
* Rules can/must change -> Dynamic simulation means state machine?
* Was also solution for Rolling horizon in pyomo, could be solved by cvxpy.
* Control strategies cannot be mapped

### Donnerstag 16.05.2019

**09:10 Lizenzen Stimmungsbild (Uwe)**

* GPL: Copyleft license (strong): weiterentwicklungen müssen ebenfalls copyleft sein
* LGPL: copyleft (weak)
* BSD, MIT
Possible situation: BSD/MIT licenced code can be used in GPL-Code but not vice versa.

Change oemof-Licence?
Note: everone who contributed to oemof in the past has to asked for agreement
Pro:
* Cooperation with other projects possible / less problematic
* status quo: sometimes not clear if we/oemof fulfil GPL-rules our self (legaly unclear), eg, using other packages or python itself (?)
    
Contra:
* keeping/having (L )GPL might be used as argument to publish code when argueing with superiors

Financing/contract projects support:
* There are currently requests for support orders. 
* This is seen as a good way to support oemof.
* It should be communicated with the oemof-dev-community, so that nobody feels passed over.
* If requests increase in the future, the message could first go to those who offer paid support,
* Then such requests can be distributed
* A short text and an email address on the website can be set up
* Jann takes the topic in hand and continues the discussion on an issue.
* Next meeting: Jann gives report of first support order projects

**09:30 Parallel Session: Getting "stuff" done**

Session: New Components (custom)
Questions:
* Q: We always have two classes for a component (Block and "normal" class). How should we refer to these classes? A: Proposal: Block class and component class
* Q: When do decision variables have to be defined with "pyomo.Var"? A: When the mathematical model contains a decision variable.
* Q: What is the SimpleBlock of pyomo?
* Q: What is the "noruleinit=True" of pyomo? A: Initializes a constraint leaving with no rule. The rule can be added later, e.b. using a BuildAction()
* Q: What does BuildAction() do? A: It allows to execute some function at the moment a pyomo model is built. https://pyomo.readthedocs.io/en/latest/working_abstractmodels/BuildAction.html#buildaction
* Q: How to do proper pre-calculation inside the components?
* Q: What does "@property" do (In the definition of "alphas" in class GenericCHP(network.Transformer))?
* Q: How should a constraint be developed? Is there a best practise / harmonised approach? A: custom (currently they might not be consistently implemented)
* Q: What does "super()"? A: super() enables you to use the functions of the parent classes.
* Example heat pump: How to wrap a / multiple components with pre-calculations into a new component without duplicating too much code?
* When does one have to use a block and when only the "normal" class?
* Under which circumstances and why is it necessary to define self.MYCOMPONENTS (set)? It does not seem to be always necessary. 

* Easy answer: If it is not necessary for running the code and the transformer works, better not define a new set. 
* If the set consists of all elements of the same component the set-definition is not necessary. If it is the aim to define a subset with diverging     constraints, the set-definition is necessary. 

* WHat do I use CONSTRAINT_GROUP=True for and what does it do?
* What is a group?
* Shall Var() be used to rename arguments/inputs? (like it seems to do in components.GenericCHP)
* What is the exact difference in building constraints with BuildAction() and expr+costraint()? 

* No final answer so far. Seemingly to different ways to define rules / do the same. BuildAction could be more efficient. 


To build a new component:
* Constraints
* API 
* Example

**Session: Consistent docstring (just Block-Docstrings)**

generell:
The "old" docstring doesn't show the mathematical background well, it is software oriented. It would be more informative, if it explains the constrains, etc in a mathematical way. Software-intern stuff like the creating of sets is not necessary there (can be seen in the code).

Where to find:
* block-classes of components (name is "nameofcomponent"Block in solph.components) or classes in solph.blocks

Comparison of docstring styles:
* windpowerlib
* solph
* outputlib
--> different function of the Blocks, thats why it is possible to compare
    
docstring templates:
1. generic chp block
-> time dependency P(t)
2. extraction turbine chp block
-> no time dependency e.g. P(t)
3. "old" docstring versions, see Transformerblock, flowblock, investmentflowblock, etc.: strict mathematicla formulation with all indices: flow[i, o, t]

Conclusion:
    
suggestions in order to build master template:
    
* created sets and subsets, which are defined now, should be removed for the new version. It is not necessary.
* created variables have to be adapted (Franzi asks Simon)
* time dependency must be integrated (Franzi will change ExractionTurbine)
* Constrains should be numbered (if there are more than 1 constraint)
order:
I) What is done for all components of block-class
1) new variables for all block of component
2) The following constraints are created
II) What is build / done if a specific attribute is set:
1) The following subsets are created - or leave out generally
2) The following variables are created
3) The following constraints are created 


Two different types of Block-Docstring: I) for generic Blocks like Flow and II) for specific ComponentBlocks like ExtractionTurbine.

I) Constraints have to be more generel (like "input"), because it is possible to model a lot of different technologies.

II) Constrains should be written in a technical/physical way with P or Q
P and Q must be explained in a table like in GenericCHP
New order in the table: attribute before explanation
Table should contain a new column which shows, what is a parameter and what is a decision variable


ToDo:
* Franzi will update the issue with this information



### User Part

**15:30 Parallel Session: district energy systems**
    
Presentation of neighbourhood projects:
* Steffen: Operational and plant optimisation
* Alexander: Network load in neighbourhoods
* Johannes: QUARREE100: Conceptual design and plant dimensioning
* Martha: E-Land: energetic island systems (at the edge of the electrical grid), consideration of mobility, heat und power
* Lena: EnaQ und QUARREE100
* Lukas: residential area, optimization with LCA 3data 
* Christian: resourceneffizienz: strom, wärme; Modelling of status quo and further efficient solutions for district energy systems - modeling just    starting
* Björn: Enavi: energy cells, residential aereas, heat load profiles for single houses: mainly solph modeling battery as primary regulation

to do:  

sub-groups:
mobility:
how to consider electromobility?

approach 1:
Assesment of  grid utiliziation without any charge strategies (worst case for grid)  (very simple approach)
assumptions:
* number / share of e-cars
* fix load profiles -> fix sink; problem: how to generate the profile? there must be one publication?
* charging load profiles dependent on cars-type, user, charging infrastructure, etc.
--> Data problem, demand profiles must be known

approach 2: Battery charge optimized (ie. variable electricity costs), but perfect forsighted:
* my cars can charge more intelligent, we give them just the informatin, when the car is plugged in the charging station
* generic storage connected to electricty bus, inflow limited trough max=boolean timeseries for "at charging station"  and connected to seperate bus to car utilization sink with timeseries (demand between "at charging 

approach 3: Battery charge optimized but including times at which SOC is known (100% at 8AM) = intentionally not optimal charge
* cars more intelligent but still not grid-supporting
* Ie. in mornings: Battery charge set
* Realized through generic storage as above and car utilization sink, but additionally a "Trigger" sink that requires the battery to be charged at eg. 8AM by demanding CAP_batt*Crate_discharge. To equal this out, a "balancing" Source feeds in exactly this demand a time step later (ensuring no circular flow). This can lead to issues with the car utilization pattern, so the "trigger" should be activated one timestep earlier than the car utilization starts.


**oemof.org - register: Modelle**
to do: create "fill-out" template to descripe the modell - link to github - maybe link to institution/project/user
* ENaQ Modell: Steffen & Patrik
* VPP Modell: Alexander
* R2Q Modell: Christian
* QUARREE100 Modell: Johannes

to do:
contribute to [improve oemof website issue](https://github.com/oemof/organisation/issues/41)

Tool for optimization of on- and off-grid electrification solutions (ie. SHS, various MGs including GenSet, PV, Wind, AC/DC Demand, National grid (with blackouts)), input through excel: Martha

Integrate with "existing modells" (https://github.com/oemof/organisation/wiki/Existing-models)


**Session Input/Time series**

Tutorials (discussion):
* windpowerlib -> 
* pvlib -> could be easier
Discussion:
* generation of demand time series


Misc:
    **kwargs beat named constructor parameters


### Freitag 17.05.2019


**09:15 Parallel session: oemof - solph**
* groups of components to represent e.g. electric car, house, etc.
  * Uwe indrocues groupings for building sets
  * bundeling of element to one bigger component - how to do?
  * alias classes for redefining
  * define a class which builds other classes
  * how to find results of e.g. house class
  * there is a approach for combining classes is in tabula

* objective function / costs / multiobjective
  * how to use different costs (emission, costs, etc.) to get different results
  * im modul constraints different additional constraints can be defined
  * for investment: the investment in nominal value can be coupled

* additional constraint:
  * for coupling the investment values
  * for everything you need

* investmentmode, how to do reinvest:
  * epc costen as a sequence ofr reinvestements ?

**11:20 Closing**

Next meeting
* keep maintainer/dev and dev/user split
* November or early December (five years party!)
* Beuth/RLI (Berlin)


Lessons learned/ feedback
* more coding and show more examples
* show models closer to the code(?)
* live coding tutorial was great
* collect uncommon problems that have been solved -> invite users to give presentation
* present solutions to problems from last meeting
* find persons in charge for sessions & protocolls
* issue auction 2.0 (evaluation next meeting if it works out)
* group tables for the sessions are a good idea
* speed poster session (announcement needed! or make it a requirement)
* agenda announcement should be earlier
* add possible session interests (incl. proposals) to registration

