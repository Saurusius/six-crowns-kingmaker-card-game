# 👑 Le Jeu des Six Couronnes

**Jeu de cartes tactique sur trois lignes pour Foundry VTT**, inspiré des Terres Dérobées : collection, decks, boosters, solo et arène PvP bêta.

[![Release](https://img.shields.io/github/v/release/Saurusius/six-crowns-kingmaker-card-game?display_name=tag&style=flat-square)](https://github.com/Saurusius/six-crowns-kingmaker-card-game/releases/latest) ![Foundry VTT](https://img.shields.io/badge/Foundry%20VTT-14-7b2d2d?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-333333?style=flat-square&logo=javascript) ![CSS](https://img.shields.io/badge/CSS-UI-333333?style=flat-square&logo=css3) ![Licence](https://img.shields.io/badge/Licence-MIT-2f855a?style=flat-square)

## Installation et mises à jour

### Depuis Foundry VTT (recommandé)

1. Dans **Configuration et installation**, ouvrez **Modules complémentaires → Installer un module**.
2. Collez l'URL du manifeste :

```text
https://github.com/Saurusius/six-crowns-kingmaker-card-game/releases/latest/download/module.json
```

3. Installez le module, puis activez **Le Jeu des Six Couronnes** dans votre monde.

Ce manifeste permet à Foundry de détecter les mises à jour des versions publiées.

### Installation manuelle

Téléchargez `six-crowns-kingmaker-card-game-vX.Y.Z.zip` depuis la [dernière release](https://github.com/Saurusius/six-crowns-kingmaker-card-game/releases/latest). Extrayez son contenu dans `FoundryVTT/Data/modules/six-crowns-kingmaker-card-game/`, avec `module.json` directement dans ce dossier. Relancez Foundry et activez le module.

## Démarrage rapide

Au premier chargement du monde, un compte MJ crée ou met à jour automatiquement les macros du module.

La macro **Jouer au Jeu des Six Couronnes** ouvre désormais l’écran d’accueil central. Depuis ce hub, les joueurs peuvent accéder à toutes les parties du module :

| Espace | Fonction |
|---|---|
| **Affronter un joueur** | ouvre l’arène PvP, les invitations et les parties en cours |
| **Affronter l’adversaire automatisé** | ouvre le plateau et la préparation d’une partie solo |
| **Ma collection** | consulte les cartes possédées, les échanges, l’historique et les outils de tickets |
| **Mes decks** | ouvre le constructeur, les filtres, la sauvegarde et l’analyse de deck |
| **Boosters** | ouvre les boosters classiques, spéciaux ou événementiels |
| **Règlement** | affiche les règles réorganisées dans une fenêtre dédiée |
| **Glossaire** | explique les capacités, lignes, types et raretés |
| **Tableau d’équilibrage** | accès MJ aux statistiques et exports de parties |

Des boutons **Accueil** sont également disponibles dans le plateau, la collection, le constructeur de deck et le tableau d’équilibrage.

## Fonctionnalités

### Parties tactiques

- plateau en trois lignes : **Avant-garde**, **Escarmouche** et **Domaine** ;
- parties solo contre un adversaire automatisé ;
- sélection directe des decks dans deux galeries ;
- lancer de pièce animé Bouclier contre Épée ;
- main de départ de 10 cartes avec remplacement de 2 cartes maximum ;
- gestion des tours, passages, scores de ligne, gemmes et manches ;
- sauvegarde et restauration automatique d’une partie interrompue ;
- écran final de victoire, défaite ou égalité et bouton de revanche.

### Arène PvP — bêta

- duels synchronisés en **1 contre 1** entre profils Foundry connectés ;
- invitation, acceptation, salon privé et verrouillage indépendant des équipements ;
- validation automatique des decks personnalisés et des cartes réellement possédées ;
- sortilèges emblématiques gardés secrets jusqu’à leur activation ;
- mains adverses expurgées des instantanés envoyés aux autres joueurs ;
- remplacement initial de deux cartes maximum, tours, passages, manches et revanche synchronisés ;
- coordination automatique par un profil joueur actif, sans connexion MJ requise ;
- abandon, historique compact des actions, Ladder et statistiques personnelles ;
- mode spectateur et arbitrage manuel supprimés ;
- aucun chronomètre, aucune mise et aucune perte de carte.

Les limites et le protocole de test de cette bêta pair-à-pair sont détaillés dans [`documentation/PVP-BETA.md`](documentation/PVP-BETA.md).

### Cartes et collection

- **170 cartes collectionnables** : 160 cartes classiques et 10 cartes dorées de sortilèges ;
- quatre collections principales : Royaume des Six Couronnes, Maison Aldori, Khans de Fer et Arcanes des Terres Dérobées ;
- cartes non découvertes masquées pour éviter les révélations ;
- filtres par collection, rareté, ligne et possession ;
- vue compacte ou détaillée et prévisualisation plein écran ;
- comparaison de deux cartes ;
- données sauvegardées séparément sur chaque profil Foundry.

### Boosters

- booster classique de **5 cartes** avec une Rare ou Unique garantie ;
- boosters spéciaux thématiques de **3 cartes** ;
- boosters de sortilèges par chapitre, contenant chacun exactement **1 carte dorée** parmi une mini-collection de **5 cartes** ;
- tickets classiques, spéciaux et événementiels ;
- ouverture animée, révélation progressive et effet particulier pour les cartes Uniques ;
- historique personnel des ouvertures ;
- possibilité d’ouvrir jusqu’à trois boosters classiques à la suite ;
- recyclage de 10 cartes contre un ticket de booster classique.

### Construction de deck

- decks personnalisés de **20 cartes exactement** ;
- maximum de 3 exemplaires d’une Commune ou Peu commune, 2 d’une Rare et 1 d’une Unique identique ;
- contrôle des quantités réellement possédées ;
- recherche et filtres par collection, rareté, type, ligne et capacité ;
- vues mosaïque et carrousel ;
- sauvegarde, chargement, renommage, duplication et suppression ;
- analyse séparée du deck : Puissance moyenne, lignes, raretés, types et capacités ;
- validation en temps réel avec explication des erreurs.

### Sortilèges événementiels

- choix secret après les decks et avant le lancer de pièce ;
- seules les cartes dorées réellement possédées sont proposées ;
- sélection présentée automatiquement dans un carrousel horizontal avec barre de défilement lorsqu’il existe plusieurs choix ;
- un seul sortilège équipé et une seule activation par partie ;
- ciblage interactif et révélation animée ;
- **Terres Dérobées** : **Et là, un ours !**, **Une bonne bière**, **Sauvetage de sac**, **Chancla de titane** et **Hydre vorace** ;
- **Rivers Run Red** : **Belle prise !**, **Des plumes partout !**, **Le Chantier royal**, **Hargrulka, Roi des Trolls** et **Trahison**.

### Échanges entre joueurs

- offres envoyées directement entre profils connectés, sans MJ ;
- échange de cartes ou de tickets ;
- registre local et historique conservés sur chaque profil concerné ;
- réservation des ressources engagées tant que l’offre est en attente ;
- validation en plusieurs étapes avec restauration de secours en cas d’échec ;
- acceptation, refus, annulation et notifications pair-à-pair.

### Outils MJ

- distribution de tickets classiques, spéciaux et événementiels ;
- attribution directe de cartes ;
- réinitialisation complète d’un profil joueur ;
- tableau d’équilibrage avec taux d’utilisation, résultats par deck et cartes jamais jouées ;
- export des données en JSON et CSV ;
- réparation des collections et export du journal d’audit transactionnel.

## Règles essentielles

Chaque camp prépare un deck de 20 cartes et reçoit une main de 10 cartes pour toute la partie. À son tour, il joue une carte sur une ligne autorisée, active éventuellement son sortilège, ou passe définitivement pour la manche.

Une manche est gagnée d’abord au nombre de lignes contrôlées, puis à la Puissance totale en cas d’égalité. Chaque défaite fait perdre une gemme ; le premier camp qui perd ses deux gemmes perd la partie.

Les règles détaillées sont disponibles dans le module et dans [`documentation/RULES.md`](documentation/RULES.md).

## Version actuelle — 0.15.5

- Recyclage des doublons de sortilèges événementiels, avec conservation d'au moins un exemplaire de chaque sortilège.
- Taille des boosters de sortilèges harmonisée sur les différentes tailles d'écran.
- Les échanges et le PvP restent pair-à-pair ; consultez les limites dans le [guide PvP](documentation/PVP-BETA.md).

## Compatibilité et technologies

| Élément | Information |
| --- | --- |
| Version publiée | `0.15.5` |
| Foundry VTT minimum | 14 |
| Version vérifiée (manifeste) | 14.365 |
| Langues déclarées | Français |
| Technologies | JavaScript (ES modules), CSS, JSON, API Foundry VTT |
| Identifiant du module | `six-crowns-kingmaker-card-game` |

## Développement et contribution

```bash
git clone https://github.com/Saurusius/six-crowns-kingmaker-card-game.git
cd six-crowns-kingmaker-card-game
git switch dev
node --experimental-default-type=module --test tests/*.test.mjs
```

`dev` est la branche de développement ; `master` est réservée aux versions stables. Proposez vos contributions via une pull request vers `dev`. Les workflows GitHub Actions contrôlent le manifeste et la syntaxe du module, ainsi que les tests lorsqu'ils existent. La promotion d'une version et sa publication restent des opérations distinctes.

[Signaler un problème ou proposer une amélioration](https://github.com/Saurusius/six-crowns-kingmaker-card-game/issues).

Utiliser une version récente de Node.js (22 recommandée) pour les tests locaux.

## Documentation

- [Règles complètes](documentation/RULES.md)
- [Guide PvP et modèle de confiance](documentation/PVP-BETA.md)
- [Journal des modifications](CHANGELOG.md)
- [Archives des releases](documentation/releases/README.md)
- [Intégration des illustrations](documentation/README-INTEGRATION.md)
- [Sécurité et limites](SECURITY.md)

## Licence et crédits

Le code du module est distribué sous licence MIT. Consultez [LICENSE](LICENSE) et [NOTICE.md](NOTICE.md) pour les détails, crédits et mentions applicables aux contenus du projet.
