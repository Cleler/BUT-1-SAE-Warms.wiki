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