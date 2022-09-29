## Date

from December 1st to December 3rd, 2021

Registration closed.

Location:

BIAS – Bremer Institut für angewandte Strahltechnik GmbH, Klagenfurter Straße 5, 28359 Bremen 

## Meeting information

**Conference call**
[https://bbb.zfn.uni-bremen.de/b/uwe-cgt-coo-yn2](https://bbb.zfn.uni-bremen.de/b/uwe-cgt-coo-yn2)

**Etherpad** (for minutes and notes)

[https://yopad.eu/p/oemof_dev_2021-365days](https://yopad.eu/p/oemof_dev_2021-365days)

## Agenda

**First rough draft**

### Timetable

**P**: Presentation/Input

**Do**: Do-a-thon/Hands-On-Session

**Talk**: Discussion

#### Wednesday, 1.12.

 Time | Topic | Chair | Type  
------|-------|-------|------
13:00   |Arrival and Welcome |   | P
.  |Presentation of the agenda |  | P
.  |Report from the packages|    | P
14:00   |Overview Issues/PRs |      | P/Talk
15:00   | Discussion / Decision making / Prioritising issues |      |Talk
_15:30_ |_Coffee Break_| -     | -
16:00   |Foundation meeting|    | P/Talk
_18:00_ |  | -     | -
18:30     |Transfer to Dinner (possible Hotel check-in)|  | 
19:30     |Dinner| |

#### Thursday, 2.12.

 Time   | Topic | Chair | Type  
------  |-------|-------|------
09:00   |Morning Briefing, Overview of groups  |     | P
09:10   |Parallel Hands-on Sessions I |     | Do
_10:30_ |_Coffee Break_| -     | -
11:00   |Parallel Hands-on Sessions II |   |Do 
_12:30_ |_Lunch_| -     | 
13:45   |Plenary - Report and Status of the Sessions; optional: Discussion and Decision making |     | P,Talk
14:00 (14:30)   |Parallel Hands-on Sessions III |    | Do
_15:30_ |_Coffee Break_| -     | -
16:00   |Parallel Hands-on Sessions IV |  | Do  
17:45   |Report and Summary, collecting open issues Plan for the next day|   | Talk 
_18:30_ |Transfer to _Dinner_ |     | Food

#### Friday, 3.12.

 Time   | Topic | Chair | Type  
------  |-------|-------|------
09:00   |Morning Briefing  |      | P
09:05   |Parallel Sessions |      |
_10:30_ |_Coffee Break_|     | 
09:05   |Parallel Sessions |      |
11:30   |Recap, Feedback and Lessons Learned|       | Talk
12:00   |Bremer Group Photo!!!|Someone with a camera| Modeling 😉
_12:30_  |_End of Dev Meeting_|      |

General notes - oemof dev meeting 2021

(notes/outcome/dicussion specific for certain issues should be written directly at the issues.)

Uwe Krien Bremen (uvchick)

    Jann Launer Berlin (jnnr)
    Geo Kocheril
    Fernando Andres Penaherrera Vaca Oldenburg (Fernando3161)
    Ekaterina Zolotarevskaia (e-zolotarevskaya)
    
## Attendees:
1. [Uwe Krien](https://github.com/uvchik)
1. [Johannes Röder](https://github.com/joroeder)
1. [Stephan Günther](https://github.com/gnn) 
1. [Johannes Kochems](https://github.com/jokochems)
1. [Simon Hilpert](https://github.com/simnh)
1. [Francesco Witte](https://github.com/fwitte)
1. [Patrik Schönfeldt](https://github.com/p-snft)
1. [Steffen Wehkamp](https://github.com/busiing)
1. [Caroline Möller](https://github.com/c-moeller)
1. [Jann Launer](https://github.com/jnnr)
1. [Fernando Andres Vaca Penahererra](https://github.com/Fernando3161)
1. [Ekaterina Zolotarevskaia](https://github.com/e-zolotarevskaya)

    
# Wednesday, 1.12.
## 13:00 Arrival and Welcome
* Presentation of the agenda
* Report from the packages

## 14:00 Overview Issues/PRsP/Talk

## 15:00 Discussion / Decision making / Prioritising issuesTalk

## 15:30 Coffee Break--

## 16:00 Foundation meetingP/Talk

## 18:00--18:30 Transfer to Dinner (possible Hotel check-in)

## 19:30 Dinner

####### THEMENFINDUNG ########################################

Topics-to-discuss (Decision / Feedback wanted):

- Fernando & Steffen:

- timeindex vs. timesteps: Uwe

- Alternative to pyomo?! 

- network: Edge vs. nodes

Small-topics-just-do-it:
    - https://github.com/oemof/oemof.network/pull/7 (network.entity, small enough?)
    - https://github.com/oemof/oemof.network/issues/8 (network release, small enough?)
    - https://github.com/oemof/oemof-solph/issues/749
    - https://github.com/oemof/oemof-solph/issues/755 (resolved)
    - https://github.com/oemof/oemof-solph/issues/784 (resolved)
    - https://github.com/oemof/oemof-solph/issues/726 (resolved)
    - https://github.com/oemof/oemof-solph/issues/744 (closed)
    - https://github.com/oemof/oemof-solph/issues/699 (needs short discussion)
    - https://github.com/oemof/oemof-solph/issues/729 (respective PR seems already merged (?))
    - InvestmentFlow wrapper (analogue to NonConvexFlow wrapper)


(WindPowLib) @FERNANDO contact Uwe
#116  No power curve data for small  wind turbines?
#120  Add Data from  wind-turbine-models.com

(TESPy)
- no issue yet, will come: need tips for implementation/structure of optimizations suite for power plant models using genetic algorithms


# Thursday, 2.12.

## 09:00 Morning Briefing, Overview of groups

## 09:10 Parallel Hands-on Sessions (MAINTANANCE)

-  Use solph.components._sink.Sink as markets
- historical prices / data collection for markets; create an own repository for that
- feature: provide different components
 discussion: licensing might be an issue, provide somewhat randomized, not real historical data

- Timeindex / Timestep (Uwe bereitet Session vor.)
- with n timesteps only n-1 intervalls, but place intervall before the first timestep
- results: timestep 0 is missing, but actually, we start with timestep 1 -> problem with initial_storage_level?
- specify timesteps and timeincrements -> timesteps as point in time; time increments as intervals
- you can specify timesteps and timeindex even contradictory
- Johannes K: Issue a user feedback for this purpose is sensible
- Consolinno proposal: Use 8761 timesteps, but 8760 intervals -> intervals with one NaN entry
- Günni: using n+1 timesteps is practical; pandas does not support time intervals for indexing
- to discuss: clear definition / several possibilities? What should results be?
- Johannes R: different indexing of results index with timestep or time increment is tricky
- Jann: no need for an extra time step
- Johannes K: results: real time steps vs. synthetic time steps -> supporting synthetic time steps in results when synthetic time steps are fed in would be nice
- Result: Uwe provides a solution

- To-Do IMPORTANT: neuste pyomo Version (Simon)
- analysis of Simon: issue might be the kind of (successive) constraint creation we use; but not yet 100% clear

    - docstrings & investment flow wrapper (Johannes R.)
- resolve #796, investment wrapper PR # 799: https://github.com/oemof/oemof-solph/pull/799
- discusson: copy (identical) docstring -> link upper class?
- parameters that are passed may be listed
- pass down all arguments of flow or keep using kwargs? -> decision: explicitly list arguments of Flow
- documentation: double documentation or link to classes to have everything centrally documented -> decision: central documentation and link it
- in the future, users shall use InvestmentFlow objects

    - user feedbacks (parameter warnings / errors) (Günni, Johannes K.)
- check inconsistencies right before model build

 - node  labels oemof.network (issue 12) (Patrik, Günni)
- network / Edge history and changes in network; discussed API breaks limited to oemof.network and probably won't affect solph directly
- split nodes vs. Edges
- labels to be strictly defined as data type string? -> internal string casting is used
- named_tuple might be used for naming already

- small issues (Johannes K.)
- Resolved #784 with PR #802: https://github.com/oemof/oemof-solph/pull/802
- Resolved #755 with PR #80

## 10:30 - 11:00 Plenum Session und Break

- discussion on time indices and timesteps: add an additional timestep?

## 11:00 Parallel Hands-on Sessions

- (get rid of) kwargs: https://github.com/oemof/oemof-solph/pull/733 (alles neue ohne **kwargs!!, Patrik) Vormittag, Günni, Johannes K (Francesco: interested in result of discussion, transfer structure to tespy? I cannot joint right now, will return after lunch)


## 12:30 Lunch-13:30


## 14:00 Parallel Sessions (FEATURES)

(d) multi-period / stochastic modelling / multi-objective modeling: (architecture decisions + support)
- https://github.com/oemof/oemof-solph/issues/793
- https://github.com/oemof/oemof-solph/pull/750
- multi-period:
- discussion on periods
- will be updated / integrated into v0.5.0
- https://github.com/oemof/oemof-solph/issues/778 #778  OEMOF Solph does not record enough information to support  stochastic programming (support wanted)
- open_plan project: cellular approach
- proposed new feature: optimizing system's ancillary service potential (balancing energy provision)
- balancing function to restore the system balance
- optimized variables: storage usage, additional consumption or provision from/to the grid
- two-stage:
- first stage problem: global variables and expected value of stochastic variables
- second stage problem: ancillary services costs -> constraints different for all scenario
- implementation in Julia using StochasticPrograms.jl
- integration into oemof:
- mpi-sppy - pyomo-based stochastic programming packge
- pyomo results differ
- ancillary services potential as a custom constraint
- minimal amount of control energy to be provided
- number o scenarios
- constraint uses mpi-sppy
- screenshare: assign objective using pyomo expressions (oemof.solph improvement tbd)
- multi-objective model: 
- https://github.com/oemof/oemof-solph/pull/756

## 15:30 Coffee Break

## 16:00 Parallel Hands-on Sessions #################################

## (a) 16:00 Tabular-Runde
https://github.com/oemof/oemof-tabular/pull/21
https://github.com/oemof/oemof-tabular/issues/29
https://github.com/oemof/oemof-tabular/issues/27

## 17:00 

## 17:45 Report and Summary, collecting open issues Plan for the next day

## 18:30 Transfer to Dinner


# Friday, 3.12. 

- Orga-Topics:
- star oemof packages ;-) (Sichtbarmachung von solph)
- Forum
- next meeting / appointment and format for meetings
- idea of Uwe: one big oemof meeting in late spring / begin of summer (May) + one coding meeting in winter (November)
- open dev meeting for people interested in development, but not for sole users; one aim is to target new devs
- decision on meeting formats: as proposed by Uwe (see above)
- next meetings:
- user:
- location: Flensburg (with Vorbehalt)
- appointment: 18.05.-20.05.
- dev:
- location: Magdeburg (with Vorbehalt)
- appointment: 09.11.-11.11.
- new formats
- Francesco: offer online workshops / tutorials in between meetings -> needs somebody to plan
- regular format would be nice
- Francesco will provide a TESPy tutorial; Uwe could provide a workshop, but does not want to push
- decision: appreciated
- idea: Francesco will start and we'll see how it goes
- maintainance (Wer fühlt sich für was verantwortlich?)
- website: (ask, who is responsible for logos and windpowerlib result on website (https://github.com/oemof/oemof/issues/41#issuecomment-983607072) and update the page)
- news mailings do not work properly
- ask Steffen for website maintenance =) 
- ideas: do not register on webpage, but use mailing list (question: where to place mailing lists?)
- Patrik initializes a website tech meeting
- Uwe checks posteo mailing list
- openmod forum / user support channel(s)
- Uwe and Patrik are responding as of now
- discussion on mailing list (as an alternative?): lower hurdles -> accepted as an alternative
- time-wise trade-off between user support and dev stuff
- currently, there is no clear communication on which channel(s) to use for user support
- issues on GitHub
- feel responsible
- Johannes R checkt oemof/oemof Repository
- oemof/oemof-solph will be checked by all -> clean up until next user meeting; close old issues
- advertisement / communication
- place logo on slides and stuff
- list on institute's home pages
- mention it whenever possible: "Oh by the way, we are using oemof which is awesome."
- teaching in universities; theses
- idea: provide examples / working material -> Simon's idea: write an outline for that
- discussion on common pojects / contents -> synergies? -> something for the user meeting

- Ändern von Objekten nach Instanziierung - Günni (Decision wanted - wollen wir das?)
- https://github.com/oemof/oemof-solph/issues/139
- https://github.com/oemof/oemof-solph/issues/196
- https://github.com/oemof/oemof-solph/issues/528
-> decision: no urgent need for now; performance-wise, this is not a big deal; in case it will be needed, 

- Tespy / Solph (Francesco)
- not discussed

- Time delay / Heat pipeline
- https://github.com/oemof/oemof-solph/pull/619
- https://github.com/oemof/oemof-solph/issues/795)
- opinion of Patrik: graph-theoretical way for implementation -> solve via a component
- decision: introduce a new component; Johannes R's plans can also be solved via a component

-  #728  Rename GenericTransformer   (Decisions session)

Topics to be discussed and then implemented:
- Processing: (Freitag)
- https://github.com/oemof/oemof-solph/issues/794
- https://github.com/oemof/oemof-solph/issues/781
- https://github.com/oemof/oemof.network/issues/12
- https://github.com/oemof/oemof.network/issues/12 (Allow to get nodes by label)
#458  Results to CSV (Postprocessing)
#431  Add economic calculations to oemof  2  

- https://github.com/oemof/oemof-examples/issues/66 (examples in libs, good point!)
-> Also: examples as ipynb to make integration into docs easier. (Freitag) -> topic for user next meeting?
- es gibt examples paket-übergreifend (bisher wenige)
- discussion:
- double structure: examples for one package into the packages (for maintainabiliy); larger and multi-package examples into oemof-examples
- use oemof-examples as an archive
- bundle examples into a zip file -> easy accessability
- idea: streamline examples -> add single functionality; modular structure
- decision: development and testing in the packages, release in oemof-examples (copy one snapshot); oemof-examples contains the multi-package examples
- in the repos, distinct standard tests vs. extended example-tests (using different CI events)

- How to keep knowledge within the oemof-communiity about rather complicated components (e.g. Generic-CHP)
- docs: problem-oriented structuring?
- docs, examples, paper + (historical) contact data
- docs restructuring seems reasonable (needed anyways for v0.5.0)
- how to spot bugs? -> will remain an issue

- timesteps vs. time index
- allow for 8760 or 8761 timesteps to be fed in
- introduce a flag to allow for 8761 timesteps and introduce one column with None
- Günni; idea: raise error if time index vs. periods are used
- decided anyways: make time definition and documentation clearer

https://bbb.zfn.uni-bremen.de/b/uwe-cgt-coo-yn2

# Timetable Friday

## 09:00 Morning Briefing

## 09:05 Parallel Sessions

## 10:30 Coffee Break

## 11:30 Recap, Feedback and Lessons Learned

## 12:30 End of Dev Meeting

## Feedback Collection:
###Overview Issues/PRs:
- OnlyOffice List of  139 issues might now be the best moderating format
- Could benefit from PPP similar to issue auction
- Aim of prioritization and classification (scale / tags) not clear
- issue auction / systematically checking and going through issues would be a nice thing to re-activate
distributing larger issues is a nice idea (same as for revision of docstring)
- find an easier format for prioritizaton -> preparation is needed; was planned, but time is limited; Uwe plans to structure a bit more (using scripts and comment database)
- organize session heads would be nice
- Hybrid format is not the preferred choice; maybe open for dedicated sessions, but takes away flexibility
- opportunity to have a "look over the shoulder" and ask questions for newcomers is great. dev-chain is well structured and complicated for newbies (git, fork, branch, PR, automated  tests, debugging, ...)
### Hands-On Sessions
- Very productive - get's work done
- kind of nice; could have even more time for that and try to bundle discussions
### Organisation
- Meeting links are not available from "outside" (Pedro didn't find them) -> I found it on "https://github.com/oemof/oemof/wiki/Meeting-December-2021-(hybrid)"
- BBB rooms worked well
- The "Bremer" were good to understand (tolles Raummikrofon) 
- very welcoming for interested newcomers (thanks)