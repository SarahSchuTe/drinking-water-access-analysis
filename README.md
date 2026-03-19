# Free Drinking Water Access:
Urban Density vs. Per Capita Availability in South-West Germany

## Overview
This project analyses the availability of free drinking water in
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

1. Environment Setup
2. Data Acquisition  
3. Data Quality Assessment  
4. Data Preparation
   4.1 Data Cleaning
   4.2 Data Trasnformation
5. Feature Engineering  
6. Exploratory Data Analysis and Visualisation
7. Results and Conclusion 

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


