# ☕ Coffee Shop Sales Analysis - Dashboard Power BI

## 📊 Présentation du Projet
Ce projet consiste en une analyse de performance commerciale d'une chaîne de Coffee Shops pour le premier semestre (S1) 2024. Le tableau de bord permet de piloter le Chiffre d'Affaires, de surveiller la rentabilité par catégorie et d'analyser les volumes de ventes mensuels.
Le but est de donner aux décisionnaires une vision globale et rapide de l'activité et de sa performance financière. 
---

## 🖥️ Aperçu du Rapport

### 1. Suivi Semestriel Global
La vue d'ensemble permet de suivre les indicateurs de performance clés (KPIs) et de comparer la performance des différentes boutiques (Hell's Kitchen, Astoria, Lower Manhattan) sur le S1 2024 et de les comparer au S1 2023 .

![Capture d'écran du Dashboard Global](Images/Dashboard_1_2024.png)![Capture d'écran du Dashboard Global](Images/Dashboard_1_2023.png)

Le rapport intègre une navigation avancée grâce à un bouton d'extraction (drill-through) permettant d'isoler la performance d'une catégorie spécifique, ainsi qu'une structure de données unifiée permettant de basculer dynamiquement entre les résultats réels de 2023 et les projections de 2024.

### 2. Analyse Détaillée Par Produit: 
Le Produit le plus vendu est le Café, j'ai donc choisi d'afficher le dashboard 2 pour ce produit en 2023 et en 2024. 

![Capture d'écran du Focus Café](Images/Dashboard_2_2024.png)

![Capture d'écran du Focus Café](Images/Dashboard_2_2023.png)
---
## 🛠️ Compétences Techniques Mise en Œuvre

### 🧠 Logique DAX (Data Analysis Expressions)
* **Calcul de la Marge Brute :** Création de colonnes et mesures avec la fonction `SWITCH` pour appliquer des taux de marge différenciés par catégorie de produits.
    * *Boissons (Café, Thé) :* 85%
    * *Boulangerie :* 60%
    * *Vente au détail (Retail) :* 40% - 50%
* **Calcul du Chiffre d'Affaires :** Utilisation de la fonction d'itération `SUMX` pour multiplier les quantités par les prix unitaires (`SUMX(Transactions, [unit_price] * [transaction_qty])`).
* **Volumes :** Calcul du volume total vendu ($235\text{K}$ unités).

### 🧹 Préparation de Données (Power Query / M)
* **Nettoyage :** Transformation et typage des données.
* **Paramètres Régionaux :** Conversion des formats de nombres (USD/FR) pour assurer la validité des calculs décimaux.
* **Catégorisation :** Création de listes pour regrouper les catégories de produits (Café, Thén, Merchandising, etc.).

---

## 📈 Principaux Insights
* **Performance Produit :** Le café reste le moteur principal de rentabilité avec une marge moyenne de **85,00%**.
* **Croissance :** Une tendance à la hausse marquée des volumes vendus entre Janvier ($27\text{K}$) et Juin ($56\text{K}$).
* **Top Boutique :** **Hell's Kitchen** est le point de vente le plus performant avec un CA de $266\text{K€}$.

---

## 📂 Structure du Dépôt
* `/Images` : Captures d'écran du rapport.
* `Coffe_Shop_Dashboard.pbix` : Le fichier Power BI complet.

---
*Projet réalisé par Morgann Bonfils Despagne dans le cadre d'une analyse de données retail.*