# Cal Transportation Team — Learning Materials

![Cal Transportation Team Logo](https://transpo.studentorg.berkeley.edu/img/logo-white.png)

Welcome! This repository contains the learning materials prepared for the Cal Transportation Team at UC Berkeley. The materials are organized as a set of Python-based modules that teach data analysis, traffic data techniques, and simulation fundamentals used in transportation research and operations.

All modules use Python and are designed for learners with basic programming familiarity. Each module includes notebooks, exercises, example datasets, and suggested readings.

## Modules

1. Python & Data Analytics — basics
2. Real-World Data Analysis
3. Traffic Simulation

Below is a short description of each module and what you'll learn.

### 1) Python & Data Analytics (basic)

Purpose: Get everyone to a common baseline in Python and core data analysis libraries.

Contents and topics:

- Python fundamentals (variables, control flow, functions)
- Working with Jupyter notebooks
- Data manipulation with pandas (DataFrame operations, joins, groupby)
- Numerical work with NumPy
- Basic plotting and visualization (Matplotlib / Seaborn)
- Intro to exploratory data analysis (EDA) and data cleaning

Outcomes: You should be comfortable loading CSVs, inspecting and cleaning data, summarizing results, and making publication-quality plots.

### 2) Real-World Data Analysis

Purpose: Learn how to perform real-world data analytics by combining and analyzing Crash, Census, and Traffic datasets commonly used in transportation research and planning.

Contents and topics:

- Working with Crash datasets (CR3/PRISM formats, police reports, crash coding) and injury/severity analysis
- Integrating Census and demographic data for exposure and equity analyses (tract/zone joins, aggregation)
- Traffic data sources (loop detectors, sensors, probe/GPS data, GTFS) and how they complement crash and census data
- Spatial joins and geospatial processing with GeoPandas / Shapely (mapping crashes to road links, census tracts)
- Data cleaning and harmonization across sources (timestamps, coordinate systems, missing fields)
- Merging datasets to create exposure-adjusted metrics (e.g., crashes per VMT or per capita)
- Simple statistical analyses, basic regression for crash rate modeling, and descriptive equity checks
- Visualizing combined datasets (choropleths, crash heatmaps, time-of-day overlays)

Outcomes: You will be able to ingest crash, census, and traffic data; join and harmonize them spatially and temporally; compute exposure-aware safety metrics; and produce visualizations and basic analyses suitable for policy or project-level decision-making.

### 3) Simulation

Purpose: Introduce traffic simulation concepts and hands-on simulation using Python tools.

Contents and topics:

- Simulation fundamentals (discrete event, microsimulation vs macrosimulation)
- Building simple traffic models with Python (SimPy or lightweight custom simulators)
- Integrating data into simulations (using measured demand or synthetic demand)
- Optional: intro to SUMO (open-source traffic simulator) and exporting/importing data
- Running experiments and measuring performance metrics

Outcomes: You will be able to prototype a simple simulator, run scenarios, and interpret simulation outputs to evaluate changes in network or signal control.

## Getting started

Prerequisites:

- Python 3.8+ (3.10 recommended)
- pip and virtualenv (or conda)

Create an environment and install dependencies (example):

```bash
# from the repository root
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
# install project-wide deps if a requirements file is added
pip install -r requirements.txt  # optional, per-module requirements may vary
```

Open the notebooks with JupyterLab or Jupyter Notebook:

```bash
jupyter lab  # or `jupyter notebook`
```

If a module requires additional tools (for example SUMO for advanced simulation), the specific installation steps will be listed in that module's `README.md`.

## Contributing

Contributions are welcome. Please follow these basic guidelines:

- Add new content inside a new folder for the module or update the appropriate module folder.
- Provide small, focused pull requests with notebooks and a short description of changes.
- Include any new Python dependencies in a `requirements.txt` inside the module folder.

## License

Content is provided for educational use by the Cal Transportation Team. Add or modify a license as appropriate for your group.
