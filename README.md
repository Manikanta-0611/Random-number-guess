# Guess the Number

![Find it in seven guesses · Browser game](docs/cover.svg)

Can you find a hidden integer between **1 and 100** in seven guesses? The game picks a number when you open the page, gives a hint after each guess, and counts your attempts. Seven is a challenge you can set yourself. The game lets you keep playing.

## Play a round

Open [Random number game/index.html](Random%20number%20game/index.html) in a browser after downloading the repository. Enter a whole number and press **Submit**. Refresh the page to start over.

Here’s one possible round with **73** as the hidden number.

| Guess | Hint | Remaining range |
| ---: | --- | --- |
| 50 | Too low | 51–100 |
| 75 | Too high | 51–74 |
| 63 | Too low | 64–74 |
| 73 | Correct | Solved in 4 attempts |

**Strategy** · Guess near the midpoint of the remaining range. Each hint rules out roughly half of the possibilities.

## Inside the game

[script.js](Random%20number%20game/script.js) chooses the target with `Math.floor(Math.random() * 100) + 1`. The `checkGuess()` function reads the input with `parseInt`, skips empty or out-of-range guesses, and updates the message and counter in the page. [style.css](Random%20number%20game/style.css) controls the game layout.

Everything runs in the browser. There are no dependencies to install.
