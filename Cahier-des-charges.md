# Rédaction du cahier des charges
Par *[Chennaoui Marwa](https://github.com/marwa522)* et *[Doussis Giorgios](https://github.com/SaigoNoo)*

## Présentation Client
Emilie Ludo est une entrepreneuse dans le domaine du jeu de société.
Elle ne semble pas posséder de connaissance dans le domaine informatique.

## Description du Projet
Il s'agit d'un jeu de société sous forme de jeu d'aventure textuelle, où les joueurs interagissent avec un scénario textuel, font des choix multiples, en incarnant un avatar (héros) de leur choix.

Le jeu peut être joué en mode multijoueur à distance ou en local.
Il inclut également un système de vote pour les choix des joueurs, c’est-à-dire, que si une action doit être décidée pour un groupe de joueurs, le vote doit être soit unanime, soit supérieur à 50% pour être appliqué

## Objectif
Créer une expérience immersive où les joueurs participent à une aventure textuelle, prennent des décisions, et influencent l'histoire. Le jeu doit être divertissant et captivant, et modifiable à tout moment par une entité nommé « Maitre de jeu » (joueur), faisant office d’intervenant.

## Besoins fonctionnels

### Utilisateurs

#### Affichage de la Carte :

Afficher la carte du monde virtuel dans l'interface utilisateur.
Permettre aux joueurs de zoomer/dézoomer pour avoir une vue détaillée ou globale.

#### Exploration :

Permettre aux joueurs de se déplacer librement sur la carte en utilisant des commandes spécifiques (touches directionnelles, clics de souris, etc.).
Limiter les déplacements en fonction de la progression de l'histoire, des obstacles ou des conditions spécifiques liées à la classe, au niveau, ou aux objets du joueur.

#### Points d'Intérêt :

Marquer des points d'intérêt sur la carte liés à l'histoire.
Afficher des informations contextuelles lorsqu'un joueur atteint un point d'intérêt.

#### Interactions Spatiales :

Permettre aux joueurs d'interagir avec des éléments spécifiques sur la carte, tels que des personnages non-joueurs (PNJ), des objets, ou des lieux particuliers.
Afficher des options d'interaction contextuelles en fonction de la position du joueur.

#### Obstacles et Défis :

Introduire des obstacles ou des défis spécifiques sur la carte qui nécessitent des actions particulières de la part des joueurs.
Ajuster la difficulté en fonction du niveau du joueur et de sa classe.

### Maître de Jeu

#### Modification de la Carte :

Permettre au Maître de Jeu d'ajouter, de modifier ou de supprimer des éléments sur la carte en temps réel.
Avoir un outil convivial pour dessiner des zones, placer des objets, ou modifier la topographie de la carte.

#### Gestion des Obstacles :

Autoriser le Maître de Jeu à insérer des obstacles soudains ou des défis sur la carte pour maintenir l'excitation et la progression du jeu.
Ajuster la difficulté en fonction de la dynamique du groupe de joueurs.

#### Événements Dynamiques :

Permettre au Maître de Jeu d'initier des événements spéciaux sur la carte en réaction aux actions des joueurs.
Avoir la possibilité de déclencher des scénarios uniques ou des rencontres en temps réel.

#### Suivi des Joueurs :

Fournir des outils de suivi pour voir la position actuelle de chaque joueur sur la carte.
Afficher des informations sur les choix des joueurs et leur progression.

### Synchronisation Multijoueur :

#### Actualisation en Temps Réel :

Assurer la synchronisation en temps réel de la carte entre tous les joueurs et le Maître de Jeu.
Éviter les incohérences ou les conflits dans la visualisation de la carte.

#### Communication :

Intégrer des fonctionnalités de communication entre les joueurs et le Maître de Jeu pendant l'exploration de la carte.
Faciliter les discussions sur les choix, les découvertes, et les défis rencontrés.
La mise en œuvre de ces fonctionnalités permettra une expérience immersive où l'exploration de la carte est intégrée à l'histoire du jeu, offrant des interactions variées en fonction des choix des joueurs, de leur classe, de leur niveau, et des obstacles introduits par le Maître de Jeu.

## Contraintes Techniques / Légales
Respecter les droits d'auteur et les lois sur la propriété intellectuelle.
Plateforme de jeu compatible avec le mode multijoueur en ligne. 

## Méthodologie et Planning
Le projet devra être développé dans un délai inférieur à 12 mois, avec des jalons clés à respecter pour chaque phase de développement.
Les réunions avec le client devront être organisées régulièrement pour recueillir des commentaires et des retours.

## Fonctionnalités Minimum (MVP)
- [ ] Les joueurs peuvent participer à une aventure textuelle.
- [ ] Possibilité de faire des choix multiples.
- [ ] Gestion des variables de jeu (fichier JSON)

## Budget
Le budget sera défini dans un devis séparé en fonction des coûts de développement, de design, de test et d'hébergement

## Diagrammes UML (pour les développeurs)
Consultables [ici](https://lucid.app/documents/view/a581c294-b5d7-49c7-899f-2f9d461ca01d)

## Timeline
| Semaine       | Informations |
| ------------- | ------------- |
| S1  | Création du cahier des charges|
| S2  | Initialisation du MVP#01  |
