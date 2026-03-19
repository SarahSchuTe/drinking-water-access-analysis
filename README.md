# Free Drinking Water Access:
Urban Density vs. Per Capita Availability in South-West Germany

## Overview
This project analyses the availability of free drinking water in the
Metropolregion Rhein-Neckar. It explores spatial distribution, accessibility,
and the types of providers offering free drinking water.

The goal is to understand whether free drinking water is primarily an urban
phenomenon and how availability differs between large and smaller municipalities.

---

## Key Questions
- How available is free drinking water in South-West Germany?
- Is free drinking water primarily an urban phenomenon?
- Which types of providers offer free drinking water?
- How does availability differ when adjusted for population?

---

## Dataset
The dataset is based on publicly available data from **Refill Germany**,
a community-driven platform where businesses and individuals register
locations offering free drinking water.

---

## Methodology
The analysis follows a typical data engineering workflow:

1. Data acquisition  
2. Data quality assessment  
3. Data cleaning and transformation  
4. Feature engineering  
5. Exploratory data analysis and visualisation  

Key engineered features include:
- City size classification  
- Accessibility (always open vs. limited)  
- Provider type (commercial, social, public, sustainable)  
- Population per municipality  

---

## Key Findings

- Drinking water stations are concentrated in urban areas, especially in city centres.
- Smaller municipalities often show **higher availability per capita**.
- There is a trade-off between:
  - **density** (more stations in cities)
  - **accessibility per person** (higher in smaller municipalities)
- Provider types differ:
  - Smaller municipalities: more **commercial and social providers**
  - Larger cities: more **public and sustainable providers**
- Accessibility differs:
  - Urban stations → often tied to opening hours  
  - Green areas → more often always accessible  

---

## Technologies Used
- Python
- pandas
- matplotlib / seaborn
- geopandas / contextily (for mapping)


