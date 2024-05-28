# Version 1

```mermaid
classDiagram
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
        +useWeapon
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

    Game "1" -- "2" Player
    Player "1" -- "1" Terrain
    Player "1" -- "1" Pickaxe
    Game "1" -- "1" GravitySystem
```

# Version 2
```mermaid
classDiagram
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

    class GravitySystem {
        +applyGravity(Player)
    }

    Game "1" -- "2" Player
    Player "1" -- "1" Terrain
    Player "1" -- "1" Pickaxe
    Player "1" -- "many" Weapon
    Weapon <|-- Revolver
    Game "1" -- "1" HUD
    Game "1" -- "1" MainMenu
    Game "1" -- "1" GravitySystem

```


# Version 3
```mermaid
classDiagram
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


# Version 4 
```mermaid
classDiagram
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

    class AudioSettings {
        +int volume
        +bool mute
        +adjustVolume()
        +toggleMute()
    }

    class VideoSettings {
        +QString resolution
        +QString graphicsQuality
        +adjustResolution()
        +adjustGraphicsQuality()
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
    MainMenu "1" -- "1" Settings
    Settings "1" -- "1" AudioSettings
    Settings "1" -- "1" VideoSettings
    Bazooka "1" -- "many" BazookaBullet
```


