# 🐾 Animal Adoption Analysis — SQL Server & Python

Analyse exploratoire, temporelle et financière des adoptions d'animaux à partir de la base **`elevage`**, inspirée du cas d'étude de **Chantal Gribaumont (Taguan)** dans l'ouvrage *Administrez vos bases de données avec MySQL* et adaptée/interrogée sous **Microsoft SQL Server** via **Python** (`pyodbc`, `pandas`, `matplotlib`, `numpy`) dans un notebook Jupyter (`notebooks/animal_adoption_analysis.ipynb`).

🔗 **Dépôt GitHub :** [animal-adoption-analysis](https://github.com/dev-scratch/animal-adoption-analysis.git)

---

## 🛠️ Stack Technique

* **Base de données :** Microsoft SQL Server (`elevage` — cas d'étude *Administrez vos bases de données avec MySQL* par Chantal Gribaumont / Taguan)
* **Connectivité :** `pyodbc` (`ODBC Driver 18 for SQL Server`)
* **Traitement de données :** `pandas`, `numpy`
* **Visualisation :** `matplotlib`
* **Notebook :** Jupyter (`notebooks/animal_adoption_analysis.ipynb`)

---

## 📁 Structure du dépôt

```text
animal-adoption-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── animal_adoption_analysis.ipynb
├── data/
│   └── README.md
└── images/
    ├── apercu_animaux.png
    ├── adoptions_par_espece_tableau.png
    ├── stats_espece.png
    ├── indicateurs_cles.png
    ├── adoptions_par_espece.png
    ├── adoptions_mensuelles_tableau.png
    ├── stats_mensuelles.png
    ├── evolution_mensuelle.png
    ├── bilan_financier_annuel.png
    └── analyse_financiere.png