# Version 1

```plantuml
class Game {
    +start()
    +end()
}

class Player {
    +QString name
    +int health
    +int lives
    +move()
    +jump()
    +die()
    +respawn()
    +useWeapon()
}

class Pickaxe {
    +swing()
    +repair()
}

class Terrain {
    +destroy()
    +rebuild()
}

class GravitySystem {
    +applyGravity(Player)
}

Game -- Player
Player -- Terrain
Player -- Pickaxe
Game -- GravitySystem

```

**Le diagramme de classe de la Version 1 représente la structure de base du jeu. Cette version se concentre sur les fonctionnalités de base comme le mouvement, la gravité et l'interaction avec le terrain.**

# Version 2

```plantuml
class Game {
    +start()
    +end()
}

class Player {
    +QString name
    +int health
    +int lives
    +move()
    +jump()
    +die()
    +respawn()
    +useWeapon()
}

class Weapon {
    +QString name
    +int damage
    +float cooldown
    +fire()
}

class Revolver {
    +fire()
}

class Pickaxe {
    +swing()
    +destroyTerrain()
}

class Terrain {
    +destroy()
    +rebuild()
}

class HUD {
    +int score
    +int health
    +int lives
    +int ammo
    +display()
}

class MainMenu {
    +startGame()
    +quitGame()
    +accessSettings()
}

class GravitySystem {
    +applyGravity(Player)
}

Game -- Player
Player -- Terrain
Player -- Pickaxe
Player -- Weapon
Weapon <|-- Revolver
Game -- HUD
Game -- MainMenu
Game -- GravitySystem


```

**La Version 2 introduit des interactions plus détaillées et de nouveaux composants comme le HUD, le MainMenu et les Weapon. La structure du jeu est enrichie, permettant aux joueurs d'interagir avec l'environnement.**

# Version 3

```plantuml
class Game {
    +start()
    +end()
}

class Player {
    +QString name
    +int health
    +int lives
    +move()
    +jump()
    +die()
    +respawn()
    +useWeapon()
}

class Weapon {
    +QString name
    +int damage
    +float cooldown
    +fire()
}

class Revolver {
    +fire()
}

class AssaultRifle {
    +fire()
}

class Bazooka {
    +int ammo
    +fire()
    +reload()
}

class Pickaxe {
    +swing()
    +destroyTerrain()
    +repairTerrain()
}

class GrapplingHook {
    +grapple()
}

class Terrain {
    +destroy()
    +rebuild()
}

class PowerUp {
    +QString type
    +apply()
}

class HUD {
    +int score
    +int health
    +int lives
    +int ammo
    +display()
}

class MainMenu {
    +startGame()
    +quitGame()
    +accessSettings()
}

class GameSettingsMenu {
    +adjustLife()
    +adjustLives()
    +adjustAmmo()
    +adjustPowerUpStats()
    +adjustImpactZones()
}

class GameSettings {
    +int wormLife
    +int numLives
    +int ammo
    +adjustSettings()
}

class GravitySystem {
    +applyGravity(Player)
    +applyGravity(BazookaBullet)
}

class BazookaBullet {
    +int damage
    +move()
}

Game -- Player
Player -- Terrain
Player -- Pickaxe
Player -- Weapon
Weapon <|-- Revolver
Weapon <|-- AssaultRifle
Weapon <|-- Bazooka
Player -- GrapplingHook
Player -- PowerUp
PowerUp <|-- MaxHealth
PowerUp <|-- Shield
PowerUp <|-- Ammo
Game -- HUD
Game -- MainMenu
Game -- GameSettingsMenu
Game -- GravitySystem
GameSettingsMenu -- GameSettings
Bazooka -- BazookaBullet

```

**La Version 3 développe davantage la conception du jeu avec des classes et des méthodes supplémentaires. De nouveaux éléments incluent les PowerUp, le grappin et des armes spécialisées comme le Bazooka.**

# Version 4

```plantuml
class Game {
    +start()
    +end()
}

class Player {
    +QString name
    +int health
    +int lives
    +move()
    +jump()
    +die()
    +respawn()
    +useWeapon()
}

class Weapon {
    +QString name
    +int damage
    +float cooldown
    +fire()
}

class Revolver {
    +fire()
}

class AssaultRifle {
    +fire()
}

class Bazooka {
    +int ammo
    +fire()
    +reload()
}

class Pickaxe {
    +swing()
    +destroyTerrain()
    +repairTerrain()
}

class GrapplingHook {
    +grapple()
}

class Terrain {
    +destroy()
    +rebuild()
}

class PowerUp {
    +QString type
    +apply()
}

class HUD {
    +int score
    +int health
    +int lives
    +int ammo
    +display()
}

class MainMenu {
    +startGame()
    +quitGame()
    +accessSettings()
}

class GameSettingsMenu {
    +adjustLife()
    +adjustLives()
    +adjustAmmo()
    +adjustPowerUpStats()
    +adjustImpactZones()
}

class GameSettings {
    +int wormLife
    +int numLives
    +int ammo
    +adjustSettings()
}

class GravitySystem {
    +applyGravity(Player)
    +applyGravity(BazookaBullet)
}

class BazookaBullet {
    +int damage
    +move()
}

Game -- Player
Player -- Terrain
Player -- Pickaxe
Player -- Weapon
Weapon <|-- Revolver
Weapon <|-- AssaultRifle
Weapon <|-- Bazooka
Player -- GrapplingHook
Player -- PowerUp
PowerUp <|-- MaxHealth
PowerUp <|-- Shield
PowerUp <|-- Ammo
Game -- HUD
Game -- MainMenu
Game -- GameSettingsMenu
Game -- GravitySystem
GameSettingsMenu -- GameSettings
Bazooka -- BazookaBullet
MainMenu -- Settings


```

**La Version 4 ajoute des paramètres et des options de personnalisation complètes. Cette version reflète une structure de jeu bien équilibrée et complète, et des mécaniques de jeu améliorées.**

````markdown
# Version 3
```plantuml
class Game {
    +start()
    +end()
}

class Player {
    +QString name
    +int health
    +int lives
    +move()
    +jump()
    +die()
    +respawn()
    +useWeapon()
}

class Weapon {
    +QString name
    +int damage
    +float cooldown
    +fire()
}

class Revolver {
    +fire()
}

class AssaultRifle {
    +fire()
}

class Bazooka {
    +int ammo
    +fire()
    +reload()
}

class Pickaxe {
    +swing()
    +destroyTerrain()
    +repairTerrain()
}

class GrapplingHook {
    +grapple()
}

class Terrain {
    +destroy()
    +rebuild()
}

class PowerUp {
    +QString type
    +apply()
}

class HUD{
    +int score
    +int health
    +int lives
    +int ammo
    +display()
}

class MainMenu{
    +startGame()
    +quitGame()
    +accessSettings()
}

class GameSettingsMenu{
    +adjustLife()
    +adjustLives()
    +adjustAmmo()
    +adjustPowerUpStats()
    +adjustImpactZones()
}

class GameSettings {
    +int wormLife
    +int numLives
    +int ammo
    +adjustSettings()
}

class GravitySystem {
    +applyGravity(Player)
    +applyGravity(BazookaBullet)
}

class BazookaBullet {
    +int damage
    +move()
}

Game "1" -- "2" Player
Player "1" -- "1" Terrain
Player "1" -- "1" Pickaxe
Player "1" -- "many" Weapon
Weapon <|-- Revolver
Weapon <|-- AssaultRifle
Weapon <|-- Bazooka
Player "1" -- "1" GrapplingHook
Player "many" -- "many" PowerUp
PowerUp <|-- MaxHealth
PowerUp <|-- Shield
PowerUp <|-- Ammo
Game "1" -- "1" HUD
Game "1" -- "1" MainMenu
Game "1" -- "1" GameSettingsMenu
Game "1" -- "1" GravitySystem
GameSettingsMenu "1" -- "1" GameSettings
Bazooka "1" -- "many" BazookaBullet

```


**La Version 3 développe davantage la conception du jeu avec des classes et des méthodes supplémentaires. De nouveaux éléments incluent les PowerUp, le grappin et des armes spécialisées comme le Bazooka.**

# Version 4 
```plantuml
class Game {
    +start()
    +end()
}

class Player {
    +QString name
    +int health
    +int lives
    +move()
    +jump()
    +die()
    +respawn()
    +useWeapon()
}

class Weapon {
    +QString name
    +int damage
    +float cooldown
    +fire()
}

class Revolver {
    +fire()
}

class AssaultRifle {
    +fire()
}

class Bazooka {
    +int ammo
    +fire()
    +reload()
}

class Pickaxe {
    +swing()
    +destroyTerrain()
    +repairTerrain()
}

class GrapplingHook {
    +grapple()
}

class Terrain {
    +destroy()
    +rebuild()
}

class PowerUp {
    +QString type
    +apply()
}

class HUD{
    +int score
    +int health
    +int lives
    +int ammo
    +display()
}

class MainMenu{
    +startGame()
    +quitGame()
    +accessSettings()
}

class GameSettingsMenu{
    +adjustLife()
    +adjustLives()
    +adjustAmmo()
    +adjustPowerUpStats()
    +adjustImpactZones()
}

class GameSettings {
    +int wormLife
    +int numLives
    +int ammo
    +adjustSettings()
}

class GravitySystem {
    +applyGravity(Player)
    +applyGravity(BazookaBullet)
}

class BazookaBullet {
    +int damage
    +move()
}

Game "1" -- "2" Player
Player "1" -- "1" Terrain
Player "1" -- "1" Pickaxe
Player "1" -- "many" Weapon
Weapon <|-- Revolver
Weapon <|-- AssaultRifle
Weapon <|-- Bazooka
Player "1" -- "1" GrapplingHook
Player "many" -- "many" PowerUp
PowerUp <|-- MaxHealth
PowerUp <|-- Shield
PowerUp <|-- Ammo
Game "1" -- "1" HUD
Game "1" -- "1" MainMenu
Game "1" -- "1" GameSettingsMenu
Game "1" -- "1" GravitySystem
GameSettingsMenu "1" -- "1" GameSettings
Bazooka "1" -- "many" BazookaBullet
````