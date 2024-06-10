# Liste des fonctionnalités de la version 3

# Les améliorations de fonctionnalités

## 1\. Tirer : Fusil et Bazooka

### Description

Permet au joueur de tirer avec un bazooka et un fusil d'assault, causant ainsi des dégâts à l'impact et pouvant détruire le terrain

### Spécifications

- Fonctionne avec le système de visée
- Voir le projectile se déplacer
- Fusil d'assault
  * Munitions illimités
  * Dégâts à l'impact sur le joueur adverse : 5 hp par balles sur le joueur
  * Destruction du terrain : 2\*2 Tiles / moitié de la taille du wormie
- Bazooka
  * Munitions limité : 10 munitions
  * Dégâts à l'impact sur le joueur adverse : 40 hp par roquette
  * Destruction du terrain : 2\*2 Tiles \* la taille du wormie
- Ajout des armes à l'inventaire et à la roue des armes du wormie

### Contraintes

- Cadence
  * Fusil d'assault = rapide
    * Cooldown = 100 ms (0.1 s)
  * Bazooka = très lent
    * Cooldown = 1 s

### Maquette

#### Fusil d'assault

#### ![image.png](uploads/763a3fdcde939691b96472b474630ba3/image.png)Bazooka

![image.png](uploads/45376165e27efb382b92fda107aeb4e9/image.png)

## 2\. Mise à jour du HUD (UI)

### Description

Améliore le HUD pour afficher la barre de bouclier (initialisé à 0) et le nombre actuel de munitions restantes du bazooka.

### Spécifications

- Affichage en temps réel des informations.
- Positionnée en bas de l'écran en permanence (en bas gauche/droite de l'écran)
- Inclus dans les couches de terrains (couche à part pour ça : impossible à acccéder pour le joueur et les balles)

### Contraintes

- Doit être visible mais non obstruant.
- Compatible avec toutes les résolutions d'écran. (ratio par rapport à l'écran)

### Maquette

![image.png](uploads/ed71f658f33be0d1667ec3793680365d/image.png)

## 3\. Mise à jour de la map du jeu (ajout de rocher à taille variables)

### Description

Ajouter des rochers indestructible sur la map

### Spécifications

- Tailles et formes pouvant varier
- Position aléatoire sur la map
- Limite du nombre de rochers pouvant être fixée au préalable

### Contraintes

- Indestructibles

### Maquette

![image.png](uploads/8eb8bcadefdcccc8334202081e777b63/image.png)

# Les nouvelles fonctionnalités

## 1\. Apparition / Récupération des Power up

### Description

Apparition aléatoire des Power-Up et la possibilité pour les joueurs de les récupérer.

### Spécifications

- Bouclier : ajoute 25% points de bouclier (max 100)
- maxHealth : redonne toute la vie
- miniHealth : redonne 25% points de vie (max 100)
- Munition : redonne 1 munitions de bazooka
- Apparition aléatoire sur la map

### Contraintes

- Un intervalle de temps entre chaque apparition d'un nouveau Power-Up

### Maquette

## 2\. Ajout du grappin

### Description

Ajout d'un grappin comme mécanique de mouvement.

### Spécifications

- trajectoire linéaire (pas de balancement).
- Pas de limite de distance
- peut équiper n'importe quelle arme/outil en même temps

### Maquette

![image.png](uploads/0c6970a309f2cc84232d920e9eaaff06/image.png)

## 3\. Salon / Paramétrage de la partie

### Description

Ajout d'une scène jouée entre le menu et le jeu en lui-même. Cette scène sera un salon de partie pour la configurer.

### Spécifications

- Choix des couleurs des wormies
- Configuration \*

## 4\. Ajout d'un deuxième joueur

### Description

Ajout d'un deuxième joueur contrôlable avec une manette

## 5\. Gestion des manettes

### Description

Implémentation de la gestion des manettes pour contrôler le 2ème joueur

### Spécifications

- Contrôles : 
  * Joystick gauche pour se déplacer
  * Joystick droit pour viser
  * Croix directionnelle pour changer d'arme
  * gachette droite pour tirer/creuser
  * gachette gauche pour remmettre du terrain  
  * bouton B pour lancer le grappin

## 6\. Ajout de l'eau

### Description

Ajout d'un système d'eau mortelle pour les wormies. L'eau apparait au début de la partie en bas de la map et ne fera que monter avec l'avancement des joueurs 

## 7\. Ajout des bruitages

### Description

Ajout de bruitages dans le jeu

### Spécifications

- Pour : 
  * les impacts de
    * révolver
    * fusil d'assault
    * bazooka
  * creuser et remettre la terre
  * se déplacer
  * sauter
  * mourir
  * réapparaître/apparaître
  * ramasser un power-up