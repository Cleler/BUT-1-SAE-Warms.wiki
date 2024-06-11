```plantuml
@startuml

class Game {
}
class GameWidget {
}
class Gui {
}
class Menu {
}
class Pickaxe {
}
class Player {
}
class Revolver {
}
class Terrain {
}
class Ui {
}
class Water {
}
class Weapon {
}

Game -- GameWidget
Game -- Player
Game -- Terrain
Game -- Water
Game -- Weapon
GameWidget -- Gui
Gui -- Ui
Menu -- Ui
Player -- Weapon
Weapon -- Revolver
Weapon -- Pickaxe

```