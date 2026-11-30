[Português](README.md) | **English**

# Console games in C

<p><img alt="C11" src="https://img.shields.io/badge/language-C11-00599C?style=flat-square&labelColor=1B2632&logo=c&logoColor=white"></p>

Two terminal games in plain C, made in a pair for the Algorithms 1 and 2 courses to practice loops, conditionals, strings and random numbers. I wrote the Horse Race and my classmate wrote the Hangman.

## The games

- **Horse Race**: you pick one of 3 horses and the distance (20, 35 or 50); every round each horse moves 1 to 3 spaces until one crosses the line. The win count stays on screen between games, with colors in the terminal.
- **Hangman**: guess the word with a limited number of tries, with the gallows drawing updated after each miss.

The games are in Portuguese.

Tech: C | standard library (stdio, stdlib, string, time)

## How to run

**Horse Race**
```bash
gcc c-console-games/horse-race/corridadecavalos.c -o horse-race
./horse-race
```

**Hangman**
```bash
gcc c-console-games/hangman/jogodaforca.c -o hangman
./hangman
```

## Structure

```text
c-console-games/
|-- horse-race/
|   `-- corridadecavalos.c
`-- hangman/
    `-- jogodaforca.c
```

Horse Race made by [Daniel Augusto Silva](https://github.com/danidds07).
