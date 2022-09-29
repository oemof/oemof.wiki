##  oemof and its layers

(source see [at gist](https://gist.github.com/cswh/33824e20b3f1b2142c18ef764b580c70))

![](https://cloud.githubusercontent.com/assets/11660292/14353226/6f4f4152-fcd8-11e5-8c27-c298fd36acd5.png)

### Core

- Fixed API (attributes/methods)
- There is a team of core/main developers making decisions via consensus
- New methods/attributes have to be approved by the core developers
- Fixed set of classes (class hirarchy cut-off at a certain level)
- using the oemof developer rules
- Special rules for new features
  - e.g. long developing cycle: meaning that the integration of new features takes longer because of possible effects on all oemof namespace packages

### Namespace

- Directly connected to oemof core classes
- Organisation team for every namespace-package (is part of namespace team)
- Packages sharing oemof's namespace have to understand/be able to work with the API
- They shouldn't be (designed to be) usable standalone (otherwise they'd be one level further out)
- using the oemof developer rules

### oemof

- using the oemof developer rules
- is mainly contributed by oemof-developers (otherwise it should be moved to linked energy modells)
- can be used as stand-alone application

### Linked or used energy modelling packages

- reasonably mature
- sustainable development
- good scientific standard
- sufficient documentation
- publications

### Used python packages

- reasonably mature
- sustainable development

## EnergySystem-Class

- container for entities 
- Graph algorithms as methods ("is connected?") 
- Grouping functionalities 
- ES as output of preprocessing 
- ES as input of postprocessing 
- Time  (pandas timeindex) 
- Space (geo - information that is not hold be entities) 
- NOT!: optimize-method / simulate-method etc. 
- NOT!: Simulation object / parameters
- Subclassing ES in oemof-namespace packages (oemof.solph, oemof.powerflow)


## Other decisions

- Move RLI-related application to RLI-group repository

## oemof.solph - refactoring

- Unique attributes (create table with names and description for discussion)
- How to deal with time-interval / time-horizon dependency of attributes (e.g. capex, opex_fix etc.)
- Remove default slack und excess variables from buses 
- Add time increment independecy in solph 
- Decided: solph will use "understand" datetime-index   