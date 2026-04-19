# Air Quality and Wildfire Analysis

## About This Project

This project was developed as an assignment for a Master's degree program in Artificial Intelligence.

## Overview

This analysis investigates the relationship between wildfire activity and air quality in the United States. Using historical datasets spanning multiple decades, the project performs exploratory analysis on wildfire patterns and air quality metrics, then examines correlations between these two environmental phenomena.

The primary objective is to understand whether wildfire activity influences atmospheric pollution levels, measured through the Air Quality Index (AQI).

## Datasets

1. [**US Wildfires (1992-2015)**](https://www.kaggle.com/datasets/rtatman/188-million-us-wildfires)
   - SQLite database containing approximately 1.88 million wildfire records
   - Compiled from federal, state, and local reporting systems
   - Includes location, size, cause, discovery date, and containment date

2. [**Air Quality Index (1980-2022)**](https://www.kaggle.com/datasets/adampq/air-quality-index-by-state-1980-2022)
   - State-level annual air quality data for the United States
   - Includes AQI metrics, unhealthy air days, and dominant pollutants
   - Based on data from reporting counties within each state

## Key Analysis Components

- Wildfire count and burned area by state and year
- Wildfire size distribution and seasonal patterns
- Causes of wildfires and their relationship to fire size
- Geographic visualization of wildfire activity via heatmaps
- Correlation analysis between burned area and air quality metrics
- Regional comparison of top wildfire-prone states

## Main Findings

- Western United States shows concentrated wildfire activity, with Alaska and California as leading regions
- Large wildfires (size classes F-G) are predominantly caused by lightning
- Strong seasonality observed: peak fire activity occurs in late spring through summer
- Positive correlations found between wildfire activity and unhealthy air days in several states
- Montana and Washington demonstrate the strongest correlations between fire activity and poor air quality

## Technologies Used

- Python 3
- Pandas for data manipulation
- SQLite for database queries (one query just to use the information I needed)
- Matplotlib and Seaborn for visualizations
- Folium for interactive maps

**Important**: both datasets must be located at the "datasets" directory in the root folder.