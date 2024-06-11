```plantuml
class Game {
}

class GameWidget {
}

class Gui {
}

class Menu {
}

class Player {
}

class Terrain {
}

class Weapon {
}

class Pickaxe {
}

class Revolver {
}

class Water {
}

class UI {
}

Game --> GameWidget
Gui --> Game
Gui --> Menu
GameWidget --> Player
GameWidget --> Terrain
GameWidget --> Weapon
GameWidget --> Water
GameWidget --> UI
Weapon <|-- Pickaxe
Weapon <|-- Revolver
Menu --> [playClicked]
Menu --> [exitClicked]

```