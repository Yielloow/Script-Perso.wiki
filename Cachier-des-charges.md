# Introduction

## Objectif

Automatiser la gestion des inventaires pour une entreprise en offrant les fonctionnalités suivantes :

- **Consolidation** : Fusionner plusieurs fichiers CSV en une base de données unique.
- **Recherche rapide** : Trouver des informations spécifiques (par produit, catégorie, etc.).
- **Génération de rapports** : Créer des résumés exportables sur les stocks.

## Contexte

L'entreprise manipule des fichiers CSV pour gérer ses stocks, contenant des informations telles que les produits, quantités, prix et catégories. Chaque fichier représente une division ou une section. Actuellement, le traitement de ces fichiers est manuel et chronophage. Ce projet vise à automatiser et simplifier ce processus.

---

# Fonctionnalités principales

## 1. **Consolidation des fichiers CSV**

- **Regroupement** : Combine les données issues de plusieurs fichiers CSV.  
- **Validation** : Vérifie la conformité des fichiers (présence des colonnes nécessaires, absence de contenu vide ou invalide).

---

## 2. **Recherche d'informations**

- **Recherche par produit** : Trouve les détails d'un produit spécifique (quantité, prix, catégorie).  
- **Recherche par catégorie** : Liste tous les produits appartenant à une catégorie donnée.

---

## 3. **Génération de rapports**

- **Synthèse par catégorie** : 
  - Total des quantités par catégorie.  
  - Moyenne des prix pour chaque catégorie.  
- **Export** : Sauvegarde le rapport au format CSV.

---

# Détails des fonctionnalités

## Fusion des fichiers CSV

- Les fichiers doivent inclure les colonnes suivantes : `product`, `category`, `quantity`, `price`.  
- Les fichiers non conformes (vides ou avec des colonnes manquantes) sont signalés par un message d’erreur.

## Recherche d'informations

- **Par produit** : Affiche toutes les informations liées à un produit spécifique.  
- **Par catégorie** : Liste complète des produits d'une catégorie donnée.

## Génération de rapports

- **Résumé des données** : Total des quantités et moyenne des prix regroupés par catégorie.  
- **Exportation** : Rapport sauvegardé sous format CSV.

---

# Contraintes et prérequis

## Prérequis techniques

- **Version Python** : Python 3.8 ou supérieur.  
- **Bibliothèques requises** : `pandas`, `argparse`.

## Contraintes

- Les fichiers CSV doivent respecter le format spécifié.

---

# Livrables

1. **Code source** :  
   - Inclut des tests unitaires pour les cas standards et limites.  
   - Gestion robuste des erreurs.

2. **Documentation** :  
   - Un cahier des charges clair (ce document).  
   - Un fichier README expliquant l’installation et l’utilisation.

3. **Vidéo de démonstration** :  
   - Durée approximative : 2 minutes.

---

# Notes complémentaires

Ce projet vise à améliorer l’efficacité de la gestion des stocks tout en réduisant les risques d’erreurs manuelles grâce à des processus automatisés.

