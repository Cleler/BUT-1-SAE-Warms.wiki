# Version 2

## 1\. Tirer : Revolver

### Description

Permet au joueur de tirer avec un revolver (pistolet), causant des dégâts et pouvant détruire le terrain

### Spécifications

- Fonctionne avec le système de visée
- Voir la balle se déplacer
- Dégâts à l'impact sur le joueur adverse : 15 hp par balles sur le joueur
- Munitions illimités
- Destruction du terrain : 2\*2 Tiles / moitié de la taille du wormie

### Contraintes

- Cadence lente : Cooldown de 1,5 sec
- Contenance du chargeur : 8 balles

### Maquette

![image.png](uploads/677002f6be76dc90601f554cbdfa75ae/image.png)

## 2\. Création du User Interface (score, barre de vie, ratio mort/élimination)

### Description

Développer une interface utilisateur affichant le score, la barre de vie et le ratio mort/élimination.

### Spécifications

- Affichage en temps réel des informations.
- Positionnée en bas de l'écran en permanence (en bas gauche/droite de l'écran)
- Inclus dans les couches de terrains (couche à part pour ça : impossible à acccéder pour le joueur et les balles)

### Contraintes

- Doit être visible mais non obstruant.
- Compatible avec toutes les résolutions d'écran. (ratio par rapport à l'écran)

### Maquette

![image.png](uploads/cc6cc0453fa8e4c43a94aaec25c36423/image.png)

## 3\. Menu du jeu

### Description

Créer un menu principal pour naviguer entre les options de jeu.

### Spécifications

- Options: Jouer, Quitter
- Design cohérent avec le reste du jeu. (Pixel art). Correspond à la maquette

### Contraintes

- Compatibilité avec les contrôles du jeu. (Manette pour se déplacer dans le menu : Joystick ou flèche directionnelle)

### Maquette

![image.png](uploads/ef7e911043d36d8155305049ec9f7507/image.png)

## 4\. Remettre du terrain

### Description

Permettre de remettre du terrain détruit avec la pioche.

### Spécifications

- Mise à jour de l'état du terrain.
- Même zone d'impact que pour enlever du terrain

### Contraintes

- Doit avoir la pioche équipée
- Cooldown de 1sec (pour tout de même être vulnérable face aux tirs)

### Maquette

![image.png](uploads/a78698f8b0c15edc99276e8b94df63e3/image.png)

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