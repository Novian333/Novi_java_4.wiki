# DOOM 1.0 — Dragon Wars

Welcome to the Novi_java_4 Wiki!

## About the project

Dragon Wars is my Warsim Evolved project for Java Assignment 4 at triOS College.

It takes the warriors and equipment from my Java Assignment 3 console game and transforms them into an interactive browser-based campaign with three encounters.

## Start a campaign

1. Open the main project folder in VS Code.
2. Install the Live Server extension if necessary.
3. Right-click `game/index.html`.
4. Select **Open with Live Server**.
5. Choose a warrior, a weapon, and armour.
6. Start your campaign.

The game uses JavaScript ES modules and requires an HTTP server, such as Live Server, instead of opening the HTML file directly.

Use the music button in the top bar to enable the arcade soundtrack and sound effects.

## Choose a warrior

| Warrior | Style | Special |
| --- | --- | --- |
| Dragon Knight | Balanced fighter with high defence | Shieldbreaker |
| Dragon Orc | High health and strength | Savage Fury |
| Ice Dragon | High dexterity and luck | Freeze |

## Take your turn

- **Quick Attack:** Favours accuracy.
- **Heavy Strike:** Trades accuracy for damage.
- **Defend:** Reduces damage from the next enemy hit.
- **Healing Potion:** Restores up to 38 health. Each campaign starts with two potions.
- **Special Attack:** Activates the warrior's unique ability with a two-turn recharge.

If Freeze hits an enemy that survives, the enemy skips its next turn. A missed attack gives the enemy its usual turn.

## Campaign progression

Defeating enemies grants gold and XP.

The campaign contains three encounters:

1. Ashen Wyrmling
2. Doom Orc
3. Ember Drake — Final Boss

Defeat the Ember Drake to win the campaign.

Select **Play Again** after a result to start a new campaign.

## Technologies used

- HTML5
- CSS3
- JavaScript ES modules
- Object-oriented programming
- Java
- Git and GitHub
- Visual Studio Code

## Source code

- `game/` — Browser-based game.
- `game/css/app.css` — Game styling.
- `game/js/app.js` — Main JavaScript entry point.
- `java-original/` — Original Assignment 3 Java source.
- `README.md` — Project documentation.
- `CODE_GUIDE.md` — Code documentation.

## GitHub repository

[Dragon Wars — Assignment 4](https://github.com/Novian333/Novi_java_4)

## Author

Noviantoro Hadiwibowo

triOS College — Mobile Web Developer

Java Assignment 4 — Warsim Evolved
