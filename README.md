# 📊 Software Project Delivery Performance & Sprint Behaviour Clustering

## 📌 Project Overview

This project focuses on analyzing software project delivery performance and sprint behaviour using the K-Means Clustering algorithm.

The project groups sprint records into different clusters based on sprint-related metrics such as story points, business value, team capacity, sprint velocity, planned points, actual completed points, blocked count and sprint duration.

K-Means clustering is implemented with different centroid initialization methods to understand how initialization affects the clustering results.

## 🎯 Objectives

- Analyze software sprint performance and delivery patterns.
- Group sprint records based on project-related metrics.
- Identify similarities and differences in sprint behaviour.
- Compare different K-Means centroid initialization methods.
- Understand how sprint velocity and completed points relate to project delivery performance.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 📂 Dataset Information

**Dataset:** Improved Sprint Planning Dataset

The dataset contains software project and sprint-related information.

Important attributes include:

- SprintID
- UserStoryID
- StoryPoints
- Priority
- Status
- BusinessValue
- StoryType
- DependencyCount
- RiskLevel
- TeamCapacity
- SprintVelocity
- PlannedPoints
- ActualPointsCompleted
- BlockedCount
- SprintDuration

The SprintDuration feature is derived from SprintStart and SprintEnd dates.

## 🤖 Machine Learning Algorithm

### K-Means Clustering

K-Means is an unsupervised Machine Learning algorithm used to group similar data points into clusters based on their feature values.

In this project, the sprint records are grouped into **3 clusters** based on selected sprint performance features.

### Centroid Initialization Methods

Three different initialization approaches are implemented:

1. **K-Means++ Initialization**

   Selects initial centroids strategically to improve the starting cluster positions.

2. **Random Initialization**

   Selects initial centroids randomly from the available data points.

3. **Manual Initialization**

   Uses manually selected initial centroid positions to observe the clustering behaviour.

## ⚙️ Project Workflow

1. Import the required libraries.
2. Load the sprint planning dataset.
3. Understand the dataset using basic data exploration.
4. Check and handle missing values.
5. Create the SprintDuration feature using sprint start and end dates.
6. Select relevant sprint performance features.
7. Apply feature scaling using StandardScaler.
8. Visualize the data before clustering.
9. Apply K-Means++ initialization.
10. Apply Random initialization.
11. Apply Manual initialization.
12. Identify the cluster centroids.
13. Convert scaled centroid values back to their original scale.
14. Visualize the three clusters and their centroids using scatter plots.
15. Analyze the sprint behaviour patterns across clusters.

## 📈 Visualization

Scatter plots are used to visualize the clustering results.

The visualizations include:

- Sprint Velocity vs Actual Points Completed.
- Three different clusters represented using different colours.
- Cluster centroids highlighted using separate markers.
- Comparison of K-Means++ , Random and Manual initialization methods.

## 💡 Key Learnings

- Understanding unsupervised Machine Learning.
- Implementation of K-Means clustering.
- Difference between supervised and unsupervised learning.
- Understanding centroid initialization methods.
- Importance of feature scaling in clustering.
- Visualization and interpretation of clusters.
- Analyzing software sprint performance patterns.
