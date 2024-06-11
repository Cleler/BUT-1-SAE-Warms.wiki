```plantuml
class Game {
    +Game(int width, int height, QWidget *parent = nullptr)
    +~Game()
}

class GameWidget {
    +GameWidget(int width, int height, QWidget *parent = nullptr)
    +~GameWidget()
    +victory(Player winner)
}

class Gui {
    +Gui(QWidget *parent = nullptr)
    +~Gui()
    +startGame()
}

class Menu {
    +Menu(QWidget *parent = nullptr)
    +~Menu()
    +playClicked()
    +exitClicked()
}

class Player {
    +Player(int startX, int startY, const QPixmap& playerImageLeft, const QPixmap& playerImageRight, int life)
    +void moveLeft(Terrain &terrain)
    +void moveRight(Terrain &terrain)
    +void jump()
    +void applyGravity(int groundHeight, Terrain &terrain)
    +bool checkTerrainCollision(int newX, int newY, Terrain &terrain)
    +void setOnGround(bool onGround)
    +void draw(QPainter &painter)
    +void erase(Terrain &terrain, Player &ennemi)
    +void takingDamage(int damage, Player &ennemi, Terrain &terrain)
    +void die(Player &ennemi)
    +void respawn(Player &ennemi, Terrain &terrain)
}

class Terrain {
    +Terrain(int width, int height)
    +void initialize()
    +void clearAreaForPlayer(int playerX, int playerY)
    +void draw(QPainter &painter)
    +void drawForeground(QPainter &painter, const QPixmap &foregroundImage)
    +void mineTiles(int centerX, int centerY, int radius)
    +void placeTiles(int centerX, int centerY, int radius, int playerX, int playerY, int playerWidth, int playerHeight, int enemyX, int enemyY)
    +bool isTileSolid(int x, int y)
    +bool checkCollision(int x, int y)
}

class Water {
    +Water(int width, int height)
    +void initialize()
    +void update()
    +void draw(QPainter &painter)
    +bool isPlayerInWater(int playerX, int playerY, int playerWidth, int playerHeight)
    +bool shouldApplyDamage()
}

class Weapon {
    +void useLeftClick(Terrain &terrain, int mouseX, int mouseY, Player &player, Player &dummy)
    +void useRightClick(Terrain &terrain, int mouseX, int mouseY, Player &player, Player &dummy)
}

class Pickaxe {
    +Pickaxe()
    +void useLeftClick(Terrain &terrain, int mouseX, int mouseY, Player &player, Player &dummy)
    +void useRightClick(Terrain &terrain, int mouseX, int mouseY, Player &player, Player &dummy)
}

class Revolver {
    +Revolver()
    +void useLeftClick(Terrain &terrain, int mouseX, int mouseY, Player &shooter, Player &target)
    +void useRightClick(Terrain &terrain, int mouseX, int mouseY, Player &shooter, Player &target)
    +void updateBullets(Terrain &terrain, Player &player, Player &dummy)
    +void drawBullets(QPainter &painter)
}

class UI {
    +UI(QWidget *parent = nullptr)
    +void updatePlayerInfo(const Player &player, const Player &dummy)
}

Game *-- GameWidget
Gui *-- Game
Gui *-- Menu
Menu -> Gui : signals playClicked(), exitClicked()
GameWidget *-- Player
GameWidget *-- Terrain
GameWidget *-- Weapon
GameWidget *-- Pickaxe
GameWidget *-- Revolver
GameWidget *-- Water
GameWidget *-- UI

```
