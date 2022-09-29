## Whiteboard

Wishlist: https://www.dropbox.com/sh/yd984fm5xxpp10v/AADTxzuJak2VZjkhWF47XNIka?dl=0

Aufgabenpakete: https://www.dropbox.com/sh/t13hb3c8svt32q5/AAA_oZcOuIBlQ1kp2dj4FEXXa?dl=0

## Date
4.12.2017 about noon and end on 6.12.2017 around noon

## Venue
Wind Energy Technology Institute (WETI), Raum V 4.01, https://goo.gl/maps/ftSSnTdjPxy

## Agenda

### Monday, 4.12.2017
#### 14:00 - 14:30 Welcome + short self introduction (max. 1 min)
#### 14:30 - 16:00 Top 1: oemof new projects and cooperations // parallel: Top 8: Last consultation on topics concerning v0.2
#### 16:00 - 16:30 Presentation of results from Top 1 for all
#### 16:30 - 17:00 Break
#### 17:00 - 18:30 Top 4: Integration of new developers/supporters by involving them into the 0.2 release // parallel: Top 7: Multi Period Expansion / Investment and Scenario Definition

### Tuesday, 5.12.2017
#### parallel to all Tuesday topics: Top 4: Integration of new developers/supporters by involving them into the 0.2 release
#### 09:00 - 12:30 Top 6: oemof project management and PR
#### 12:30 - 14:00 Lunch
#### 14:00 - 16:00 Report from break-out groups // heat components in oemof (PyTE)
#### 16:00 - 16.15 Break
#### 16:15 - 17:30 Top 3: heat components in oemof (how to integrate new projects/requirements?) // parallel: review/redesign of documentation (how to lower the entry barrier for new users?) and other TODOs
#### 17:30 - 18:30 What is oemof (towards a common vision)?

### Wednesday, 6.12.2017

#### 09:00 to 11:15 Communication & Workflows (dev-Forum, decision processes, knowledge transfer to new people, working in smaller groups, ...) // parallel: oemof-Book // parallel: responsibilities and roles (integrating new developers)

#### 11:15 to 11:30 Break

#### 11:30 to 12:30 Architecture of new outputlib // Open space

#### 12:30 to 14:00 Lunch

#### 14:00 to 15:00 Open space

#### 15:00 to 15:20 Conclusion and farewell

## Coordination of working groups
I suggest to gather a wishlist for workshop groups here. Please enter the topics you like to discuss, the objectives, a short discription of what you would like to have as content or maybe even how you would like to work in the group; you can also write whom you would like to join the group;
**everybody is also asked to write his/her name to participants of the groups that you would like to join.**

_until I learn how to add tables to a GitHub wiki we have to leave it as plain text...._

### working groups
**Top 1: oemof new projects and cooperations**   
**objectives**: good communication; knowing the acquisition and dissemination procedures of the different working groups; new common projects  
**short description**: I would like to clarify procedures and responsibilities for acquisition and dissemination activities in the different working groups to improve internal communication; Talk about target groups we want to reach to become oemof user or even developer (and how we can join forces to reach them); Furthermore talk about future topics we would like to develop projects for; I would be glad if the Flensburg group leaders could join that working group (Jochen Wendiggensen, Olav Hohmeyer,???) as well as those developing new projects (Ulf?,??) and if the need for future work could be discussed previous to the meeting in the groups.  
**Input about projects using/developing oemof for the preparation of the Top**:
past: SMENOS (using, RLI), BBB/(WindNODE) (using, RLI)
ongoing: phd-Uwe (dev., RLI), oemof_heat (dev., RLI), oemof_offgrid_app (dev., RLI), WindNODE (using, RLI)
proposals: oedb (Database not oemof, but connected); 
**joining efforts; joining models** Please reflect if we want to push that

**lead?/topic suggested by**: Berit   
**participants**: Berit Müller;   
**necessary time**: about 1,5-2,5h

**Top 2: heat components in oemof**   
**objectives**: overview about existing heat components/possibilities in oemof; coordinating future work on heat components  
**short description**: get an overview what is already existing, which projects are involved and how we can work together in the future. Jann and Caro already had a fruitful phone call with Cord who brought them up to date. Would like to follow up with focus on future work and its organization.
**lead?/topic suggested by**: Caro  
**participants**: Caro; Simon; Cord; Uwe; Jann; Philipp  
**necessary time**: about 2-3h

**Top 3: Non-linear equations / objective expression**             
**objectives**: Identify a general form to introduce piece-wise linear appr. in constr. and obj. expr          
**short description**: We often need a more detailed description of a system. Either technical constraints or market representation / costs, or both. In this section, lets discuss in which cases this makes sense. This is closely related to heat components. One question to be answered: How can we abstract from
concrete examples to generic formulations of constraint and objective expression. When do we actually want to model the problem not approximated, but with "real" non-linear or quadratic constraints (no problem in pyomo, and there exist open source solvers). However, for non-linear problems have problems, that we should provide initial solutions etc....
If we have time, we could also start coding some stuff ;-)         
**lead/topic suggested by**: Simon and Sarah             
**participants**: Simon; Cord; Sarah; Uwe; Jann; Caro                 
**necessary time**: 2- 3h          

**Top 4: Integration of new developers/supporters by involving them into the 0.2 release.**           
**objectives**: Learn how to contribute on real examples to lower entry barriers. Experienced developers are invited to help.                                  
**short description**: How to contribute? - Technical requirements, basic contribution rules, dealing with issues and PRs... Once you have made your first contribution the next one won't be difficult any more. We will improve the documentation, check and clean examples and write test and fix code depending on your skills.                                 
**lead/topic suggested by**: Uwe / Uwe                                        
**participants**: Philipp; Caro                                    
**necessary time**: from 4h up to one day (and more) depending on the overall timetable.                         

**Top 5: ~~Intensive work on documentation~~ Combined with Top4!**                                         
**objectives**: ~~bringing the docu up to date~~                                
**short description**: ~~founding a working group for hands-on work on documentation~~                       
**lead?/topic suggested by**: ~~Uwe~~                                    
**participants**: Philipp; y; z;                                                    
 **necessary time**: ~~about 1 day (vielleicht Top 4 sinnvollerweise an Tag 1 und anschließend Top 5) ~~          

**Top 6: oemof project management and PR**
**objectives**: better organization of oemof's collorative development    
**short description**: These are questions we should discuss:
* evtl. Untergruppen bilden
* Who is working on oemof and who is planning to contribute in which context (projects/PhDs) and topics? (Current and future projects, PhDs, developers, other participants)
* Joint acquisition of Projects (collection of ideas for acquisition of Projects)
* Would it be helpful if we handle oemof with project management tools /philosophy? (How often do we meet / who is organizing this?; Are tools required? own-cloud act.)
* How often do we meet / who is organizing this?
* Responsibilities PR (maintenance of web site, wishes for web site)
* Responsibilities for code parts and features (ist die Person, die code geschrieben hat dafür verantwortlich? Und wenn ja, wie lange?)
* Struktur code: wo gehört was hin (z. B. Plot-Bibliothek, CSV-Reader: in oemof, außerhalb oemofs)? Wer kümmert sich drum? Welche Verlässlichkeit erwarten wir? Zuständigkeiten klären (auch für User-Fragen)
* Wie machen wir oemof fit für neue Developer?
* Organisation of code documentation
* oemof roadmap (Future of feedinlib, demandlib, windpowerlib, ...)
* Beitrag zu oemof und wissenschaftliche Reputation


**lead?/topic suggested by**: Editha  
**participants**: Berit; Caro
**necessary time**: now it is 3.5h maybe we need less time... 

**Top 7: Multi Period Expansion / Investment and Scenario Definition**                                         
**objectives**: Discuss if we want to provide this, gather ideas.                                
**short description**: Multi-period investment can be a real benefit and I think this could really help leverage oemofs generic foundation by coupling dispatch and (multi-period) investment models. This could also be linked to a clever Scenario definition inside oemof!                 
**lead?/topic suggested by**: Simon                                    
**participants**: ?; ?; ?;                                                    
 **necessary time**: about 1 h

**Top 8: Last consultation on topics concerning v0.2**
**objectives**:                          
**short description**:       
**lead?/topic suggested by**:                              
**participants**:                                                 
 **necessary time**: about 1 h

**Space for more:**
ways for the inclusion of (optional) functionalities on the next developer meeting (for example: outputlib)

# Protocol

### List of attending persons
RLI: 
Berit Müller,
Editha Kötter,
Caroline Möller,
Jann Launer,
Sarah Berendes,
Uwe Krien,
Philipp Kassing,
Sabine Haas,
Birgit Schachler,

Beuth Hochschule:
Tillmann Bors

ZNES: 
Simon Hilpert,
Cord Kaldemeyer,
Stephan Günther,
Henning Thiesen,
Martin Söthe,
Kristian Reincke,
Francesco Witte

### Adjusted Agenda 
At the developer meeting we changed our original agenda and did the following instead. 
### Monday
14:00 – 14:30 
Welcome and indroduction of attendees 
14:30 – 16:00 
- parallel work in three groups: 
1. discussion about strategic decisions, project management and acquisitions of further projects
2. involvement of new developers, working on examples, introduction in Github and working on the oemof documentation
3. meeting of the more experienced developer


16:00 - 17:00 
-each group presents the results of their work 

17:00 – 18:30 
-collection of existing omeof projects and creation of a graphic
-the graphic is supposed to be uploaded on the website 

### Tuesday 
9:00 – 12:30 
- collection of wishes for additional functionalities
- development of workflows that ensure proper adding of functionalities 

14:00 – 16:00
parallel work of two groups: 
1. collecting the wishes and creating work packages; these work packages and the persons that were obliged to work on them are captured in a table 
2. which topics need more time for dicsussion on the developer meeting? 

16:00 – 18:30
parallel work of two groups:
1. how should new project be included and added to oemof; creating workflows and best practices 
2. further work on the 2.0 release 

### Wednesday

 
9:00 – 11:00 
-discussion: oemof book  

11:00 – 12:00 
-more and less experienced developers determine which barriers exist in the developing process and how they can be overcome 
-how can new developers be integrated more successfully; how can the bulk work of the project be transferred to the "newcomers"

idea: a new Github team could be created in which new developers have the chance to work on "easy problems"; 
thereby new developers could overcome the barrier of being overwelmed by problems to complicated for their skill level; 
alternatively one could introduce a tag that would correspond to the team as it is proposed by Github lately 


12:30 – 14:00 
-further work on the release

14:00 
-goodbye 

### Wishes
A list of the wishes from the flipchart wishlist sorted by subject:

#### Presentation of oemof / PR-strategy

* use news function
* mails
* add oemof projects on website
* establish an overview over papers/publications
* improve links
* use openmod forum for PR/News
* improve and adapt documentation
* realise the role of the oeomof book

#### Transfer experience

* integrate new developers
* define review process
* define what "newbs" should/could do
* care for continuity and stability
* Regular telcos (organised by "newbs")
* developer forum
* Dialogue btw. users and developers
  * good system
  * good presence
  -> Forum

#### Decisions

* establish a tool for making decisions
* make decisions in heterogenous subgroups

#### Philosophy/vision
* develop a common vision/philosophy for oemof
* define and confine range of oemof's functionality

#### Other points I currently don't understand what they refer to (please help!)
* "übergeordnetes Kümmerboard"
* index descriptions


### Work packages and responsibility 
| Work package/ task | Responsible Person |
| ------------- | ------------- |
| Project Website |  Berit (Lilly)| 
|Forum||
|Readme / get started | PK|
|Please text| |
|Website updates| Jann|
|Transmit wishlist in wiki |Jann|
|Documentation- improvement| PK| 
|Developer Rules| |
|upload rules visibly|Birgit|
|complement paper | Cord|
|complement philosophy / vision | Jann|
|develop vision, document it + prepare it for  new meeting||
|News-Maintenance| Caro + Cord|
|PR for v 0.2|Editha|
|develop PR strategy for next meeting| Editha|
|proposal for decision process| Caro (Berit)|
|proposal for review process (Pull R.)| |
|add indice explanation to documentation | Sarah|
|define extent of oemof functionalities| |
|Wartung der Verantwortungen (der Github-Teams → Entscheidungen in Kleingruppen)|	Uwe (alle)|
|Verantwortungen über Teams im Wiki (rules decision making doku)|	Birgit|
|Regelmäßige Telko wiederbeleben|	Tillmann|
|„Developer Welcome“ verbessern|	Jann|
|Betreuung Website – Publikationen ergänzen| 	Caro|
|Vorbereitung nächstes D-Treffen|	Jann|
|Vorbereitung nächstes U-Treffen|	Sarah|
|Dev-User Meeting prominenter bewerben (häufiger?)|	Caro|
|Entwicklungsideen sammeln	|
|Doku: How to fix the documentation|	Caro|
|Webkos: Abbau von Hemmnissen|	|
|Protokoll scheiben|	PK|
