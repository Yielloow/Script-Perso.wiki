# Fonctionnalités SMART

Le programme développé intègre des fonctionnalités claires, mesurables, réalisables, adaptées et limitées dans le temps (SMART), conçues pour simplifier et automatiser la gestion des stocks d’une entreprise.

---

## 1. **Fusion des fichiers CSV**

- **Spécifique** : Combine plusieurs fichiers CSV contenant des données sur les stocks (nom du produit, catégorie, quantité, prix) en une seule base consolidée.
- **Mesurable** : Valide chaque fichier pour vérifier la présence des colonnes nécessaires et signale les anomalies (colonnes manquantes ou fichiers vides).
- **Réalisable** : Accepte un nombre illimité de fichiers en entrée et produit une base de données centralisée prête à être utilisée.
- **Adaptée** : Compatible avec les formats CSV standards largement utilisés dans les entreprises.
- **Temporel** : La consolidation est effectuée immédiatement après l’exécution du script.

---

## 2. **Recherche d’informations**

- **Spécifique** : Offre une recherche ciblée sur un produit spécifique ou une catégorie entière.
- **Mesurable** : Affiche les résultats directement dans la console et informe l'utilisateur si aucune correspondance n'est trouvée.
- **Réalisable** : Optimisé pour traiter rapidement de grands volumes de données grâce à la bibliothèque pandas.
- **Adaptée** : Indispensable pour les entreprises souhaitant un accès rapide et précis aux informations sur leurs stocks.
- **Temporel** : Les résultats sont disponibles instantanément après la soumission de la requête.

---

## 3. **Création de rapports**

- **Spécifique** : Produit une synthèse par catégorie, incluant la somme des quantités et la moyenne des prix.
- **Mesurable** : Enregistre les résultats dans un fichier CSV défini par l’utilisateur.
- **Réalisable** : Génère le rapport même si certains fichiers contiennent des données manquantes ou des anomalies mineures.
- **Adaptée** : Idéal pour les responsables logistiques souhaitant une vue d’ensemble rapide des stocks par département ou catégorie.
- **Temporel** : Le rapport est créé et sauvegardé immédiatement après l’exécution de la commande.

---

## 4. **Gestion des erreurs**

- **Spécifique** : Identifie les problèmes courants comme les fichiers introuvables, les colonnes manquantes ou les fichiers vides, et informe l'utilisateur avec des messages explicites.
- **Mesurable** : Chaque erreur est associée à un message clair affiché dans la console.
- **Réalisable** : Capture et gère efficacement les exceptions courantes telles que `FileNotFoundError` ou `KeyError`.
- **Adaptée** : Indispensable pour garantir une expérience utilisateur fluide et sans interruptions.
- **Temporel** : Les erreurs sont détectées et signalées en temps réel, dès leur apparition.

---

## 5. **Interface intuitive en ligne de commande**

- **Spécifique** : Propose des options d’interaction simples comme `--rechercher-produit` ou `--rechercher-categorie`.
- **Mesurable** : Chaque fonctionnalité peut être exécutée en moins de cinq étapes.
- **Réalisable** : Construit avec la bibliothèque argparse, offrant une navigation fluide et ergonomique.
- **Adaptée** : Accessible même pour les utilisateurs peu techniques grâce à des instructions claires.
- **Temporel** : Toutes les commandes s’exécutent immédiatement après leur saisie.

---

# Conclusion

Ces fonctionnalités apportent une solution complète et pratique pour améliorer l’efficacité de la gestion des stocks, tout en offrant une interface conviviale et des outils robustes adaptés aux besoins opérationnels.
