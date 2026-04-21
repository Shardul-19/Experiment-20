# Experiment-20\\

Experiment-19 & 20
COVID-19 Data Analysis
Student: Shardul Rasal
Roll No: 25070123155

AIM
To perform exploratory data analysis on a real-world COVID-19 dataset using Pandas and Plotly, including data cleaning, feature engineering, country-wise and India state-wise analysis, and visualization on world maps.

 Theory
Function / ConceptDescriptionpd.read_csv()Loads a CSV file into a Pandas DataFramedata.head()Displays the first 5 rows of the DataFramedata.info()Shows column names, data types, and null countsdata.drop()Removes specified columns from the DataFrameastype('datetime64[ns]')Converts a column to datetime formatastype('int64')Converts a column to integer data typedata['col'].max()Returns the maximum value in a columndata['col'].min()Returns the minimum value in a columnActive CasesDerived feature: Confirmed - Recovered - Deathsdf[df['col'] == value]Filters rows based on a conditiongroupby()Groups data by a column for aggregation.sum()Aggregates grouped data by summing values.reset_index()Resets the index after a groupby operationsort_values()Sorts DataFrame by a specified columnvalue_counts()Counts occurrences of each unique valuenunique()Returns count of unique values in a columnunique()Returns array of all unique values in a columnfillna()Fills missing/null values with a specified valueiloc[]Selects rows by integer positionpx.choropleth()Creates an interactive world choropleth map using Plotlylocationmode="country names"Maps data using country name stringscolor_continuous_scaleSets the color gradient for the maprange_colorDefines min/max range for the color scaleSettingWithCopyWarningPandas warning when modifying a slice of a DataFrame

 Concepts Covered
1. Data Cleaning

Dropped irrelevant columns: SNo, Last Update
Converted date strings to datetime64 format
Filled missing Province/State values with "Unknown"

2. Feature Engineering
Derived a new column for active cases:
pythondata['Active'] = data['Confirmed'] - data['Recovered'] - data['Deaths']
3. Latest Date Filtering
pythonlatest_data = data[data['ObservationDate'] == data['ObservationDate'].max()]
4. Country-wise Aggregation
pythoncountries = latest_data.groupby("Country/Region")[["Confirmed","Deaths","Recovered","Active"]].sum().reset_index()
5. World Map Visualization
pythonpx.choropleth(countries, locations="Country/Region",
              locationmode="country names",
              color="Confirmed",
              color_continuous_scale="reds",
              range_color=[0, 10000000])
6. India State-wise Analysis
pythonindia = data[data['Country/Region'] == "India"]
india_latest_data = india[india['ObservationDate'] == india['ObservationDate'].max()]
top_state = india_latest_data.groupby("Province/State")[['Confirmed','Recovered']].sum().reset_index()

 Libraries Used
pythonimport pandas as pd
import numpy as np
import plotly.express as px

Key Findings
Global (as of May 29, 2021)
MetricValueTotal Countries195Global Confirmed1,69,951,560Global Deaths35,33,619Global Recovered10,71,40,669
Top 5 Countries by Confirmed Cases
CountryConfirmedRecoveredUS3,32,51,9390 (not reported)India2,78,94,8002,54,54,320Brazil1,64,71,6001,44,96,224France57,19,8773,90,878Turkey52,35,97850,94,279
Top 5 Indian States by Confirmed Cases
StateConfirmedRecoveredMaharashtra57,13,21553,39,838Karnataka25,67,44921,89,064Kerala24,94,38522,52,505Tamil Nadu20,39,71617,06,298Uttar Pradesh16,88,15216,21,743

Visualizations
PlotTypeDescriptionWorld Map — ConfirmedChoropleth (Red)Shows confirmed cases per countryWorld Map — RecoveredChoropleth (Green)Shows recovered cases per countryTop 20 CountriesGrouped TableConfirmed vs Recovered comparisonIndia StatesGrouped TableState-wise confirmed vs recovered

 How to Run

Upload covid_19_data.csv to your Google Colab session
Open the notebook in Google Colab
Run all cells sequentially (Runtime > Run all)


 File Structure
Experiment-19-20
 ┣  covid_analysis.ipynb    # Main Colab notebook
 ┣  covid_19_data.csv       # Dataset (upload manually to Colab)
 ┗  README.md               # This file

 Notes

The US dataset does not report recovered cases (value shows 0)
Province/State has ~25% null values — filled with "Unknown" for India analysis
Active cases can sometimes be negative due to reporting inconsistencies in the source data
Dataset covers 494 unique observation dates from Jan 22, 2020 to May 29, 2021


 Conclusion
In this experiment, we performed end-to-end exploratory data analysis on a real-world COVID-19 dataset. We cleaned and preprocessed the data, engineered new features like Active cases, and performed country-wise and state-wise aggregations. Interactive choropleth maps were used to visualize the global spread of confirmed and recovered cases. India-specific analysis revealed Maharashtra as the most affected state. Overall, this experiment demonstrated how Pandas and Plotly can be effectively used for real-world data analysis and visualization.
