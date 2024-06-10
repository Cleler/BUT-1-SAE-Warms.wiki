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

## 3\. Mise à jour de la map du jeu (ajout de rocher variables)

### Description

Ajouter des rochers indestructible sur la map

### Spécifications

- Options: Jouer, Quitter
- Design cohérent avec le reste du jeu. (Pixel art). Correspond à la maquette

### Contraintes

- Seulement à la souris pour l'instant

### Maquette

## 3\. Menu du jeu

### Description

Créer un menu principal pour naviguer entre les options de jeu.

### Spécifications

- Options: Jouer, Quitter
- Design cohérent avec le reste du jeu. (Pixel art). Correspond à la maquette

### Contraintes

- Seulement à la souris pour l'instant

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

## 5\. Mourir / Réapparaître

### Description

Possibilité de mourir sous les coups de feu et de réapparaître tant qu'il te reste des vies

### Spécifications

- Vie à 0 = Mort
  * Animation de disparition
- Réapparition
  * A une certaine distance du joueur adverse :
    * Position x : Au moins la moitié de la longueur du terrain de distance entre les adversaires
    * Position y : Au moins la moitié de la hauteur du terrain de distance entre les adversaires (ne comprend pas la hauteur des interfaces de stats = Impossibilité d'apparaitre dans le trou entre les interfaces de stats)

### Contraintes

- Il doit rester des vies pour réapparaître

## 6\. Ajout d'un mannequin immobile

### Description

Ajout d'un mannequin immobile pour tester les fonctionnalités

### Spécifications

- Immobile
- Tire en continu avec la seule arme disponible (le révolver)
- Vise automatiquement le joueur contrôlé

### Contraintes

- Ne peut pas bouger et n'est pas contrôlé à l'aide d'une manette

## 7\. Viser

### Description

Permet au joueur de viser

### Spécifications

- à la souris pour l'instant
- Même système de visée pour toutes les armes et la pioche

### Contraintes

- Doit pouvoir se déplacer et viser en même temps