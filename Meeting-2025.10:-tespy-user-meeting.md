# Join the first TESPy Community Meeting!

Connect with fellow users and developers to exchange ideas, learn about the
latest TESPy features, and shape the future of the project.

## What to Expect

- Insights into TESPy’s current status and roadmap
- Project/model pitches from the community
- Hands-on tutorials (intro to advanced topics)
- A collaborative hackathon to develop new features and improve documentation

## Date and Venue

- Location: Flensburg University of Applied Sciences, Kanzleistraße 91-93, 24943 Flensburg
- Dates: 13.10. to 15.10.

## Registration

- Please register through this form: https://cloud.oemof.org/apps/forms/s/dniXd9EZ7YoErzp3NfJ3WHG7
- Participation is free of charge, breakfast/lunch/dinner are self-paid, coffee and cookies will be available

## Draft Agenda

### Day 1

- Get together
- tespy status quo and roadmap
- project/model pitches from the community

### Day 2

- Debugging your models with tespy v0.9
- Model compressors according to datasheets: The PolynomialCompressor class
- User tutorials part 1
- tespy development roadmap
- Hackathon part 1

### Day 3

- Hackathon part 2
- Closing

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
- collaboration through git + GitHub

### Hackathon topics

- Implement an ejector model
- Discretized heat exchanger models
- Documentation
  - Example for coupling heat storage model with heat pump model
  - Workflow integration best-practice
  - Examination of differences between specific components, with the goal
    of showing, that there are multiple components available and teaching,
    when to use what component?
    - HeatExchanger, Condenser, MovingBoundaryHeatExchanger
    - Compressor, PolynomialCompressor
    - Turbine, SteamTurbine
- Quantities and units for all parameters of connections and components
- REFPROP mixtures: dewline and bubble line temperature/pressure
- Disentangling set_attr methods of components and connections
- Alternative fluid property back-ends
- Port/implement features developed by ipu (energy mapping of industrial
  processes)