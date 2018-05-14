## Date

The next developer meeting will take place in Magdeburg in May 2018. starting on Monday 07.05.18 at about noon and ending on Wednesday, 09.05.18 also about noon.

## Venue

OVgU Gebäude 29  
Mo and Wed: Room 301, Tue: Room 018!  
Universitätspl. 2   
39106 Magdeburg   
<http://www.openstreetmap.org/search?query=geb%C3%A4ude%2029%20Magdeburg#map=19/52.13891/11.64581>

## Agenda

Protocols will be collected here [[https://etherpad.net/p/oemof_dev_may_2018]]. For each session, one person should be assigned that writes a protocol.

### Monday, 07.05.

12:00 - 13:00 Welcome, presentation of subjects and grouping of sessions.  
13:00 - 14:30 1st session  
14:30 - 14:45 Coffee break  
14:45 - 16:45 2nd session  
16:45 - 17:00 Coffee break  
17:00 - 18:00 3rd session  
18:00 - 18:30 Feedback from the parallel sessions and conclusion

#### Topic: Improving usability

* Improving the outputlib (uvchik, jnnr)
  * https://github.com/oemof/oemof/issues/475
  * https://github.com/oemof/oemof/issues/473
  * Make postprocessing easier with Analyzer object (proposal by Hendrik).
  * What about a unit system, similar to tespy?
* How can we improve the documentation? How can technical and mathematical description of components become more clear? (jnnr, FranziPl)
  * https://github.com/oemof/oemof/issues/428
  * https://github.com/oemof/oemof/issues/479

#### Topic: Modeling practice

* How do people use the pv-lib? Are there any experiences on modeling solar thermal plants / Concentrating solar power? (c-moeller, FranziPl)
* Representing nonlinear relations
* How is the demandlib used currently, what are expectations?
* How can TESPy be adopted by a larger community? Could there be interfaces with oemof/oemof? Can tespy be used in oemof_heat? (jnnr, fwitte)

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

### Topic: oemof-core

* Are extra constraints created by busses with only one in and outflow a performance issue?
* How could another library parallel to oemof-solph be integrated in oemof? 
* Automatic creating of buses when instantiating components <https://github.com/oemof/oemof/issues/304#issuecomment-370464133>
* How do we see models, scenarios, energy-systems...? <https://github.com/oemof/oemof/issues/140#issuecomment-370465145> What is the status of this discussion?
* Restructuring of `EnergySystem` and `Model` structure
   A sketch of different design ideas and current usage would be useful for the discussion on further development. We should collect them at one place (or collect links). issue 315

* Why can't we model only one timestep? (c-moeller) - could be interesting for timestep models; according to mloenneberga (Sarah) the problem in oemof is the storage state of charge restriction
  At the moment, this issue does not bother any of the attendants.

* Which modes of collaboration can we propose to a project like the MINLP project at TUB? http://www.energietechnik.tu-berlin.de/menue/forschung/laufende_projekte/minlp_optimierung/
* Do we want dictionaries as attribute? In the `param_results` the dictionary is dissolved [PR437](https://github.com/oemof/oemof/pull/437)
   Francesco uses Data containers, a class he defines in tespy, to handle attributes with several dimensions
   How can dictionary attributes be written in the param_results?
   results stores all the results, param_results are kind of superflous, as we have all the information in the energy system.
   Uwe will speak with Simon on what developments are planned

### Wednesday, 09.05

9:00 - 10:30 Session  
10:30 - 10:45 Coffee break  
10:45 - 12:00 Session
12:00 - 13:00 Lunch  
13:00 - 14:30 Session  
14:45 - 16:00 Extended afternoon session / Goodbye  

#### Topic: oemof cosmos and community

Topic: oemof cosmos and community

* wishlist and tasks of last developer meeting (<https://github.com/oemof/organisation/wiki/Developer-Meeting:-Protocol-and-Subsequent-tasks>)
* licensing under oemof-developer group (<https://github.com/oemof/oemof/issues/406>)
* We have the possibility to give an introduction into oemof at the Summerschool supported by the WorldBank; who can create a WS/Tutorial... to spread oemof? maybe you can discuss who would join a group to prepare that (topic from Berit who will not be there)
* Adapt the oemof.org front page to emphasize more the "uniqueness" of oemof (more community, less technical properties of the energy system modelling ("every model can do that")). The description of oemof here could be a start: https://forum.openmod-initiative.org/t/your-opinion-on-current-open-models/692 (c-moeller)
   Caro can make a proposal and distibute it for discussion. Discussion via issue (screenshots are also possible).
* Bus/Truck factor: How to practice sustainable software development as a community?

### Feedback
It was fun. Hopefully TESPy can be further integrated in the oemof cosmos.
It was a good opportunity to enter the community.
The meeting made clear that the boundary btw. users and devs are not strict. Maybe the different subjects are more important.
We have to think about how to handle how much user service we can supply. Maybe more of this can come from the users.
We could ask beforehand what people are interested in.
The last session when we split up was maybe most productive.
Günni could help more with the agenda setup next time.
Franziska could give an intro to oemof.
We need time limits on talks.
The developer got kind of in the background. 
We could ask the users beforehand, if they already have experience with subjects (e.g. own constraints, MILP, etc.)




## Attendants
* uvchik
* gnn
* fwitte
* c-moeller
* jnnr
* FranziPl