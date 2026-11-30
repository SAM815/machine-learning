# Technical Report: Unsupervised Learning & Manifold Analysis
**Course:** MAIN 622 — AI for Predictive Analytics (Assignment 5)  
**Author:** Samman Bhetwal  
**Institution:** Touro University Graduate School of Technology (Touro GST)  
**Dataset:** UCI Dry Bean Dataset (ID: 602) — 13,611 records, 16 physical geometric features  

---

## 1. Executive Summary & Objective
The goal of this project was to explore and group a large collection of agricultural crop measurements (**13,611 dry bean specimens**) without using any human labels or categories. 

By applying unsupervised machine learning algorithms, we answered two core questions:
1. Can the computer discover natural subgroups in 16-dimensional physical measurements on its own?
2. How do **centroid-based clustering ($K$-Means)** and **density-based clustering ($\text{DBSCAN}$)** differ in how they discover groups and handle abnormal outliers?

---

## 2. Step-by-Step Methodology

### Step A: Data Preparation & Leveling the Playing Field
* Each bean had 16 physical measurements extracted by computer-vision cameras (Area, Perimeter, Length, Width, Roundness, Compactness, and Shape Factors).
* **Removing the Answers**: We removed the cultivar label column (`Class`) so the algorithms had to group the beans purely based on physical shape.
* **Standardization**: Some features (like `Area`) were in tens of thousands of pixels, while others (like `ShapeFactor1`) were tiny decimals ($0.007$). Without scaling, `Area` would dominate everything. We used `StandardScaler` so every physical trait had equal influence.

### Step B: Dimensionality Reduction via $t$-SNE (Creating the 2D Map)
* Humans cannot visualize 16 dimensions at once. We used **$t$-Distributed Stochastic Neighbor Embedding ($t$-SNE)** to compress the 16 measurements into a 2D map $(x, y)$.
* **What $t$-SNE Revealed**: 
  - An **isolated island** at the top, completely detached from the rest of the data.
  - A large **continuous continent** with dense lobes connected by narrow bridges.
  - Scattered **lone points** floating in the empty gaps.

---

## 3. Algorithm 1: $K$-Means Clustering (The Centroid Approach)

* **How It Works**: $K$-Means picks a chosen number of center points (centroids) and assigns every bean to whichever center point is closest.
* **Finding the Best Number of Clusters ($k$)**:
  - We tested $k = 2, 3, 4, 5$.
  - The **Elbow Method** showed a sharp bend at $k = 3$.
  - The **Silhouette Coefficient** reached its highest peak ($0.4045$) at **$k = 3$**.
* **What $K$-Means Did**:
  - It assigned the isolated top island to **Cluster 1**.
  - It sliced the large central continent straight down the middle into **Cluster 0** (left half) and **Cluster 2** (right half).

---

## 4. Algorithm 2: $\text{DBSCAN}$ Clustering (The Density Approach)

* **How It Works**: $\text{DBSCAN}$ does not require us to choose the number of clusters in advance. Instead, it looks for crowded areas (densely packed points) and connects them like islands in an ocean. If a point is sitting in an empty, sparse area, $\text{DBSCAN}$ labels it as **Noise/Outlier (`-1`)**.
* **Parameter Tuning**:
  - Using a $k$-distance graph, we tuned the radius ($\varepsilon = 1.6$) and density threshold ($\text{min\_samples} = 30$).
* **What $\text{DBSCAN}$ Did**:
  - It identified the detached top island as **Cluster 1**.
  - It recognized that the entire main continent is connected without empty gaps, keeping it intact as **Cluster 0**.
  - It flagged **308 beans (2.26%)** as **Noise/Outliers**.

---

## 5. What Was Witnessed: Side-by-Side Comparison

| Comparison Point | $K$-Means Clustering ($k=3$) | $\text{DBSCAN}$ Clustering ($\varepsilon=1.6, MinPts=30$) |
| :--- | :--- | :--- |
| **Number of Groups Found** | Exactly 3 (because we forced it to choose 3). | Automatically discovered 2 dense groups + 1 outlier group. |
| **Handling the Main Continent** | **Slices it with a straight line.** It cuts through continuous data with an artificial geometric boundary. | **Leaves it whole.** It respects that the beans form a continuous gradient of shapes and sizes. |
| **Handling Outliers** | **Forces every outlier into a cluster.** Even extreme or damaged beans are shoved into the nearest centroid, pulling the center off-target. | **Isolates outliers cleanly.** Flags 308 abnormal points as noise (marked with red 'x's) without contaminating the main groups. |
| **Best Used For** | Splitting data into a predetermined number of operational sorting bins. | Finding natural shapes and flagging defective, broken, or abnormal items. |

---

## 6. Real-World Practical Meaning

In real-world agricultural engineering and automated crop grading:
1. **Quality Control & Defect Detection ($\text{DBSCAN}$)**:
   The 308 noise points identified by $\text{DBSCAN}$ represent broken, diseased, misshapen, or foreign seeds. In a sorting facility, an air jet can blow these 308 items off the conveyor belt first.
2. **Batch Sorting & Packaging ($K$-Means)**:
   Once defective items are removed, $K$-Means divides the remaining sound beans into 3 commercial size grades (e.g., small round, medium oval, large heavy) for automated packaging.
3. **Precision Farming Analogy**:
   Similarly, across a farm field, $K$-Means divides soil into discrete fertilizer zones, while $\text{DBSCAN}$ identifies localized waterlogged patches or broken sensors.
