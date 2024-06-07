# Liste des fonctionnalités de la version 2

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

- Cadence lente : Cooldown de 100 ms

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

## 7\. Ajout d'un ennemi (le deuxième joueur)

### Description

Gére l'apparition du deuxième joueur 

### Spécifications

* Positionnement correct sur le terrain
* Apparition definis

## 8\. User interface (barre de vie, ratio, munitions...)

### Description

Développer une interface utilisateur affichant le score, la barre de vie et le ratio mort/élimination.

### Spécifications

* Affichage en temps réel des informations.
* Positionnée en bas de l'écran en permanence ( en bas gauche/droite de l'écran)

### Contraintes

* Doit être visible mais non obstruant.
* Compatible avec toutes les résolutions d'écran. (ratio par rapport à l'écran)