# Swapnil Ray

Petroleum and mining engineering graduate. I build open, reproducible tools that use satellite and global data to study
**landslides**, the **environmental footprint of mining** and **arsenic-safe groundwater**. The projects below run in the
browser, so you can try them without installing anything.

---

## SlopeWatch: landslide early warning

**The question:** how likely is a rain-triggered landslide at this place this week, and why?

[![SlopeWatch showing the landslide risk for Darjeeling, India](images/slopewatch.jpg)](https://swapnil11801.github.io/landslide-early-warning/)

- **What it does:** click any point on Earth. SlopeWatch combines the steepness of the ground (from global elevation
  data) with the past 40 days of rain and the 7-day forecast, gives a 0–100 risk index for each day, and shows which
  factors pushed the risk up or down. A soil-mechanics panel computes the slope's factor of safety.
- **How well it works:** trained on 1,085 recorded landslides from 72 countries. Tested on regions it never saw, it
  ranks a landslide case above a non-landslide case 73% of the time (ROC-AUC 0.73), ahead of a widely used rainfall
  threshold (0.68). It was also hindcast on three recent disasters it was never trained on: Wayanad (India, 2024),
  Petrópolis (Brazil, 2022) and Atami (Japan, 2021).

**[Try it](https://swapnil11801.github.io/landslide-early-warning/)** ·
[research note](https://swapnil11801.github.io/landslide-early-warning/research.html) ·
[user manual](https://github.com/Swapnil11801/landslide-early-warning/blob/main/docs/USER_MANUAL.md) ·
[code](https://github.com/Swapnil11801/landslide-early-warning)

---

## GeoMine Analytics: is the mine causing it?

**The question:** is the vegetation around a mine disappearing because of the mine, or because the whole region is
changing?

[![GeoMine showing vegetation loss at the Hambach mine, Germany, from 1990 to 2024](images/geomine.jpg)](https://swapnil11801.github.io/geomine-analytics/)

- **What it does:** measures 35 years of vegetation change (Landsat satellites, 1990–2024) inside a mine's boundary and
  compares it with a ring of land around the mine and with about 20 "placebo" sites nearby where there is no mine.
- **What it found:** at all three mines studied (Hambach, Germany; Maddhapara, Bangladesh; Bingham Canyon, USA) the
  vegetation declined more than at any placebo site. But 63% of the mine-free placebo sites also showed a
  "statistically significant" trend, so the standard trend test used in many studies would flag change where there is
  no mine. Comparing with placebos avoids that mistake.

**[Try it](https://swapnil11801.github.io/geomine-analytics/)** ·
[research paper](https://github.com/Swapnil11801/geomine-analytics/blob/main/RESEARCH.md) ·
[user manual](https://github.com/Swapnil11801/geomine-analytics/blob/main/docs/USER_MANUAL.md) ·
[code](https://github.com/Swapnil11801/geomine-analytics)

---

## BoreCheck: can electrical soundings find arsenic-safe sand?

**The question:** in Matlab, Bangladesh, where shallow groundwater contains arsenic, can electrical tests at the surface
show where the safer brown sand lies?

[![BoreCheck comparing an electrical sounding with a drill hole in Matlab, Bangladesh](images/borecheck.jpg)](https://swapnil11801.github.io/borecheck/)

- **What it does:** re-analyses the data from my undergraduate thesis. It turns 22 electrical soundings into underground
  layers, shows how uncertain they are, and tests them against five drill holes.
- **What it found:** on their own, the soundings could not tell sand from clay (score 0.47, where 0.5 is a coin toss),
  and most lose precision above the depth of the brown sand. It also corrects my thesis: the "recurring frequencies"
  reported there came from the number of readings, not from the ground.

**[Try it](https://swapnil11801.github.io/borecheck/)** ·
[research note](https://github.com/Swapnil11801/borecheck/blob/main/RESEARCH.md) ·
[user manual](https://github.com/Swapnil11801/borecheck/blob/main/docs/USER_MANUAL.md) ·
[code](https://github.com/Swapnil11801/borecheck)

---

## ClayShield: does clay protect safer wells from arsenic?

**The question:** in Matlab, the deeper brown sand is usually safer than the shallow grey sand. Does the clay between them
keep the arsenic out, and what happens as people pump more?

[![ClayShield showing one simulated underground around a drill hole in Matlab, Bangladesh](images/clayshield.jpg)](https://swapnil11801.github.io/clayshield/)

- **What it does:** simulates 3,000 undergrounds that match five drill holes, keeps the 1,173 that fit the local water
  budget, and runs groundwater through each one.
- **What it found:** the clay beds do not line up between drill holes. With gaps in the clay, shallow water reaches a
  hand-pump well within 50 years in 67% of cases, against 11% if the clay were unbroken. The sand holds arsenic back, so
  the arsenic limit is passed in only 2%. Irrigation pumping from the same sand would raise the 100-year chance from 7% to 32%.
  This is a model, not a safety check for a real well.

**[Try it](https://swapnil11801.github.io/clayshield/)** ·
[research note](https://github.com/Swapnil11801/clayshield/blob/main/RESEARCH.md) ·
[user manual](https://github.com/Swapnil11801/clayshield/blob/main/docs/USER_MANUAL.md) ·
[code](https://github.com/Swapnil11801/clayshield)

---

### Skills

**Methods:** remote sensing (Landsat, Sentinel-2, Sentinel-5P, Dynamic World) · machine learning with spatial cross-validation ·
slope stability and reliability analysis · Bayesian inversion of geophysical data · groundwater flow modelling · non-parametric trend statistics · reproducible pipelines with automated tests

**Tools:** Python (pandas, scikit-learn, Google Earth Engine, FastAPI) · JavaScript and TypeScript (React, Leaflet,
MapLibre) · Git and GitHub Actions

All projects are independent and open source. Every number in them is regenerated by the code, and each write-up
states its limitations.
