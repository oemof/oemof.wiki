# Join the first TESPy Community Meeting!

Connect with fellow users and developers to exchange ideas, learn about the latest TESPy features, and shape the future of the project. The meeting **is open to everyone interested in TESPy – whether you’re just starting out or have been using it for years.**

## What to Expect

- Insights into TESPy’s current status and roadmap
- Project/model pitches from the community
- Hands-on tutorials for basic and advanced topics
- A collaborative hackathon to learn how to and to develop new features, improve documentation etc..
- You don’t need to be an expert to join - in fact, beginners are especially welcome!

## Date and Venue

- Dates: 13.10. to 15.10.
- Location: Flensburg University of Applied Sciences, Kanzleistraße 91-93, 24943 Flensburg

## How to find the meeting room?

- Take bus 5A or 8A from city center or main station to "Campus Hochschule" or
- a 15 minute walk from main station/30 minute walk from city center.
- Go to the main entrance of building "Gebäude H" (very left of building), there will be signs guiding you to the room: https://www.openstreetmap.org/relation/2271863#map=19/54.774772/9.449912

## Registration

- Please register through this form: https://cloud.oemof.org/apps/forms/s/dniXd9EZ7YoErzp3NfJ3WHG7
- Participation is free of charge, breakfast/lunch/dinner are self-paid, coffee and cookies will be available

## Agenda

### Day 1

- 12:00 lunch for early arrives
- 13:00 welcome coffee and socializing
- 14:00 agenda update and topic overview
- 14:15 recent developments in tespy and development roadmap, collection of tutorial and hackathon topics
- 15:00 break
- 15:30 project and model pitches from the community, introductory tutorials
- 17:15 wrap up and planning of the next day
- 18:00 leaving for dinner
- 18:30 joint dinner at city center: Alex Kitchen Flensburg - Südermarkt 13/14, 24937 Flensburg - https://alex-kitchen.de/standorte/flensburg

### Day 2

- 09:00 coffee
- 09:15 tutorial session 1: Debugging your models with tespy v0.9
- 10:30 break, group picture
- 11:00 tutorial session 2: Model compressors according to datasheets: The PolynomialCompressor class
- 12:30 lunch
- 13:30 tutorial session 3: open for topic suggestion
- 15:00 break
- 15:30 tutored hackathon parts 1 + 2: open for topic suggestion
- 17:30 wrap up and planning of next day
- 18:00 leaving for dinner
- 18:30 joint dinner at city center: Restaurant "Roter Hof" - Rote Str. 14, 24937 Flensburg - https://roterhof.de/

### Day 3

- 09:00 coffee
- 09:15 tutored hackathon part 3: open for topic suggestion
- 10:45 break
- 11:00 wrap up and planning of next meeting
- 12:00 farewell, lunch for who likes to stay a bit longer

## Topic collection

This is a list of possible topics for the tutorials and the hackathons. You are
invited to send your own topics, wishes, ideas with your registration.

### Tutorial topics

- Introductory tutorial
- What you can do with UserDefinedEquations
- Integrate tespy models in (automated) workflows
- New components and how to use them
  - MovingBoundaryHeatExchanger
  - PolynomialCompressor
- How to create your own components
- Collaborate through git + GitHub

### Hackathon topics

- Implement an ejector model
- Discretized heat exchanger models
- Documentation
  - Example for coupling heat storage model with heat pump model
  - Workflow integration best-practice
  - Examination of differences between specific components, with the goal
    of showing, that there are multiple components available and teaching,
    when to use what component?
    - SimpleHeatExchanger, HeatExchanger, Desuperheater, Condenser, MovingBoundaryHeatExchanger, DiscretizedHeatExchanger (to be implemented)
    - Compressor, PolynomialCompressor
    - Turbine, SteamTurbine
    - CombustionChamber, DiabaticCombustionChamber
- REFPROP mixture utilization
- Disentangling set_attr methods of components and connections
- Alternative fluid property back-ends, and allow to pass args/kwargs to the Wrapper classes
- Port/implement features developed by ipu (energy mapping of industrial
  processes)