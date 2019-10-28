## Date

The meeting will take place in Berlin in December 2019, starting on Wednesday 04.12.2019 at about noon and ending on Friday, 06.12.2019 also about noon.

## Venue

Beuth Hochschule für Technik Berlin ([location on OSM](https://www.openstreetmap.org/node/410124012#map=17/52.54550/13.35320))


## Suggested Accommodation

[Generator Berlin Mitte](https://www.booking.com/hotel/de/generator-berlin-mitte.de.html?aid=304142;label=gen173nr-1FCAEoggI46AdIM1gEaDuIAQGYAQe4ARfIAQ_YAQHoAQH4AQuIAgGoAgO4AsX07OwFwAIB;sid=48d5c9e8b388fec7bb72a64829621536;atlas_src=sr_iw_btn;checkin=2019-12-04;checkout=2019-12-06;dist=0;group_adults=1;group_children=0;highlighted_blocks=44076913_93756024_1_2_0;nflt=pri%3D1%3B;no_rooms=1;room1=A;sb_price_type=total;type=total;ucfs=1&#map_closed)  
[B&B Hotel Berlin-Tiergarten](https://www.booking.com/hotel/de/b-amp-b-berlin-tiergarten.de.html?aid=389184;label=metagha-link-mapresultsDE-hotel-2919521_dev-desktop_los-2_bw-58_dow-Wednesday_defdate-0_room-0_lang-de_curr-EUR_gstadt-1_rateid-0_aud-0_cid-67_gacid-1509401721;sid=48d5c9e8b388fec7bb72a64829621536;atlas_src=sr_iw_title;checkin=2019-12-04;checkout=2019-12-06;dist=0;group_adults=1;group_children=0;highlighted_blocks=200266501_191146885_1_2_0;nflt=pri%3D2%3B;no_rooms=1;room1=A;sb_price_type=total;type=total;ucfs=1&#map_closed)  
[a&o Berlin Hauptbahnhof](https://www.booking.com/hotel/de/a-o-berlin-hauptbahnhof.de.html?aid=304142;label=gen173nr-1FCAEoggI46AdIM1gEaDuIAQGYAQe4ARfIAQ_YAQHoAQH4AQuIAgGoAgO4AsX07OwFwAIB;sid=48d5c9e8b388fec7bb72a64829621536;atlas_src=sr_iw_btn;checkin=2019-12-04;checkout=2019-12-06;dist=0;group_adults=1;group_children=0;highlighted_blocks=24177406_91468472_1_2_0;nflt=pri%3D1%3B;no_rooms=1;room1=A;sb_price_type=total;type=total;ucfs=1&#_)

## Invitation

The Beuth Hochschule für Technik in Berlin will be our host for the next oemof developer meeting from Wednesday the 4th until Friday the 6th of December 2019. Let’s celebrate oemof’s 5th birthday and use these three days to develop new features and functions and to improve the organization and structure of the community.

https://oemof.org/2019/09/11/oemof-turns-5-anniversary-developer-meeting-in-december-2019/

If you want to register or have topics to add please contact us at https://github.com/oemof/organisation/issues/46 or via email (jakob.wolf@beuth-hochschule.de). We will develop the agenda based on your input.

## Agenda

Topics are to be collected in the next point. The agenda will be finalized in the end of October. 

We are going to have a WebConf to structure and finalize the agenda. If you want to be involved, please write your name to the doodle: https://dudle.inf.tu-dresden.de/mxN07JImcw/

Protocols will be collected here [[]]. For each session, one person should be assigned that writes a protocol.

### Timetable

#### Wednesday

 Time | Chair | Type |Topic
------|-------|-------|------
13:00 |  || Welcome and recap of previous meeting(s)
13:45 |  || Presentation of and (possible) amendments to the agenda
14:00 |  || 
14:30 | || Parallel sessions
-|  || 
-|  ||
-|  || 
15:30 ||| Coffee Break
15:45 ||| Parallel sessions
-|  || 
-|  || 
-|  ||
16:45 ||| Coffee Break
17:00 ||  | Plenum: Presentation and decision making
18:00 ||  | 
19:00 ||| Transfer to Dinner (possible Hotel check-in)
20:00 ||| Dinner

#### Thursday

 Time | Chair | Type | Topic
------|-------|-------|-------
09:00 ||  | Plenum discussions
09:30 ||| Parallel hands on sessions: Getting "stuff" done - Issue work
-| | |
-| | |
11:30 ||  |
12:00 ||| Lunch break
13:00 | | |
13:30 |  || 
14:00 |  || 
15:00 ||| Coffee Break
15:15 ||| Parallel sessions
-| || 
-| || 
-| || 
18:30 | | | Plenum
19:00 ||| Transfer to Dinner
20:00 ||| Dinner

#### Friday

 Time | Chair | Type | Topic
------|-------|-------|-------
09:00| || Morning briefing
09:15||| Parallel Session
-| ||
-| ||
10:15|||Coffee Break
10:30| || 
11:30| || [Recap and lessons learned](#lessons-learned-feedback)
12:00||| End


## Detailed description of topics

- **Do-a-thon**: finalize models tab on oemof.org
- **Decision**: come to a conclusion in the oemof foundation discussion: https://github.com/oemof/organisation/issues/44
- **Decision**: license discussion (@uvchik: just a report? see [#50](https://github.com/oemof/organisation/issues/50))
- **Presentation**: Scope, capabilities and limits of the [custom component SinkDSM](https://github.com/oemof/oemof/issues/622) (Session by @glssm/@nailend)
- **Presentation**: "postprocess multicriteria analysis" in order to select the best optimized scenario considering not only the economical criterion, but also other criteria (technical, social and environmental, for example) (Marc) (dev or user meeting?)
- **Presentation**: Short report on the experience giving paid support on python and oemof (@jnnr, https://github.com/oemof/organisation/issues/45) 
- **Presentation**: RLI mobility team built a wrapper for the rolling horizon approach (simulation with nonlinear constraints is possible) --> could we adapt this approach for heat questions as well?
- **Presentation**: Five years of oemof development: A look back to the very beginnings (talk by @gplssm / @uvchik :point_up_2: contributors welcome!) -> open the first evening event also to people who will not be at the meeting but anyhow connected to oemof in some way.
- **Presentation/Discussion**: Heat components under development:
  1. for the five components heat grid, heat storage, concentrating solar thermal, solar thermal and compressor heat   pump there will be a PR until the developer meeting --> open questions can be discussed --> the plan is to have a first release of the oemof-thermal repository until the end of the year. (session(s) by oemof_heat Team (Beuth/RLI))
  2. other components and functionalities like absorption heat pump, CCGT with additional firing, aquifer and aggregation of decentralized solar thermal plants are under development and could be discussed as well (session(s) by oemof_heat Team (Beuth/RLI))

- **Do-a-thon**: code organization/code maintenance in TESPy (fwitte)
- **Do-a-thon**: lower the access barriers for new devs in TESPy (fwitte)
- **Do-a-thon**: Windpowerlib - working meeting and next steps & priorities -> roadmap (@birgits, @SabineHaas, @uvchik)
- **Discussion**: unbundle `oemof` and `solph` to clarify the structure [#639](https://github.com/oemof/oemof/issues/639) (@uvchik).
- **Decision**: structure of a component and/or an alias/facade (see [#594](https://github.com/oemof/oemof/issues/594))
- **Decision**: Future of oemof.db?
- **Do-a-thon**: Full review of oemof-solph's (and tespy's?) Docs. Update, find errors, make a draft for a glossary.
- **Presentation**: (tentative) [Poster session](https://github.com/oemof/organisation/issues/46#issuecomment-539419178). We could repeat the poster session to allow attendants to present their modeling with oemof, or we could say that this is something we reserve exclusively for the user meetings.
- Custom DSM component
- Leave some slots open?
- Time for greeting words of representatives/oemof supporters ?
- Evening event (Champagne, old pictures etc.)



## Participants
1. Martha (RLI)
2. Marc (RLI)
3. [gplssm](https://github.com/gplssm/) (RLI)
4. c-moeller (RLI)
5. jakob-wo (Beuth)
6. FranziPl (Beuth)
7. jnnr (RLI)
8. birgits (RLI)
9. srhbrnds (RLI)
10. [fwitte](https://github.com/fwitte) (ZNES)
11. timroepcke (RLI)
12. [maltefritz](https://github.com/maltefritz) (ZNES)
13. [ckaldemeyer](https://github.com/ckaldemeyer) (ZNES)
14. SabineHaas (RLI) (Only Thursday until 03:00 PM and maybe Wednesday)
15. [uvchik](https://github.com/uvchik) (Uni Bremen)
16. Jonas Freißmann (ZNES)
17. jokechems (TU Berlin)
18. Yannick M. (TU Berlin)
19. Laura W. (RLI)
20. 
21. 