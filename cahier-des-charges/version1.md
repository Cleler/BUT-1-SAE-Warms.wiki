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

Crée la Map derrière la destruction de terrain

### Spécifications

- Pas de collision, c'est un simple background
- Prend la même taille que le terrain
- Purement visuel
- Variations de visuel dans la terre

## 6\. Viser

### Description

Permet au joueur de viser

### Spécifications

- Controle à la manette (joystick droite)
- Système de visée : cercle invisible autour du joueur, sur lequel se déplace le viseur
- Même système de visée pour toutes les armes et la pioche

### Contraintes

- Doit pouvoir se déplacer et viser en même temps

## 7\. Gestion des manettes

### Description

Permet au joueur d'utiliser les touches et joysticks d'une manette Xbox pour jouer 

### Spécifications

- Controle à la manette : 
  * Joystick gauche : Se déplacer
  * Joystick droit : Viser
  * Gachêtte droite : Tirer / Creuser
  * Touche : Sauter