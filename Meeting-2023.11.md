# Place, Date, How to get there

- Place: Fraunhofer UMSICHT, Osterfelder Straße 3, 46047 Oberhausen; Co-working Space in Building A
- Date: 22.-24.11.2023

To register, you can write an email to [meetings@oemof.org](mailto:meetings@oemof.org). Please tell your name and (if applicable) your institution, your nationality, your GitHub user name, and if you want to present something.

- *Note that meals are self-paid as there is no conference fee*

# Documentation

The Etherpad for this meeting is available under this link: https://yopad.eu/p/oemof-dev-meeting-11_2023-365days
Unfortunately, it will be deleted after 365 days of inactivity.

# Agenda

(The current agenda lists a lot of "tutored hackathlon", just meaning that we will have hands-on sessions where we can help each other.)

## Wednesday, 22nd of November

* **13:00** Welcome
* **14:00** Build and test systems (of the oemof packages)
* **15:00** Tutored hackathon
* **17:00** Issue auction
* **18:00** Leaving for dinner (self-paid)

## Thursday, 23rd of November

* **09:00** Recap of Wednesday, Group picture
* **09:30** Tutored hackathlon pt. 2
* **12:00** Lunch break (self-paid)
* **13:00** Tutored hackathon pt. 2 (cont.)
* **16:00** Status of the packages
* **18:00** Leaving for dinner (self-paid)

## Friday, 24th of November

* **09:00** Recap of Thursday
* **09:30** Tutored hackathon pt. 3
* **11:30** Summary and lessons learned

# Suggested topics

## Package report

Please write your name in the paranthesis if you can prepare and share a short report

- solph (?)
- network (@p-snft)
- DHNx (?)
- thermal (?)
- tabular (@nailend)
- demandlib (?)
- feedinlib (?)
- windpowerlib (?)
- TESPy (@fwitte)
- marketlib (?)


## Suggested topics for deeper discussion

- Harmonising packages
  - Upgrade/update all build and test systems of the oemof packages (e.g. pyproject.toml)?
     - https://ianhopkinson.org.uk/2022/02/understanding-setup-py-setup-cfg-and-pyproject-toml-in-python/
     - https://venthur.de/2021-06-26-python-packaging.html
     - https://github.com/carlosperate/awesome-pyproject
  - Explicit kwargs instead of `(*args, **kwargs)` fetch-alls
  - Version 1.0 (According to https://semver.org/, we should be beyond 1.0 for many packages.)
  - Align documentation layout/style of all oemof packages
- Solph
  - Advancement of the multi-period feature, e.g. [discounting](https://github.com/oemof/oemof-solph/pull/993)
  - Working with aggregated time-series, e.g. [using TSAM](https://github.com/oemof/oemof-solph/pull/980)
  - ["nominal_value"](https://github.com/oemof/oemof-solph/issues/991)
  - Inconsistencies in minimum uptime/ downtime (time steps are counted, disregarding their length)
  - implementation of [facade classes](https://github.com/oemof/oemof-solph/issues/594)
  - refactor/merge duplicated [investment functions](https://github.com/oemof/oemof-solph/issues/958)
  - Robust Optimization (@leroum)
  - Improved results processing (i.e. allow access using Nodes and their labels)
  - Simplification and refactoring:
     1) multi-period model with just one period
     2) no investment is fixed investment
     3) Cellular models using tuples
- oemof.network
  - Implementation of [custom_attributes](https://github.com/oemof/oemof-network/issues/22) and possible explicit arguments [cell_list](https://github.com/oemof/oemof-network/pull/18), [position](https://github.com/oemof/oemof-network/pull/19)
  - Remove possiby unused code ([sub-classes to Node](https://github.com/oemof/oemof-network/issues/29), [Blinker](https://github.com/oemof/oemof-network/pull/27))
- Code "duplication" &rarr; Can we encapsulate more overarching functionality?
- Code Review of thermal 5RC building model with side question &rarr; What is the right place for this addon (solph, thermal..) (@Maxhi77)
- Website (replace pages by posts with tags or categories?)
- oemof.tabular
  - how to add specific additional constraints within a facade
  - refactor reading.py? (less list comprehension?)
  - when to have a major or minor release?
  - split facades into separate "facades" repo? (similar to "facades" in solph)
- Video tutorials for the most relevant examples for beginners (e.g. [here](https://www.youtube.com/watch?v=whKClwI7Kvk), it is pretty basic, or [this](https://www.youtube.com/watch?v=tQTspUZ-lVo))

## Suggested topics for hackathon

- oemof.solph docs &rarr; bug fixing, checking equations / rendering, prettyfying
- oemof.solph tests &rarr; clean up & re-structuring


# Participants
- Lennart Schürmann, Fraunhofer UMSICHT (@lensum)
- Patrik Schönfeldt, DLR (@p-snft)
- Maximilian Hillen, DLR (@Maxhi77)
- Johannes Kochems, DLR (@jokochems); remote only
- Antonella Giannitelli, Consolinno Energy (@AntonellaConsolinno)
- Michel Braun, (@Siebenfurcht)
- Abhay Bajaj, Hochschule Nordhausen
- Julian Endres, RLI (@nailend)
- Hendrik Huyskens, RLI (@henhuy); remote if possible
- Lena Rosin, Fraunhofer UMSICHT (@leroum)
- Pierre Krisam, Fraunhofer UMSICHT (@krpium)
- Mohamed Eldakadosi, Fraunhofer UMSICHT (@eldmum)
- Eva Schischke, Fraunhofer UMSICHT (@esske)
- Francesco Witte, DLR (@fwitte); remote and Thursday after 5pm only
- Matteo Catania, Politecnico di Milano; remote only
- Stephan Günther, Uni Bremen (@gnn)
- Daniel Niederhöfer, FH Münster (@Danielnied)