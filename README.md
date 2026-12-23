# Yelley EF SYCEBNL — États financiers des entités à but non lucratif

Application web de production des états financiers annuels selon le **SYCEBNL** (Système comptable des entités à but non lucratif, OHADA), en vigueur depuis le 1er janvier 2024.

**Utiliser l'application :** https://syssnour-design.github.io/Yelley-EF-SYCEBNL/

## Trois types d'états financiers

| Type | Pour qui | États produits |
|---|---|---|
| Projets de développement et ONG | Projets et programmes financés par des bailleurs | Bilan, compte d'exploitation, tableau emplois-ressources (TER), réconciliation de trésorerie (TRC), exécution budgétaire (TEB), notes 1 à 24 |
| Associations, ordres professionnels et fondations | Entités financées par cotisations, dons, legs et subventions | Bilan, compte d'exploitation, tableau des flux de trésorerie (TFT), notes 1 à 35 dont la note 33 (indicateurs) et la note 35 (TEB) |
| Système minimal de trésorerie (SMT) | Petites entités dont chaque catégorie de ressources ne dépasse pas 30 millions FCFA par an | Bilan simplifié, compte de résultat bâti sur les recettes et dépenses, notes 1 à 5 |

## Fonctionnalités

- Import des balances N et N-1 depuis Excel ou CSV, ou collage depuis Excel, avec détection des colonnes.
- Calcul automatique de tous les états et des notes annexes à partir des balances.
- Contrôles de cohérence (équilibre des balances et du bilan, continuité des soldes, conformité au plan SYCEBNL, bouclage des tableaux de flux, seuil du SMT), chacun relié d'un clic à l'état concerné.
- Module de passage d'une balance 2023 (SYSCOHADA révisé ou plan de projet) au plan SYCEBNL : table de correspondance, comparatif N-1, soldes d'ouverture, journal de passage et note de transition.
- Exports : classeur Excel (une feuille par état), liasse imprimable au format A4 (à enregistrer en PDF), sauvegarde .json du dossier.
- Guide d'utilisation intégré, étape par étape.

## Données

L'application fonctionne entièrement dans le navigateur. Les dossiers sont enregistrés **sur l'appareil et dans le navigateur utilisés** (stockage local) : rien n'est envoyé à un serveur. Pour changer d'appareil ou archiver un dossier, utilisez la sauvegarde .json (écran « Exports et sauvegarde »), puis « Restaurer un .json ».

Les exemples fournis (association, petite entité au SMT, balance SYSCOHADA 2023) sont **fictifs**.

## Technique

Une seule page `index.html`, sans étape de compilation. Bibliothèque chargée depuis cdnjs : SheetJS 0.18.5 (lecture et écriture Excel). Polices : Google Fonts (Inter, Inter Tight).

Les propositions de correspondance entre anciens plans et plan SYCEBNL sont indicatives : le SYCEBNL ne publie pas de table officielle de passage. Les états produits doivent être revus par un professionnel comptable avant dépôt.

© Mamadou Sissao
