# Shrooms

A two-player, turn-based tile game that runs in the browser. Players take turns moving across a
10 × 10 board, pick up weapons along the way and fight when they meet. It was written in 2018 with
plain JavaScript, the HTML5 canvas and jQuery, without a framework or build step.

## How to play

1. Clone or download the repository.
2. Open `index.html` in a browser and press **New Game**.

The game console on the page explains each step as you play.

| Key | Action |
|---|---|
| Arrow keys | Move |
| `A` | Attack an adjacent enemy |
| `Q` | End your turn |

## Rules

- On each turn a player moves one to three squares, horizontally or vertically, then ends the turn
  with `Q`. Bushes, placed at random on every new board, block the way.
- Walking over a weapon picks it up and drops the current one in its place. There are four, from
  weakest to strongest: balloon, bat, ball and bomb.
- Next to the enemy, a player can attack once per turn. Every attack has a 50% chance to miss.
- A player who doesn't attack is defending: they take half damage until their next turn. Attacking
  ends defend mode.
- Both players start with 100 life points. The first to reach 0 loses.

## How it's built

```text
index.html         the page, the canvas and the game console
game_logic.js      board generation, players, weapons, turns, movement and combat
game_dom_gui.js    drawing the board on an 800 × 800 canvas and the console text
style.css          layout and console styling
assets/            board, bush, player and weapon images
```

The game logic uses constructor functions (`Board`, `Gun`, `Player`) and keeps the board as a grid
that the canvas layer redraws after every move.
