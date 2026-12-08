**English** · [Magyar](README.hu.md)

# Java assignment: Rock, Paper, Scissors

A console Rock, Paper, Scissors game in Java, written as university coursework in April 2017 and uploaded in July 2017. The course name and the university are not recorded in the repository. The user interface and identifiers are in Hungarian (*Kő, Papír, Olló*).

## What it does

- Asks for the player's full name, exits if it has fewer than two parts, and warns if it starts with a digit.
- The player chooses (k)ő, (p)apír or (o)lló; the computer picks at random.
- Prints the result of each round and running totals of wins, draws and losses.
- Writes the statistics to `statisztika.txt` in the working directory and reads them back after each round.
- A new round starts on any key; `V` exits.

## Design

| Class | Role |
| :-- | :-- |
| `com.kpo.Main` | Entry point, name input and validation, game loop |
| `com.kpo.Jatekter` | Constants for the moves and outcomes |
| `com.kpo.Jatekos` | Human player, reads the move from the keyboard |
| `com.kpo.Ellenfel` | Computer opponent, random move |
| `com.kpo.Mechanizmus` | Round logic, statistics, file I/O |
| `com.kopapirhibakezeles.FelhasznaloiInputHiba` | Custom exception for invalid input |

A class diagram is in `doc/Osztalydiagram.pdf`.

## Layout

```
KoPapirOllo/
├── .idea/                      IntelliJ IDEA project files
└── <project folder>/
    ├── src/                    Java sources
    ├── out/production/         compiled classes (committed)
    ├── doc/Osztalydiagram.pdf  class diagram
    └── statisztika.txt         sample statistics file
```

## Tech

- Java, IntelliJ IDEA project with language level JDK 1.8.
- Standard library only.

## How to run

Open `KoPapirOllo` in IntelliJ IDEA, or build from the command line:

```sh
cd KoPapirOllo/*_BA_KPO
javac -d out/cli src/com/kpo/*.java src/com/kopapirhibakezeles/*.java
java -cp out/cli com.kpo.Main
```

The sources also compile with JDK 21. Run the game in an interactive terminal: it opens several `Scanner` objects on standard input, so piped input does not work.

## Status

Archived coursework. Kept for reference and not maintained.

## Licence

No licence file is included. All rights reserved.

## Author

Armand Viktor Bozsik
