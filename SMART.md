# Fonctionnalités SMART

Ce programme est conçu pour automatiser et optimiser la gestion des stocks au sein d'une entreprise. Ci-dessous une vue détaillée des principales fonctionnalités.

## 1. Fusion de fichiers CSV

- **Objectif** : Centraliser les données provenant de plusieurs fichiers CSV relatifs aux produits, catégories, quantités et prix en un seul fichier consolidé.
- **Détails techniques** : Chaque fichier est vérifié pour s’assurer qu'il inclut les colonnes nécessaires ('product', 'category', 'quantity', 'price'). Si des erreurs sont détectées (colonnes manquantes, fichier vide), un message d’erreur est généré.
- **Avantage** : Cette fonctionnalité permet de centraliser les informations pour minimiser les erreurs et optimiser la gestion des stocks.

## 2. Génération de rapports

- **Objectif** : Créer un rapport détaillé des stocks par catégorie, avec les totaux de quantités et les moyennes des prix.
- **Détails techniques** : Le rapport est exporté sous forme de fichier CSV. L’utilisateur peut choisir l’emplacement du fichier à sauvegarder avec l'option `-o` ou `--output`.
- **Avantage** : Fournit une vue d'ensemble des stocks, essentielle pour la prise de décisions stratégiques liées aux achats et à la logistique.

## 3. Gestion des erreurs robustes

- **Objectif** : Garantir un programme stable et fiable en capturant et gérant les erreurs courantes, telles que les fichiers manquants ou les colonnes absentes.
- **Détails techniques** : Des exceptions comme `FileNotFoundError` ou `KeyError` sont interceptées, et des messages d'erreur détaillés sont fournis pour aider l'utilisateur à résoudre les problèmes.
- **Avantage** : Améliore la fiabilité du programme, permettant une utilisation continue même en présence de données incomplètes ou erronées.

## 4. Recherche par produit ou catégorie

- **Objectif** : Offrir un moyen rapide de rechercher des informations relatives à un produit spécifique ou à une catégorie entière.
- **Détails techniques** : L'utilisateur peut effectuer une recherche en ligne de commande avec les options `--search-product` pour un produit ou `--search-category` pour une catégorie. Les résultats seront affichés ou un message signalant l'absence de données.
- **Avantage** : Pratique pour les gestionnaires d'inventaire souhaitant accéder rapidement à des informations spécifiques sans avoir à parcourir de grands fichiers.

## 3. Gestion des erreurs robustes

- **Objectif** : Garantir un programme stable et fiable en capturant et gérant les erreurs courantes, telles que les fichiers manquants ou les colonnes absentes.
- **Détails techniques** : Des exceptions comme `FileNotFoundError` ou `KeyError` sont interceptées, et des messages d'erreur détaillés sont fournis pour aider l'utilisateur à résoudre les problèmes.
- **Avantage** : Améliore la fiabilité du programme, permettant une utilisation continue même en présence de données incomplètes ou erronées.

## 5. Interface en ligne de commande intuitive

- **Objectif** : Fournir une interface simple permettant d'effectuer des tâches telles que la fusion de fichiers, la recherche de produits ou la génération de rapports.
- **Détails techniques** : La bibliothèque `argparse` est utilisée pour définir des arguments clairs. Par exemple, pour rechercher un produit, l'utilisateur peut utiliser l’argument `--search-product` suivi du nom du produit recherché.
- **Avantage** : Facilite l’utilisation du programme, même pour les utilisateurs avec des compétences techniques limitées.
