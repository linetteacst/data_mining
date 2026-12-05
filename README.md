# Data Mining

Coursework, labs, homework, and challenges for the Data Mining course—covering exploratory data analysis, data cleaning, data warehousing and OLAP, association rule mining, clustering, and graph/network analysis in Python.

**Course Notes (Google Docs):** https://docs.google.com/document/d/1Z1vqmLl658t__vlOvhNLESRXRL-uG0da4-dL4FzUeI4/edit?usp=sharing

---

## Repository Index

| Folder | Focus |
| :--- | :--- |
| [`unit-II/`](./unit-II) | Data cleaning, EDA, summarization, scaling, and data geometry |
| [`unit-II/Homework/`](./unit-II/Homework) | Unit II homework assignments (Play Store & Titanic) |
| [`unit-III/`](./unit-III) | Multidimensional modeling, Data Warehouses, OLAP, feature engineering & word embeddings |
| [`unit-IV/`](./unit-IV) | Association rule mining (Apriori), rule directionality & constraint-based pruning |
| [`unit-V/`](./unit-V) | Clustering, graph/network analysis & the "Operación Cazadores de Bots" exam |
| [`kaggle/`](./kaggle) | TikTok FYP algorithm Kaggle challenge workspace |

---

## Tech Stack & How to Run

### Tech Stack
- **Language & Notebooks:** Python 3.10+, Jupyter Notebook / Google Colab
- **Data Manipulation:** `pandas`, `numpy`
- **Machine Learning & Association Rules:** `scikit-learn`, `mlxtend`
- **Graph & Network Analysis:** `networkx`
- **Visualization:** `matplotlib`, `seaborn`

### Reproducing the Notebooks
1. Clone the repository and open it in VS Code, JupyterLab, or Google Colab.
2. Create and activate a Python 3.10+ virtual/conda environment and install the required packages:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn mlxtend networkx jupyter
   ```
3. Select that environment as the notebook kernel and run each `.ipynb` from its own folder so relative paths to local datasets (`.csv`, `.json`) and helper scripts (`validador_p1.py`, `caja_negra_p2.py`) resolve properly.

---

## Folder Details

### [`unit-II/`](./unit-II) — Data Preparation, EDA & Data Geometry
Covers environment verification, exploratory data analysis, missing-value handling, deduplication, and geometric/scaling concepts using the Titanic and Google Play Store datasets (`Playstore_cleaned.csv`).
- **Setup & Titanic EDA:** `01-test.ipynb`, `02-DirtyWrok.ipynb`, `03-interrogatorio.ipynb` (summary statistics, categorical distributions, grouping & aggregation).
- **Google Play Store Cleaning:** `04-GooglePlayStore.ipynb`, `05-PlayStoreII.ipynb` (null analysis, duplicate removal, exporting `Playstore_cleaned.csv`).
- **Data Geometry:** `05-DataGeometry_1.ipynb`, `06-DataGeometry-1.ipynb` (feature space, hyperplanes, and scaling).

#### [`unit-II/Homework/`](./unit-II/Homework) — Unit II Homework
Practice assignments extending the Unit II classwork:
- `sumarization-techniques.ipynb` — Skewness and summarization on the Titanic dataset.
- `02-AdvancedParser.ipynb` — Unit-of-measure parsing and cleaning on `Playstore_cleaned.csv`.
- `05-DataGeometry_2.ipynb` — Min-Max scaling and discretization on Google Play Store data.
- `06-DataGeometry-2.ipynb` — Non-linear transformations and dimensionality reduction on Google Play Store data.

---

### [`unit-III/`](./unit-III) — Multidimensional Models, Data Warehouses, OLAP & Feature Engineering
Covers multidimensional data modeling, star-schema ETL pipelines, OLAP operations, tensor/feature preparation, and semantic vectors.
- **Multidimensional & Data Warehouses:** `01-MultidimensionaModel.ipynb`, `02-DataWarehouses.ipynb` (banking star schema & in-memory ETL), `02-DataWarehouse_homework.ipynb` (sports league warehouse).
- **Geometric Scouting:** `02-Scouting-Geometrico.ipynb` (4D+ player comparison matrix using `players_data-2025_2026.csv`).
- **OLAP Operations:** `03-OLAP_operations.ipynb` (warehouse emergency lab), `03-OLAP_operations_exercise.ipynb` (OLAP cube & star schema on a 2024 Spotify dataset).
- **Feature Engineering:** `04-Feat_eng_workclass.ipynb` (hierarchical encoding and tensor matrix preparation).
- **[`unit-III/wordEmbeddings/`](./unit-III/wordEmbeddings)** — Introduction to semantic vector representations (`vectoresSemanticos.ipynb`, `Vectores Semanticos.pdf`, `Presentacion_DATA_MININGs.pdf`).

---

### [`unit-IV/`](./unit-IV) — Association Rules & Constraint-Based Mining
Covers market basket analysis, Apriori metrics (support, confidence, lift), directional rules, and pre-Apriori constraint pruning.
- **Apriori Fundamentals:** `01-Assoc_rules.ipynb`, `01-Asco_rules_classwork.ipynb` ("Café COVA" combo design), `01-Association_rules_spotify.ipynb` (playlist basket mining).
- **Rule Directionality:** `02-Assoc_rules_direction.ipynb`, `02-Assoc_rules_direction_classwork.ipynb` ("GameStore" recommendation engine).
- **Constraint-Based Mining:** `03-Constraints_class.ipynb` ("CineCetys" lab), `03-Constraints_workclass.ipynb` ("Amazon Hub" logistics pruning).

---

### [`unit-V/`](./unit-V) — Clustering, Graph Analysis & Bot-Hunting Exam
Focuses on unsupervised clustering, complex network analysis with `NetworkX`, and a two-stage bot detection exam.

#### [`unit-V/clustering/`](./unit-V/clustering) — Clustering Algorithms
- [`Agglomerative-group/`](./unit-V/clustering/Agglomerative-group) — Group presentation and notebooks on clustering methods & agglomerative clustering (`MetodosClusterizacion.ipynb`, `agglomerative_clustering_ESC1.ipynb`, `comportamiento_jugadores.csv`, `Exposiciones - Métodos de Clusterización.pdf`).
- [`caso_practico/`](./unit-V/clustering/caso_practico) — Practical pair case study on Baja California logistics (`logistica_bc_caso_parejas.ipynb`, `logistica_baja_california.csv`).

#### [`unit-V/graphs/`](./unit-V/graphs) — Graph & Network Analysis
- **Core Labs:** `01-intro_graphs.ipynb` (graph math foundations), `02-Graph_extraction.ipynb` (Twitch network extraction), `04-Muplitex_graphs.ipynb` & `Red_Multiplex.ipynb` (multiplex graphs with `api_troll_farm.json`), `analista-de-vuelos.ipynb` (flight network on `vuelos_10k.csv`), and `MotorRecomendacion.ipynb` (graph-based recommendation engine).
- **[`Asincrona/`](./unit-V/graphs/Asincrona)** — Asynchronous labs on clustering coefficients & shortest paths (`03-Metric_graphs_clustering_path.ipynb`), PageRank (`03-Metric_graphs_page_rank.ipynb`), and fake influencer detection (`Fake_Influencer.ipynb`, `export_api_influencers.csv`).

#### [`unit-V/exam/`](./unit-V/exam) — Operación Cazadores de Bots (Exam)
Two-stage challenge for auditing social/activity data and building bot-detection features:
- **Working files & raw inputs (root):** `Operacion_Cazadores_Bots.ipynb`, `Operacion_Cazadores_Bots2.ipynb`, `Operacion_Cazadores_Bots2_copy.ipynb`, `jsonjob.ipynb`, `raw_actividad_logs.json`, `raw_perfiles_usuarios.csv`, `validador_p1.py`, `sample_submission_p1.csv`.
- **[`1/`](./unit-V/exam/1) (Stage 1 — Cleaning & Auditing):** `Operacion_Cazadores_Bots.ipynb`, cleaned datasets (`maestro_usuarios_limpio.csv`, `red_interacciones_limpia.csv`), and `submission_p1.csv`.
- **[`2/`](./unit-V/exam/2) (Stage 2 — Feature Engineering & Modeling):** `parte2_data_mining.ipynb`, `train_p2.csv`, `test_p2.csv`, `caja_negra_p2.py`, `sample_submission_p2.csv`, and `submission_p2.csv`.

---

### [`kaggle/`](./kaggle) — TikTok FYP Challenge
Workspace for the *"Hackeando el Algoritmo de TikTok (FYP)"* Kaggle competition, focused on telemetry cleaning, OLAP granularity, and illegitimate-traffic filtering:
- `plantilla-reto-fyp-empieza-aqu.ipynb` — Competition starter notebook.
- `train.csv`, `test.csv`, `sample_submission.csv` — Competition datasets and submission format.
