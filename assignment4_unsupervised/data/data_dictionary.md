# Data Dictionary & Agronomic Research Context

## 📌 Assignment 5: Unsupervised Learning (Clustering & Manifold Learning)
- **Course:** MAIN 622 — AI for Predictive Analytics (Touro GST)
- **Author:** Samman Bhetwal
- **Academic Focus:** TV-L E13 PhD Track (Precision Agriculture AI, Crop Quality Grading & Edge ML Systems)
- **Dataset:** **Dry Bean Dataset** (Official UCI Machine Learning Repository — ID: 602)
- **Permanent UCI Link:** [https://archive.ics.uci.edu/dataset/602/dry+bean+dataset](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset)
- **Primary Citation:** Koklu, M. and Ozkan, I.A. (2020), *"Multiclass Classification of Dry Beans Using Computer Vision and Machine Learning Techniques."* **Computers and Electronics in Agriculture**, 174, 105507. [DOI: 10.1016/j.compag.2020.105507](https://doi.org/10.1016/j.compag.2020.105507)
- **Raw File:** `data/raw/dry_beans.csv`
- **Total Records:** **13,611 observations**
- **Feature Space:** **16 continuous physical/geometric dimensions** (+ 1 dropped ground-truth variety label)

---

## 🔬 Feature Specifications & Geometric Dimensions

A computer-vision imaging system was used to capture high-resolution images of 7 registered cultivars of dry beans (*Phaseolus vulgaris L.*). A total of 16 morphological and shape-form features were extracted:

| Feature Name | Type | Physical / Mathematical Definition | Agronomic & Computer Vision Role |
| :--- | :--- | :--- | :--- |
| **`Area`** | Integer | Pixel count within the seed boundary ($A$) | Absolute seed volume / biomass proxy. |
| **`Perimeter`** | Continuous | Circumference length of seed border ($P$) | Boundary length; sensitive to surface irregularities. |
| **`MajorAxisLength`** | Continuous | Longest primary diameter through centroid ($L$) | Longitudinal length of bean seed. |
| **`MinorAxisLength`** | Continuous | Longest perpendicular axis to major diameter ($l$) | Transverse width of bean seed. |
| **`AspectRation`** | Continuous | Axis ratio $K = L / l$ | Elongation metric (distinguishes oblong vs. spherical beans). |
| **`Eccentricity`** | Continuous | Focal distance / major axis of equivalent ellipse: $\sqrt{1 - (l/L)^2}$ | Deviation from circularity ($0 = \text{circle}$, approaching $1 = \text{line}$). |
| **`ConvexArea`** | Integer | Pixel count of smallest convex hull containing seed ($C$) | Baseline area without boundary concavities. |
| **`EquivDiameter`** | Continuous | Diameter of circle with equivalent area: $Ed = \sqrt{4A / \pi}$ | Invariant size descriptor. |
| **`Extent`** | Continuous | Bounding box fill factor: $A / A_{\text{bbox}}$ | Rectangular bounding compactness. |
| **`Solidity`** | Continuous | Convex density / convexity: $S = A / C$ | Measures surface smoothness (dented/damaged seeds show lower solidity). |
| **`roundness`** | Continuous | Circularity metric: $R = (4\pi A) / P^2$ | Perimeter efficiency (perfect circle = 1.0). |
| **`Compactness`** | Continuous | Normalized dimensional roundness: $CO = Ed / L$ | Overall structural density. |
| **`ShapeFactor1`** | Continuous | Form factor: $SF_1 = L / A$ | Dimensional scale invariant descriptor 1. |
| **`ShapeFactor2`** | Continuous | Form factor: $SF_2 = l / A$ | Dimensional scale invariant descriptor 2. |
| **`ShapeFactor3`** | Continuous | $SF_3 = A / (\frac{L}{2} \cdot \frac{l}{2} \cdot \pi)$ | Elliptical fill ratio. |
| **`ShapeFactor4`** | Continuous | $SF_4 = A / (\frac{L}{2} \cdot \frac{L}{2} \cdot \pi)$ | Circular major axis ratio. |
| **`Class`** | Categorical | Registered Bean Cultivar (7 Classes) | **Target to Drop**: `SEKER` (2,027), `BARBUNYA` (1,322), `BOMBAY` (522), `CALI` (1,630), `HOROZ` (1,928), `SIRA` (2,636), `DERMASON` (3,546). Retained strictly for post-hoc external validation (Adjusted Rand Index). |

---

## ⚖️ Unsupervised Policy & Scaffolding
1. **True Unsupervised Execution**: The `Class` column is removed prior to clustering so algorithms discover subgroups purely from high-dimensional morphological topology.
2. **Feature Standardization**: Features range from small fractional shape factors ($SF_1 \approx 0.007$) to massive pixel counts ($\text{Area} > 100,000$). Strict `StandardScaler()` standardization ($z = \frac{x - \mu}{\sigma}$) is mandatory to ensure Euclidean distance metrics in $t\text{-SNE}$, $K$-Means, and $\text{DBSCAN}$ are not completely dominated by `Area` and `ConvexArea`.
3. **Outlier Hypothesis**: Deformed, shriveled, broken, or diseased seeds deviate from standard cultivar density distributions and will be isolated by $\text{DBSCAN}$ as noise (`label = -1`).
