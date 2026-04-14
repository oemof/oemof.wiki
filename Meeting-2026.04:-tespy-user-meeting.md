# TESPy Community Meeting April 2026

## Date and Venue

- Dates: 13.04. to 15.04.
- Technical University of Brunswick

## Registration

- Please register through this form: https://cloud.oemof.org/apps/forms/s/KGPbPMQQJdeCRkmsEsi86Ezq
- Participation is free of charge, breakfast/lunch/dinner are self-paid, coffee and cookies will be available

## Agenda

### Bookkeeping: https://cloud.oemof.org/s/CZ6YJoFFRnN3DLH

### Day 1

- 13:00-14:00: arrival/registration
- 14:00-14:30: welcome
- 14:30-15:00: recent updates and development roadmap for tespy
- 15:00-15:30: short pitches of user topics
- 15:30-17:15: tutorials: introductory and best practice for starting values in automated simulations
- 17:15-17:30: recap and planning for day 2
- 18:30: dinner at Eat & Grill (https://eatgrillbar.de/)

### Day 2

- 09:00-09:15: coffee
- 09:15-09:30: topic pitch, break out group forming
- 09:30-10:45: tutored hackathon: new ejector class
- 10:45-11:15: break, group foto
- 11:15-12:45: tutored hackathon: ModelTemplate and Subsystem classes
- 12:45-13:45: lunch
- 13:45-15:00: tutored hackathon: ModelTemplate and Subsystem classes
- 15:00-15:30: coffee
- 15:30-17:15: tutored hackathon: Pinch analysis
- 17:15-17:30: recap and planning for day 3
- 18:30: dinner at Troja (https://troja-braunschweig.eatbu.com/?lang=de)

### Day 3

- 09:00-09:15: coffee
- 09:15-09:30: topic pitch, break out group forming
- 09:30-11:15: tutored hackathon: Documentation refactoring
- 11:15-11:45: consolidation, feedback round
- 12:00: farewell

## Topic collection

This is a list of possible topics. You are invited to send your own topics, wishes, ideas with your registration.

- Implement an ejector model
- ModelTemplate class for integration of models in workflows, optimization, model coupling
- Best practices for starting value generation in automated model executions
- Pinch analysis integration
- TESPy graphical user interface
- Documentation
  - Example for coupling heat storage model with heat pump model
  - Examination of differences between specific components, with the goal
    of showing, that there are multiple components available and teaching,
    when to use what component?
    - Compressor, PolynomialCompressor
    - Turbine, SteamTurbine
    - CombustionChamber, DiabaticCombustionChamber
- Develop roadmap towards tespy version 1.0: Changes/cleaning of code base, changes in API, additions of features
- Bring your model to collaboratively work on issues, features, ...
- Disentangling set_attr methods of components and connections
- Alternative fluid property back-ends, and allow to pass args/kwargs to the Wrapper classes
- Align tespy and fluprodia
  - Unit specifications in fluprodia
  - plotly Figures with fluprodia
  - Variable names (specific volume in fluprodia: "vol", in tespy: "v")