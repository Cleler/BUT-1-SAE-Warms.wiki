# Liste des fonctionnalités de la version 1

### Maquette Globale :

![image.png](uploads/ce679ce63cdbbab5cbf1edff68e9f454/image.png)

## 1\. Détruire du terrain (Pioche)

### Description

Permet au joueur de détruire le terrain devant lui en utilisant une pioche.

### Spécifications

- radius de 1,5 fois la taille du wormie
- Zone de diamètre de 1,5 fois la taille du wormie à partir de la zone d'impact la plus proche du joueur
- Centre de la zone d'impact est situé à la même position que le viseur

### Contraintes

- Doit avoir la pioche en main

### Maquette

![image.png](uploads/1e518f030f4ac66989a929ad9a8a2f13/image.png)

## 2\. Se Déplacer

### Description

Permet au joueur de se déplacer horizontalement et de sauter.

### Spécifications

- Contrôle à la manette (joystick gauche)
- Animation de marche/saut
- Gestion des collisions avec les obstacles et le terrain.
- Possibilité de se déplacer en l'air

### Contraintes

- Doit être arrêter par les collisions

### Maquette

![image.png](uploads/b517f4e27a0a24e6ae330277307ab26f/image.png)

## 3\. Chuter/gravité

### Description

Gérer la chute du joueur lorsqu'il tombe d'une plateforme ou d'une hauteur.

### Spécifications

- Pas de dégâts de chute
- Peux se déplacer en l'air (mais pas re sauter)
- Le terrain n'est pas soumis à la gravité

## 4\. Apparaître

### Description

Gére l'apparition initiale

### Spécifications

- Positionnement correct sur le terrain
- Apparition aléatoire sur le terrain
- Initialisation des états pertinents (santé, munitions, etc.).

### Contraintes

- Temps de réapparition configurable. (2sec après la mort de base)
- Points de réapparition sécurisés. (Loin de l'ennemi, terrain creusé pour lui si besoin)

### Maquette

![image.png](uploads/9b280bc7c42427b282e3102b859e1c71/image.png)

## 5\. Ajout de la Map

### Description

Crée la Map derrière 

### Spécifications

- Positionnement correct sur le terrain
- Apparition aléatoire sur le terrain
- Initialisation des états pertinents (santé, munitions, etc.).

### Contraintes

- Temps de réapparition configurable. (2sec après la mort de base)
- Points de réapparition sécurisés. (Loin de l'ennemi, terrain creusé pour lui si besoin)

### Maquette

# Version 2

## 1\. Tirer : revolver

### Description

Permet au joueur de tirer avec un pistolet, causant des dégâts et détruire le terrain

### Spécifications

- Marche avec le système de visée
- Voir la balle se déplacer
- Dégâts 15 hp par balles sur le joueur
- Destruction du terrain (2\*2 Tiles/ moitié de la taille du wormie)

### Contraintes

- Cooldown de 1,5 sec

## 6\. Création du User Interface (score, barre de vie, ratio mort/élimination)

### Description

Développer une interface utilisateur affichant le score, la barre de vie et le ratio mort/élimination.

### Spécifications

- Affichage en temps réel des informations.
- Positionnée en bas de l'écran en permanence ( en bas gauche/droite de l'écran)

### Contraintes

- Doit être visible mais non obstruant.
- Compatible avec toutes les résolutions d'écran. (ratio par rapport à l'écran)

## 7\. Menu du jeu

### Description

Créer un menu principal pour naviguer entre les options de jeu.

### Spécifications

- Options: Jouer, quitter
- Design cohérent avec le reste du jeu. (Pixel art)

### Contraintes

- Compatibilité avec les contrôles du jeu. (Manette)

## 8\. Remettre du terrain

### Description

Permettre de remettre du terrain détruit avec la pioche.

### Spécifications

- Doit avoir la pioche équipée
- Mise à jour de l'état du terrain.

### Contraintes

- Cooldown de 1sec

## 9\. Viser

### Description

Permet au joueur de viser

### Spécifications

- Controle à la manette (joystick droite)
- Système de visée : cercle autour du joueur invisible, sur lequel se trouve le viseur

### Contraintes

- Doit pouvoir se déplacer et viser en même temps

## 10\. Map

### Description

Création de la map en Pixel Art

### Spécifications

- Map adapter à la taille de l'écran
- Tiles de ... pixels

### Contraintes

- Tiles optimiser même lors de la destruction