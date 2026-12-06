# Données du projet (`elevage`)

Les données proviennent de la base relationnelle **Microsoft SQL Server** nommée `elevage` (inspirée du cas d'étude d'élevage/refuge animalier), interrogée directement en lecture depuis Python via `pyodbc`.

## Tables principales sollicitées
* **`Animal`** : identifiants, noms, sexe, date de naissance et lien vers l'espèce (`id_espece`).
* **`Espece`** : libellé des espèces animales (ex. *Chat*, *Chien*, etc.).
* **`Adoption`** : dates d'adoption, frais/montants associés et statut de paiement.

> **Note :** Aucun export brut de données ni information de connexion locale n'est versionné dans ce dépôt.