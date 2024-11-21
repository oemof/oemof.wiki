## Place, Date, How to get there
* Date: **20.-22.11.2024**
* Location (in Oldenburg, Germany)
  *   Wednesday: DLR Building A, E.01 (Carl-von-Ossietzky-Str. 15, next to University Campus Wechloy); directions: by Bus (Line 306 to University) or by local train RS3/RS30 (1 km from stop Oldenburg Wechloy)
  *   Thursday: DLR Building B, Forum (Markt 5, next to the old city hall, downtown); directions: by Bus (almost any line, exit at Staustraße, Schlossplatz, or Pulverturm; 1 km from central station)
  *   Friday: Mainframe Oldenburg (Bahnhofsplatz 10, next to central station)
* As this is the anniversary meeting, the style will deviate from the standard developer meetings we typically have. It will be more like a user meeting.


## Agenda (preliminary)

Minutes are documented here: https://cloud.oemof.org/s/pT47XJdAe7peY2R

### Wednesday, 20th of November (DLR Wechloy Building)

* 12:00 arrival and registration
* 13:50 welcome, introduction to the customs of the meeting and to the agenda
* 14:00 status of oemof
* 14:30 user presentations: One-minute-pitches (aka "visually supported introductory round")
    * Daniel Niederhöfer (TH Bingen): Optimizing Energy System Models Using Monte Carlo Simulations
    * Theresa Reinhardt (Hochschule Nordhausen): Considering Black Swan events in energy system optimisation
    * Lena Rosin (Fraunhofer UMSICHT): Robust optimisation
    * Marco Schmid (Hochschule Pforzheim): Application of the Multi-Period Investment Mode in LAEND (Life Cycle Assessment based Energy Decision Support Tool) for Hydrogen Hub Development
    * Moritz Schiel (RLI): Introduction to the research project ENETRA
    * Rohith Bala Krishnan (Hochschule Nordhausen): Developing Synthetic load profiles using Markov Chain
    * Eva Schischke (Fraunhofer UMSICHT): MILP models of small districts
    * Francesco Witte: Massflow based process heat models using tespy and oemof-solph
    * Lennart Schürmann: Development of a cellularity index and application to residential districts
    * Antonella Giannitelli (Consolinno Energy GmbH): Run-time optimization with oemof-solph
* 14:45 user presentations: Two-minute-pitches for posters (aka "poster teasers")
    * Ajay Upadhaya (DLR): MTRESS
    * Alexander Hill (OFFIS): Controllability Architecture for Energy Devices
    * Alexandro Steinert (OFFIS, Uni Oldenburg): National Research Data Infrastructure for Interdisciplinary Energy System Research
    * Jan-Henrik Bruhn (OFFIS): Rolling Horizon Framework for District Energy Management Systems
    * Elif Turhan (DLR): Optimizing EV Charging Scenarios with oemof.solph
    * Philipp Rosner (TU München): REVOL-E-TION: A Flexible and Scalable oemof Toolbox to Optimally Integrate Bidirectional EV Fleets in Local Energy Systems
    * Jonas Freißmann (HS Flensburg): Open source web dashboard for the simulation, analysis and evaluation of heat pumps using TESPy and streamlit
    * Malte Fritz (HS Flensburg): Accessible optimization web dashboard for district heating systems using oemof.solph and streamlit
* 15:00 poster session (including coffee break)
* 16:00 user presentations: 10-minute-presentations
    * Alaa Alsleman (HTW Berlin): Szenario analysis in sustainable sector coupled urban districts with focus on temporal resolution - how hight must the granularity be?
    * Andreas Schuldei (Uni Lübeck): Component Optimization with Automatic Differentiation
    * Gokarna Dhungel (Hochschule Nordhausen): Application of oemof to develop decarbonization strategies for higher educational institutes
    * Johannes Kochems (DLR): Coupling POMMES and AMIRIS. Combining an oemof.solph-based multi-period investment model with an agent-based power market model.
    * Niels Lindner (Zuse Institute Berlin): Robustness and warm-starting techniques for oemof, and energy transition paths for the Berlin-Brandenburg area
    * Paula Preuß (RLI): Critical vs. non-critical demand modelling
    * Pierre-Francois Duc (RLI): Modelling of components for Water-Energy-Food nexus in OPTIMG project
    * Yovitza Romero Ramos (Uni Oldenburg): Optimization by using OEMOF in the manufacturing sector to enhance the energy and sustainability performance 
* 17:30 organisation of parallel sessions for Thursday morning, pitches for possible sessions
    * Francesco Witte (DLR): Refactoring of the oemof-solph readthedocs documentation
    * Sarah Berendes (RLI): Using tsam with oemof
    * On behalf of Antonieta Alcorta Rosales (Uni Vechta): Teaching material for oemof
    * Alexandro Steinert (OFFIS, Uni Oldenburg): Research Data Management for Energy Systems
    * (More spontaneous ideas.)
* 18:00 leaving for dinner (self-paid). We have reserved tables at [Papa Rossi](https://paparossi.de/), about 15 minutes walk from DLR building A.

### Thursday, 21st of November (Downtown, Markt 4-5)

* 08:15: a nice coffee at the Lambertiwochenmarkt for early birds (Bastwöste). The venue is located directly at the market place.  
* 09:00: recap of Wednesday
* 09:15: work in parallel user sessions (e.g. pitch follow-up,user exchange, work on common problems, tutorials)
* 12:30: lunch break (self-paid)
* 13:30: implications of user problems for the development of oemof (find possible topics/ issues/ PRs to work at on Friday)
* 14:30: Mitgliederversammlung oemof e.V. (general assembly of the oemof association)
* 15:00: coffee break
* 15:30: work in parallel user sessions (e.g. pitch follow-up,user exchange, work on common problems, tutorials)
* 16:45: selection of topics for hands-on on Friday
* 17:15: closing of the day + celebration of 10 years oemof
* 19:00: dinner (self-paid). We have reserved tables at [OLs Brauhaus](https://ols-brauerei.de/ols-brauhaus/), about 10 minutes walk from DLR building B.

### Friday, 22nd of November (Bahnhofsplatz 10)

* 09:00 Scanning of open issues + discussion
* 10:00 Hackathon: parallel development, joined code review
* 12:00 Wrap Up & Feedback session

(The space will stay open. You can stay and code or discuss until your train departs.)

## Topics collection for the parallel sessions on Thursday

| Time          | Forum                              | Oval Office | B 3-03 |
|---------------|------------------------------------|-------------|--------|
| 09:15 - 10:00 | Teaching Materials: Target Groups  |             |        |
| 10:00 - 10:45 | Teaching Materials: Formats        |             |        |
| 11:00 - 11:45 | Teaching Materials: Content        |             |        |
| 11:45 - 12:30 | Teaching Materials: Task Planning  |             |        |

More topics can/will be added during the meeting, please add a topic here, if you like to see one specifically

- Tutorials and teaching material for oemof
- Documentation
  - Modern style and design
  - Contents and structuring of the examples and tutorials (connected to first topic)
  - Example projects showcase
- Strategic development goals for the next 10 years
- How we harmonized multi-period and upfront invest
- Creating tespy models for workflow integration
- Investigating strategies to avoid energy wasting in converter loops at negative source variable_cost
- hands-on tutorial on applying tsam (time series aggregation) with oemof.tabular/oemof.solph https://github.com/srhbrnds/oemof-tsam-tutorial-2024


