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


