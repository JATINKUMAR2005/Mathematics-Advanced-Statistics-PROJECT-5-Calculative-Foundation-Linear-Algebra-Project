# 📐 Calculative Foundation — Linear Algebra Project

<p align="center">
  <img src="https://img.shields.io/badge/Institution-Red%20%26%20White%20Skill%20Education-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Duration-6%20Hours-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Type-Theory%20%2B%20Practical-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Python-3.10%2B-yellow?style=for-the-badge&logo=python"/>
</p>

---

## 🎯 Objective

This project involves **analyzing and transforming a student performance dataset** using core **Linear Algebra** concepts. It bridges mathematical theory with practical implementation in Python, covering topics widely used in **Data Science, AI/ML, and Engineering**.

> You are tasked with applying **vectors, matrices, decompositions, and dimensionality reduction techniques** to derive meaningful insights from real-world-style data.

---

## 📁 Project Structure

```
Calculative_Foundation/
│
├── 📓 Calculative_Foundation_LinearAlgebra.ipynb   # Main Jupyter Notebook
├── 📄 README.md                                     # Project documentation (this file)
└── 📊 dataset/                                      # (Dataset defined inside notebook)
```

---

## 📊 Dataset Description

A synthetic dataset representing **5 students' performance scores** across **5 subjects**.

| Student | Math | Science | English | History | Computer |
|---------|------|---------|---------|---------|----------|
| Alice   |  85  |   90    |   78    |   88    |    92    |
| Bob     |  72  |   68    |   80    |   74    |    70    |
| Carol   |  91  |   95    |   85    |   89    |    96    |
| David   |  60  |   65    |   70    |   62    |    58    |
| Eve     |  78  |   82    |   76    |   80    |    84    |

- **Shape:** 5 × 5 matrix (students × subjects)
- **Type:** Integer scores (0–100 range)
- **Labels:** Above Average / Below Average (used in LDA)

---

## 🗂️ Tasks Overview

### 🔷 Part A — Vector & Matrix Fundamentals

| Task | Description |
|------|-------------|
| **Task 1** | Represent each student's subject scores as a **vector** in ℝ⁵ |
| **Task 2** | Compute **Norm-1, Norm-2**, dot product, angle between vectors, and cross product (3D) |
| **Task 3** | Find the **projection** of one student's vector onto another |

### 🔷 Part B — Matrix Operations

| Task | Description |
|------|-------------|
| **Task 4** | Form a **5×5 matrix**, perform addition, multiplication, transpose, inverse, and determinant |

### 🔷 Part C — Linear Transformations & Geometry

| Task | Description |
|------|-------------|
| **Task 5** | Explain **line, plane, and hyperplane** concepts relative to dataset dimensions |
| **Task 6** | Visualize how dimensionality increases from **2D → 3D → 5D (hyperplane)** |

### 🔷 Part D — Eigenvalues & Decomposition

| Task | Description |
|------|-------------|
| **Task 7** | Compute **eigenvalues and eigenvectors** of the covariance matrix |
| **Task 8** | Perform **LU Decomposition** (M = P · L · U) |
| **Task 9** | Perform **Singular Value Decomposition (SVD)** and explain its role in dimensionality reduction |

### 🔷 Part E — Dimensionality Reduction

| Task | Description |
|------|-------------|
| **Task 10** | Apply **PCA** to reduce 5D data to 2D while preserving maximum variance |
| **Task 11** | Apply **LDA** to classify students into "Above Average" and "Below Average" categories |

---

## 🧮 Key Concepts & Theory

### Vectors
A vector is an ordered list of numbers in n-dimensional space. Each student's scores form a vector in **ℝ⁵**.

$$\vec{v}_{Alice} = [85,\ 90,\ 78,\ 88,\ 92]$$

### Norms
- **Norm-1 (Manhattan):** $\|v\|_1 = \sum |v_i|$
- **Norm-2 (Euclidean):** $\|v\|_2 = \sqrt{\sum v_i^2}$

### Dot Product & Angle
$$\vec{a} \cdot \vec{b} = \sum a_i b_i \qquad \theta = \cos^{-1}\left(\frac{\vec{a} \cdot \vec{b}}{\|\vec{a}\|\|\vec{b}\|}\right)$$

### Vector Projection
$$\text{proj}_{\vec{b}}\vec{a} = \frac{\vec{a} \cdot \vec{b}}{\|\vec{b}\|^2} \cdot \vec{b}$$

### Eigendecomposition
$$A\vec{v} = \lambda\vec{v}$$
where $\lambda$ = eigenvalue, $\vec{v}$ = eigenvector

### SVD
$$M = U \cdot \Sigma \cdot V^T$$

### PCA
Finds orthogonal axes (principal components) capturing **maximum variance**, projecting 5D → 2D.

### LDA
Finds a linear combination of features that **maximally separates classes** (Above/Below Average).

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| `Python 3.10+` | Core programming language |
| `NumPy` | Vector/Matrix operations, decompositions |
| `Pandas` | Data representation and display |
| `Matplotlib` | 2D & 3D visualizations |
| `Seaborn` | Heatmaps and styled plots |
| `SciPy` | LU Decomposition |
| `Scikit-learn` | PCA, LDA, StandardScaler |
| `Jupyter Notebook` | Interactive environment |

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/calculative-foundation.git
cd calculative-foundation
```

### 2. Create a Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

### 3. Install Required Libraries
```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook Calculative_Foundation_LinearAlgebra.ipynb
```

### 5. Run All Cells
In Jupyter: **Kernel → Restart & Run All**

---

## 📈 Expected Outputs

After running the notebook, you will see:

- ✅ **Vector plots** — Line chart of student scores across subjects
- ✅ **Norm comparison table** — L1 and L2 norms for each student
- ✅ **Projection arrows** — 2D quiver plot of vector projection
- ✅ **Matrix heatmaps** — For LU decomposition components (P, L, U)
- ✅ **Eigenvalue bar chart** — Variance explained by each eigenvector
- ✅ **Scree plot** — Cumulative variance for SVD components
- ✅ **PCA scatter plot** — 5D data reduced to 2D
- ✅ **PCA biplot** — Subject loadings in principal component space
- ✅ **LDA classification plot** — Students separated by performance category
- ✅ **3D scatter** — Geometric visualization of 3-subject space

---

## 📌 Key Results & Findings

| Analysis | Finding |
|----------|---------|
| Highest Norm-2 | **Carol** (strongest performer overall) |
| Smallest Angle | **Alice & Bob** (most similar performance pattern) |
| Determinant | Non-zero → matrix is **invertible** |
| Top Eigenvalue | Captures majority of variance → 1–2 PCs sufficient |
| SVD Rank-2 Approx | Retains ~99% of data energy |
| PCA (2D) | Preserves high variance with clear student separation |
| LDA | Cleanly separates **Above Average** (Alice, Carol, Eve) vs **Below Average** (Bob, David) |

---

## 📚 Learning Outcomes

By completing this project, students will:

- ✔️ Understand **vector and matrix manipulation** in real-world data
- ✔️ Apply **norms, dot/cross products, and projections** to performance data
- ✔️ Gain insights into **eigenvalues/eigenvectors** and their meaning
- ✔️ Implement **LU, SVD, PCA, and LDA** to simplify and interpret data
- ✔️ Build confidence in **linear algebra foundations** for applied statistics and machine learning

---

## 📤 Submission Checklist

- [x] Jupyter Notebook with all 11 tasks completed
- [x] Markdown cells with theory, formulas, and explanations
- [x] Python code cells with outputs and visualizations
- [x] Charts labelled clearly with interpretations
- [x] README.md with full project documentation
- [ ] GitHub repository created and files uploaded
- [ ] PDF document with theory concepts and definitions

---

## 👤 Author

| Field | Details |
|-------|---------|
| **Name** | *(Your Name)* |
| **Institution** | Red & White Skill Education |
| **Course** | Calculative Foundation |
| **Batch** | *(Your Batch)* |
| **Date** | *(Submission Date)* |

---

## 🏫 About Red & White Skill Education

> **Shaping Skills for Scaling Higher...!!!**  
> Since 2008, Red & White Skill Education has been empowering students with industry-relevant technical skills.

---

<p align="center">Made with ❤️ using Python & Linear Algebra</p>
