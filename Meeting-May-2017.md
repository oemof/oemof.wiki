From Monday, 2016-05-09, 13:30, until Wednesday, 2016-05-11, 15:30, in Flensburg

Participants: Uwe, Caro, Simon, Clemens, Cord, Martin S., Günni, Guido, Birgit

Please add everything you think is important. We will prioritize and remove topics at the begin of the meeting. 

#### Organisation
* **Release cycle of oemof and its sub-repositories** (see [@gnn at oemof.db](../../../oemof.db/issues/8))
* Do we need periodical web conferences again or how are we organising ourselves?
* Discuss the [[How-to-release]]-wiki and define some rules (so far there are only suggestions)
* Write/push access to oemof and its sub-repositories repositories
* Merging rules and PRs (see [comment of @gnn](../issues/90#issuecomment-190855187))
* Adding AppVeyor ([example](https://ci.appveyor.com/project/wholmgren/pvlib-python-fv2to/build/1.0.69)) and Travis CI ([example](https://travis-ci.org/pvlib/pvlib-python/builds/108237964)) to check PRs
* How do we decide about new features? Who decides? (That's for sure an interesting question for oep-project i guess...)
* **Documentation / Docstrings**
* **Documentation of the sub-repositories**

#### Tests 
* How do we validate models/apps? How can we make sure that the framework code produces correct models it its used in a correct manner (checking interactions etc.)? 

#### Code 

### Structure
* Have a look at new proposed strucuture from new teams oemof-core and oemof-solph.
* Solph result_object: Dataframe only, indexed by base class objects?
* **Roadmap to create tests**
* Inherit a "Bus" produces a lot of additional but duplicate code (HeatBus)
* **How do we distinguish "real"/generic framework code and usefull but very specific code snippets that are 
worth sharing (e.g. bdew-heatprofile implementation in demandlib)?**
* **Proposal: Remove Simulation object for EnergSystem class in core.**
* uid general concept in new oemof structure (is it a solph specific thing) , allowed types for uids (str, tuple, etc.) ?

### Inputlib?
* **Find a generic way to generate objects from different data sources**
* **A look at ER-diagrams of different apps might help**
* **Would pandas be suitable?**

### Outputlib
* **What is missing and what is obsolete?**
* **What would be a suitable structure for different result types e. g. time series, economical params, technical params?** See: https://github.com/oemof/oemof/issues/85
* **How can the solph-result-dict and dataframe go along with each other? Parallel structures oder a combined object?**

### oemof.powerflow
* **Definition of class structure**
* **How do [oemof.powerflow](https://github.com/openego/oemof.powerflow) classes are/could be linked/inherited to/from oemof-core classes?**
* **Align [dingo](https://github.com/openego/dingo) class definition with oemof.powerflow class definition**
* **Integration of standard grid planning file formats (e.g. [CIM](https://en.wikipedia.org/wiki/Common_Information_Model_%28electricity%29)) for import and export of grids (required in dingo)**
* **Which aspects of grid planning resp. tools have to be respected for further design of oemof/oemof.powerflow (dingo and beyond)?**
* **Updates in oemof -> effects on dependent packages**

Lessons Learned/ Feedback:
* split sessions for total newbies and more advanced users
* introduction to oemof - talk about what is possible so people get a quick overview if it is a good tool to use
* tutorial where to find the documentation and how to work with it
other:
* establish forum for users
* youtube video for installation of oemof for example (use the openmod channel, janet nagel will do it)

#### Marketing
* **Lately, other open source models e. g. OSeMOSYS and PsyPSA are advertising a lot via different channels e. g. the openmod mailing list**
* **Should we also advertise more if we have new announcements, releases, etc.?**