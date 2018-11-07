## Date

The developer meeting will take place in Flensburg in November 2018, starting on Monday 05.11.18 at about noon and ending on Wednesday, 07.11.18 also about noon.

## Venue

Europa Universität Flensburg, Auf dem Campus 1, 24941 Flensburg, Building VIL1

Recommended accomodation: https://www.flensbed.de/en/homepage/

## Agenda - See topics (in three categories) below!

Protocols will be collected here: https://etherpad.net/p/3u8zT3RMbd
**For each session, one person should be assigned that writes a protocol.**

For sharing slides etc. we can use this cloud storage:
https://cloud.rl-institut.de/index.php/s/a2ETAX6Yw48Nyjn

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