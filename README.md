# Heirs of the Khan (Herdeiros do Khan)

A desktop Java adaptation of the board game **Heirs of the Khan** (*Herdeiros do Khan*), built with **Java Swing** and **Java2D**.

> **Academic Context & Project Status**
> This repository contains the final submission for a **6th-semester Object-Oriented Programming (OOP)** university course project. While the core game loop, graphical interface, design patterns, scoring, and save/load system are playable and functional, **the game is not 100% rule-complete** due to semester time constraints (see [Known Limitations & Unimplemented Features](#known-limitations--unimplemented-features)).

---

## Features Implemented

### Match Setup & Flow
* **2 to 5 Players:** Supports selecting player count, heir assignment (`Tolui`, `Ogedei`, `Chagatai`, `Altani`, `Jochi`), and choosing between the **Default** or **Alternative** Karakorum trading post mode (`InitialSetupFrame`).
* **Two-Step Turn Confirmation:** Players select an action column on their player sheet (`ConfirmColumnButton`) and select reachable board destinations (`ConfirmMoveButton`) before committing actions.
* **Altani's Two Pawns:** Supports switching between Altani's two pawns before confirming the turn's action column.

### Board, Movement & Actions
* **Custom Java2D Rendering:** Board map, pawns, yurts, cities with corner treasures, province tributes, bonus cards, Genghis Khan, vote track, player action sheets, upgrades, and counselor cards are rendered with `Graphics2D.drawImage()`.
* **Graph Pathfinding (BFS):** Shortest-path movement calculation in `Player.findPath()` supporting multi-step movement, node capacity limits (cannot end movement on a full node, can pass through it), **jumping over owned yurts**, and tracking all stops visited during the turn (`turnPath`).
* **Core Board Actions:**
  * **Harvest Tributes:** Collect coins, swords, or yurts from provinces bordering any node visited during the current turn.
  * **Attack & Conquer Cities:** Plunder specific treasure slots from the 4 active cities (1 sword for the first sack in a turn, 2 swords for subsequent sacks); taking the last treasure conquers the city and reveals the next city from the deck.
  * **Build Yurts:** Construct yurts on visited nodes respecting capacity limits (1 for cities, 2 for double stops, and Tolui's exclusive exception in Karakorum).
  * **Move Genghis Khan:** Place the Khan on a Khan province (cascading +1 tribute to the target and neighboring provinces, capped at 3) or move him to the **Upgrades Area** to refill empty upgrade slots and grant empty-slot bonuses (+1 Coin at 2+ empty slots, +1 Sword at 4+ empty slots).
  * **Trading Posts & Bonus Cards:** Trade looted treasures for political votes and claim first-delivery bonus cards (`BonusCardFrame`).

### Player Boards, Upgrades & Counselors
* **Player Action Sheets (`PlayerBoardPanel`):** 4 columns (`RED`, `GREEN`, `YELLOW`, `WHITE`) with activation tokens, virtual turn tributes/treasures, and white-column token recovery.
* **Upgrades Market (`UpgradeMarketFrame`):** 5 fixed market slots + closed deck. Players spend 2 coins to buy upgrades into matching colored columns (stacked bottom-to-top, active from the next turn). Completing a horizontal row across the 3 colored columns grants a **free upgrade** (from the market or closed deck) into the **White** column.
* **Open & Secret Counselors:** 4 Open Counselors revealed per match (automatically checked for completion) and Secret (Private) Counselor drafting (`PrivateCounselorSelectorFrame`) with 3-tier end-of-game mission evaluation.

### End of Match & Persistence
* **End-of-Game Scoring (`WinnerFrame`):** Triggers the final round when all cities are conquered or the vote track reaches the player-count threshold (`10 / 14 / 16 / 17`). Computes final scores combining **political votes**, **regional yurt influence** (including conquered cities and column upgrade multipliers), and **Secret Counselor points**, with options to start a **New Match** or **Exit**.
* **Plain-Text ASCII Save & Load (`GameStateLoader`):** Saves and restores full match state in human-readable US-ASCII `.txt` files using `JFileChooser`. Players can save a match to any directory on their computer with any filename and load it back later at any time. In accordance with course rules, the Save button is automatically enabled only between turns (immediately before the active player begins their turn).

---

## Known Limitations & Unimplemented Features

Because this was developed within an academic semester alongside strict architectural requirements, some rules of the physical board game were left out or simplified:

* **Asymmetric Heir Abilities:** Aside from **Altani** starting with 2 pawns and **Tolui** being allowed to place a yurt in Karakorum, the unique passive/special abilities of **Ogedei**, **Chagatai**, **Jochi**, and Tolui's full adjacent-yurt placement rule are not implemented.
* **`TREASURES` Bonus Card:** The `VOTE`, `SWORDS`, `COINS`, `YURTS`, `MOVEMENT`, and `HANDS` bonus cards are functional, while the `TREASURES` bonus card effect is not yet implemented in `GameData.useBonusCard()`.
* **Open Counselors Persistence:** Save files persist players, pawns, yurts, cities, conquerors, provinces, bonus cards, Khan state, upgrades, and Secret Counselors, but do not yet serialize which 4 Open Counselors were drawn or who claimed them.
* **Setup & Edge-Case Validations:** `InitialSetupFrame` does not block duplicate heir selection across players, and `WinnerFrame` treats tied highest scores as co-winners rather than applying board-game tie-breakers.

---

## Architecture & Design Patterns

The project strictly follows **MVC** plus a dedicated persistence layer (`loader`), enforcing **information hiding** so external packages never directly access domain entities:

* **Package-Private Domain Encapsulation (`model`):** Over 25 domain classes (`Map`, `Player`, `Pawn`, `Node`, `City`, `Province`, `Khan`, `UpgradeMarket`, `Action`, etc.) have default package-private visibility and cannot be instantiated or mutated outside `model`.
* **Singleton:** Used in `Controller`, `GameData`, and `Map` to guarantee a single shared instance of match lifecycle, model state, and board topology.
* **Facade:** `GameData` serves as the sole public entry point into the `model` package, translating primitive/String/Enum calls from `Controller` and `GameStateLoader` into internal domain operations.
* **Observer (Pull Model):** Implemented via `ObservableIF`, `ObserverIF`, and `ObserverEnum`. `GameData` notifies registered Swing views (`BoardPanel`, `ActionSidePanel`, `PlayerBoardPanel`, `PlayerInventoryPanel`, `OpenCounselorFrame`, `UpgradeMarketFrame`, `BonusCardFrame`, `ConfirmColumnButton`, `ConfirmMoveButton`) whenever match state changes.
* **Command:** Player actions implement `GameAction` (`MovementAction`, `YurtAction`, `SackAction`, `TradeAction`, `TributeAction`, `KhanAction`) and are executed through `Action`.
* **Template Method:** `Node` and `CommonNode` define occupancy and construction logic while delegating structural capacity to `SingleNode` (1) and `DoubleNode` (2) via `getMaxCapacity()`.
* **Course-Specific Engineering Constraints:** Zero external libraries (standard JDK Swing/Java2D + JUnit 4 only) and traditional anonymous/inner listener classes (no lambda expressions in Swing event handlers).

---

## Project Structure

```text
.
├── assets/                   # Board, heir sheets, city tiles, upgrades, icons, and counselor cards
├── saves/                    # Optional predefined test save files (.txt); freely removable or expandable
├── src/
│   ├── Main.java             # Application entry point (launches InitialSetupFrame on EDT)
│   ├── controller/
│   │   └── Controller.java   # Singleton orchestrating turns, two-step confirmations, and match lifecycle
│   ├── loader/
│   │   └── GameStateLoader.java  # US-ASCII .txt match serializer/deserializer
│   ├── model/
│   │   ├── GameData.java     # Singleton, Facade, and ObservableIF subject
│   │   ├── ObservableIF.java # Observer pattern interfaces & state enum
│   │   ├── ObserverIF.java
│   │   ├── ObserverEnum.java
│   │   └── ...               # Package-private board graph, players, cards, upgrades, and actions
│   └── view/
│       ├── InitialSetupFrame.java
│       ├── MainGameFrame.java
│       ├── BoardPanel.java
│       ├── BoardGeometry.java
│       ├── ActionSidePanel.java
│       ├── PlayerBoardPanel.java
│       ├── PlayerInventoryPanel.java
│       ├── UpgradeMarketFrame.java
│       ├── OpenCounselorFrame.java
│       ├── PrivateCounselorSelectorFrame.java
│       ├── BonusCardFrame.java
│       ├── KhanFrame.java
│       ├── WinnerFrame.java
│       └── ...               # Confirmation buttons, listeners, and image loading utilities
└── tests/
    └── model/
        ├── RunTests.java     # JUnit 4 master test suite
        ├── ActionTests.java
        ├── CardsTests.java
        ├── ColumnTests.java
        ├── MapTests.java
        ├── NodeTests.java
        ├── ObserverTests.java
        ├── PlayerBoardTests.java
        └── PlayerTests.java
```

---

## Running & Testing

### Prerequisites
* **Java Development Kit (JDK) 8 or higher**
* **JUnit 4** (only required to execute the unit test suite)
* Recommended IDE: **Eclipse** (project originally configured with Eclipse source folders `src/` and `tests/`)

### Running the Game
1. Clone the repository and import it into Eclipse (or any Java IDE) ensuring `src/` is marked as a source folder and `assets/` is located at the project root.
2. Run `src/Main.java` as a Java Application.

From the command line (project root):
```bash
javac -d bin src/Main.java src/model/*.java src/controller/*.java src/loader/*.java src/view/*.java
java -cp bin Main
```

### Saving & Loading Matches
* **Saving:** Before confirming an action column at the start of a player's turn, click **Save Match (.txt)** to open the file chooser and save the match as a plain-text `.txt` file anywhere on your computer.
* **Loading:** On the initial setup screen, click **Continue Saved Match (.txt)** and browse to any previously saved `.txt` file on your machine.
* **Predefined Test Saves:** The `saves/` folder contains a few predefined test saves so you can try loading an in-progress match right away. These files are strictly optional and can be freely deleted, replaced, or expanded with your own saves.

### Running the Unit Tests
Run `tests/model/RunTests.java` as a **JUnit 4 Test** inside Eclipse to execute all 8 test classes covering board topology, movement, yurt jumping, player boards, actions, cards, and Observer notifications.

---

## Disclaimer

*Heirs of the Khan* (*Herdeiros do Khan*) is an existing board game. This project is a non-commercial, academic software implementation created strictly for educational purposes in a university Object-Oriented Programming course.
