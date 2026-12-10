Road Accident Hotspot Detection Using DBSCAN Clustering

Project Overview

Road accidents are a major concern in India. Identifying accident-prone locations can help us understand geographical accident patterns and support better road safety planning.

This project uses **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**, an unsupervised machine learning algorithm, to identify geographical clusters of road accidents across different Indian cities.

By analysing accident latitude and longitude coordinates, the project groups nearby accident locations into clusters and identifies isolated locations as noise points.

Objectives

- Analyse road accident data from different Indian cities.
- Identify geographical accident hotspots using DBSCAN.
- Determine a suitable epsilon (eps) value using a K-distance graph.
- Visualise accident clusters using different colours.
- Identify noise points and isolated accident locations.
- Analyse accident patterns using risk scores and casualty information.

Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- DBSCAN Clustering

Dataset Information

The project uses a road accident dataset containing **20,000 records** and 24 columns.

The dataset includes information such as:

- Accident ID
- City and State
- Latitude and Longitude
- Date and Time
- Road Type
- Weather Conditions
- Traffic Density
- Accident Cause
- Accident Severity
- Vehicles Involved
- Casualties
- Risk Score

Cities Covered

- Mumbai
- Pune
- Chennai
- Bangalore
- Hyderabad
- Delhi
- Kolkata
- Chandigarh

Methodology

The project follows these steps:

1. Import the necessary Python libraries.
2. Load the road accident dataset.
3. Perform data inspection and preprocessing.
4. Select geographical features (Latitude and Longitude).
5. Apply feature scaling.
6. Generate a K-distance graph to estimate the optimal eps value.
7. Apply the DBSCAN clustering algorithm.
8. Identify accident clusters and noise points.
9. Analyse accident clusters using risk scores and casualties.
10. Visualise the final clustering results.

DBSCAN Model Parameters

The project uses the following DBSCAN parameters:

| Parameter | Value |
|---|---|
| Algorithm | DBSCAN |
| Epsilon (eps) | 0.003 |
| Minimum Samples | 5 |
| Features | Latitude and Longitude |

The epsilon value is selected based on the K-distance graph and the scaled geographical features.

Expected Results

The project aims to:

- Identify groups of geographically close accident locations.
- Detect isolated accident points as noise.
- Display geographical accident patterns through visualisations.
- Compare accident clusters using accident counts, average risk scores and casualties.

Visualisation

The project includes visualisations such as:

- K-distance graph for selecting eps.
- DBSCAN clustering results.
- Geographical scatter plot of accident locations.
- Cluster-wise accident analysis.

Conclusion

This project demonstrates how unsupervised machine learning can be used to analyse geographical road accident patterns.

By applying DBSCAN clustering, nearby accident locations can be grouped into geographical clusters, while isolated points can be identified as noise.

The results provide a useful way to explore accident-prone areas and understand road accident distributions across Indian cities.

Note: This project is developed for educational and analytical purposes. DBSCAN clusters represent geographical density patterns and do not independently establish the actual safety level of a road or location.
