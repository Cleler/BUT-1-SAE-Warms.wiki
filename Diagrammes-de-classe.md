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


