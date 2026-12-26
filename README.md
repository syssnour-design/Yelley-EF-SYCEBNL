# Yelley EF SYCEBNL — États financiers des entités à but non lucratif

Application web de production des états financiers annuels selon le **SYCEBNL** (Système comptable des entités à but non lucratif, OHADA), en vigueur depuis le 1er janvier 2024.

**Utiliser l'application :** https://syssnour-design.github.io/Yelley-EF-SYCEBNL/

## Deux types d'organisation

Les modèles, les références de rubriques et les tableaux de correspondance suivent l'**Acte uniforme relatif au SYCEBNL** (JO OHADA, numéro spécial du 22 février 2023, Partie 4) et son guide d'application.

| Type d'organisation | Type d'états financiers | États produits |
|---|---|---|
| 1. Projet de développement | Système normal | Tableau emplois-ressources (TER), tableau d'exécution budgétaire (TEB), tableau de réconciliation de trésorerie (TRC), bilan, compte d'exploitation, notes 1 à 24 |
| 2. ONG, association, ordre professionnel, fondation | Système normal | Bilan, compte de résultat, tableau des flux de trésorerie (TFT), notes 1 à 35 |
| 2. ONG, association, ordre professionnel, fondation | Système minimal de trésorerie (SMT), si les seuils de l'article 6 sont respectés | Bilan (GA à HZ), compte de résultat (KA à KZC), notes 1 à 5 |

## Fonctionnalités

- Import des balances N et N-1 depuis Excel ou CSV, ou collage depuis Excel, avec détection des colonnes.
- Calcul automatique de tous les états et des notes annexes à partir des balances.
- Contrôles de cohérence (équilibre des balances et du bilan, continuité des soldes, conformité au plan des comptes SYCEBNL, reprise de chaque compte dans une rubrique selon les tableaux de correspondance, bouclage des tableaux de flux, seuils de l'article 6 pour le SMT), chacun relié d'un clic à l'état concerné.
- Module de passage d'une balance 2023 (SYSCOHADA révisé ou plan de projet) au plan SYCEBNL : table de correspondance, comparatif N-1, soldes d'ouverture, journal de passage et note de transition.
- Exports : chaque état seul en Word (.docx), Excel (.xlsx) ou PDF avec sa mise en forme ; liasse avec choix des états à imprimer (PDF, Word, Excel ou page HTML) ; classeur Excel complet ; sauvegarde .json du dossier.
- Guide d'utilisation intégré, étape par étape.

## Installation sur ordinateur ou téléphone

L'application est installable (application web progressive) et fonctionne hors connexion une fois installée.

- **Ordinateur (Chrome ou Edge)** : ouvrir https://syssnour-design.github.io/Yelley-EF-SYCEBNL/, puis « Installer l'application » (ou l'icône d'installation de la barre d'adresse).
- **Android (Chrome)** : menu ⋮ › « Installer l'application ».
- **iPhone et iPad (Safari)** : Partager › « Sur l'écran d'accueil ».

Les données restent sur l'appareil : « Sauvegarder l'entité » et « Restaurer une sauvegarde » servent à les transférer.

## Données

L'application fonctionne entièrement dans le navigateur. Les dossiers sont enregistrés **sur l'appareil et dans le navigateur utilisés** (stockage local) : rien n'est envoyé à un serveur. Pour changer d'appareil ou archiver un dossier, utilisez la sauvegarde .json (écran « Exports et sauvegarde »), puis « Restaurer un .json ».

Les exemples fournis (association, petite entité au SMT, balance SYSCOHADA 2023) sont **fictifs**.

## Technique

Une seule page `index.html`, sans étape de compilation. Bibliothèque chargée depuis cdnjs : SheetJS 0.18.5 (lecture et écriture Excel). Polices : Google Fonts (Inter, Inter Tight).

Les propositions de correspondance entre anciens plans et plan SYCEBNL sont indicatives : le SYCEBNL ne publie pas de table officielle de passage. Les états produits doivent être revus par un professionnel comptable avant dépôt.

Application développée par msissao.consulting@gmail.com.

© Mamadou Sissao
