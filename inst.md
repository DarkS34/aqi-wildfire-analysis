## Exploratory and Correlational Analysis: Wildfires vs. Air Quality

### Phase 1: Separate Exploratory Analysis

#### Dataset 1: Wildfires

**Descriptive Statistics:**

* Total number of fires by state and year.
* Total burned area (`FIRE_SIZE`) by state and year.
* Mean and standard deviation of fire size by state.
* Distribution of causes (`STAT_CAUSE_DESCR`).

**Visualizations:**

* Line chart: annual burned area by state.
* Heatmap: states vs. years showing burned area.
* Histogram or KDE plot of fire sizes.
* Boxplot of fire sizes by state.

---

#### Dataset 2: Air Quality (AQI)

**Descriptive Statistics:**

* Annual average AQI by state.
* Number of days with AQI “Unhealthy” or worse by year and state.
* Standard deviation of AQI by state and year.

**Visualizations:**

* Line chart: average AQI over time by state.
* Boxplot of AQI by state.
* Choropleth map of mean AQI by state (with `plotly` or `geopandas`).
* Histogram of “Unhealthy” days by state.

---

### Phase 2: Combined Analysis

#### Aggregation and Alignment

* Aggregate both datasets by **state** and **year**.
* Use `merge()` on the `state` and `year` columns.

---

#### Correlation and Modeling

**Metrics and Models:**

* Pearson correlation: burned area vs. average AQI.
* Spearman correlation for non-linear relationships.
* Simple linear regression: `AQI ~ burned_area`.
* Multiple regression if additional variables are included (e.g., number of unhealthy days).

**Joint Visualizations:**

* Scatter plot: burned area vs. AQI.
* Dual-axis line plot: AQI and burned area by state and year.
* Year-by-year animated map of AQI and burned area (with `plotly`).

**Patterns to Identify:**

* Years with extreme wildfires coincide with high AQI.
* States where air quality is more sensitive to wildfire activity.
* Most impacted regions (e.g., the western U.S.).

---

### Recommended Tools (Python)

* `pandas`: data manipulation.
* `matplotlib`, `seaborn`: static visualizations.
* `plotly`: interactive visualizations and maps.
* `geopandas`: geographic maps by state/county.
* `scipy.stats`: correlations.
* `statsmodels`, `sklearn`: regression models.
