# CheeseMongers Project – Wiki

Welcome! 👋  
This wiki documents the Chess project developed for SOFTENG 310.  
It provides setup instructions, current features, and future work for the next group.

# 📑 Contents
- [Project Overview](./Project-Overview)
- [Setup Guide](./Set-Up-Guide)
- [Frontend (Current State)](./Frontend-Implementations)
- [Backend (Current State)](./Backend-Implementations)

# 👥 Contributors

## A1

| Name          | GitHub Handle |
|---------------|---------------|
| Nathan Theron | [@nathantheron](https://github.com/nathantheron) |
| May Thazin    | [@mtha724](https://github.com/mtha724) |
| Yash Ram      | [@yram171](https://github.com/yram171) |
| Taewon Yun    | [@TYforLife](https://github.com/TYforLife) |
| Macy Butler   | [@mbut885](https://github.com/mbut885) |


## A2

| Name          | GitHub Handle | Contribution In A2 |
|---------------|---------------| -------------------|
| Aref Osman    | [@aref-osman](https://github.com/aref-osman) | Reformat of Main Menu, New Asset Generation and Co-Implementing Docker Containerisation |
| Thomas Dickson    | [@hoverth](https://github.com/hoverth) | Refactor & Cleaning up, Implementing Docker Containerisation |
| Steven Huang      | [@ABoCiDeErFoGe](https://github.com/ABoCiDeErFoGe) | Implementation of Timer, Adding Game Context, Implementation of In-Game Menu |
| Brian Huang      | [@bhua74](https://github.com/bhua74) | Implementation of new piece moving mechanics, and valid move calculations |
| Miles Makino-Torrington      | [@Goldenking918](https://github.com/Goldenking918) | Added functionality to the Undo, Redo and Forfeit buttons, and added Checks and Checkmates |
| Hunter Roberts      | [@hunter-roberts](https://github.com/hunter-roberts) | Added the Backend, Online Multiplayer, and Backend Docker Containerisation |

### Refactors
#### Move validation
To validate chess moves, we changed from checking if an individual move is valid in `Referee.ts`, to creating a list of valid moves which a piece can do, using `MoveCalculator.ts`.

By having a list of valid moves for any given piece, it makes it much easier to implement different moving mechanics. Only checking if a move is valid makes creating different moving mechanics (e.g. click to select and move) very difficult. By generating a list of possible moves, it not only allows for very quick checking of if a move is valid, it also makes it easy to implement selection visual cues like those in online chess websites.

Maintaining and updating this new functionality is also much easier. Since the list of valid moves are created based on a piece's position, it would be easy add new functionality that are based on moves.

For example, if functionality for checks and checkmating were to be added, it would be easy to see what pieces attack the opponent king, and what pieces can defend it. This would simply be done by iterating through the list of pieces, then seeing what pieces have the king's tile in their valid moves list, and then checking what pieces can block those lists from including the king's tile.

#### Use of Game Context
In the initial codebase, a file named ChessStore.tsx was created but never utilized. This file was originally intended to serve as the game context, managing global variables and state toggles.

To improve the maintainability and extensibility of the project, the game context has now been properly integrated into the application. Specifically, the turn state is stored as a global variable within the context, rather than being validated locally in each component. This helps improves the maintainabiliy of the code base as the previous approach was more error-prone and may more issues in the future developement. In addition to the turn variable, other state toggles have also been moved into the context. This allows components to conveniently access and update shared states without redundant logic, while ensuring that any state changes are automatically reflected on the frontend.

Looking forward, this structure will simplify the implementation of new features, as the logic for turn computation and state management no longer needs to be redefined within individual components. 