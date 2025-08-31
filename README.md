# Battleships game
This is an implementation of a well-known board game which allows users to play online.

## Key Requirements
+ Game menu
+ A grid-based interface for placing and guessing the location of ships
+ Tracking hits, misses, and determining the winner
+ Multiplayer
+ Playing against the computer
+ Viewing game history
+ Creating a rating table

## Non-Functional Requirements
+ Interface Language: EN
+ Technologies: Razor Pages, ASP.NET Core, Entity Framework
+ Software requirements to run the program: OS Windows/Linux/macOS, .NET Core, DB PostgreSQL 15
+ Security Requirements: Password encryption, connection to the server via HTTPS

## Implementation
For details on how it looks like, interface, and application presentation refer to [./Docs](./Docs/) folder. For instance, [./Docs/wireframes.pdf](./Docs/wireframes.pdf) contains wireframe (visual interface of the application and its capabilites); [./Docs/presentation.pdf](./Docs/presentation.pdf) contains application presentation slides (in Ukrainian).

### Application architecture
![application_architecture](./Docs/ApplicationArchitecture.png)

### ER diagram
![ER_diagram](./Docs/ER_diagram.png)

### UML diagram
![UML_diagram](./Docs/UML_diagram.png)



## Similar Programs / Competitors
### Sea Battle and Sea Battle 2
Advantages:
+ The most popular game implementation.

Disadvantages: 
+ No PC version, not an Open Source solution.

### battleship-game.org
Advantages:
+ Has a chat feature

Disadvantages:
+ No rating table
+ No game history

### papergames.io/en/battleship
Advantages:
+ Has sound effects


### Team
+ Klymovych Denys
+ Androshchuk Stanislav
+ Andrusiak Roman
+ Revera Yaroslav
