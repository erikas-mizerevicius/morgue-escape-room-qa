# Morgue Escape Room – QA Portfolio Project

## Project Overview

This repository documents manual QA testing of a 3D Unity escape-room game developed as a university project.

The player starts inside a morgue freezer and must solve puzzles, find items and clues, and escape. During gameplay, the killer periodically performs a camera inspection. The player must restore the room to its expected state and hide inside the freezer before the inspection timer expires.

This repository contains QA documentation and test evidence. It does not include the Unity project files or the game's third-party assets.

## Game Information

- **Game type:** 3D escape room / puzzle / survival
- **Engine:** Unity
- **Player movement:** WASD
- **Camera control:** Mouse
- **Main setting:** Morgue
- **Inspection timer:** 20 seconds (configured in the Unity Inspector)
- **Main objective:** Solve the required puzzles and escape the morgue

## Main Features in Scope

- Main menu navigation
- Introductory narrative with audio and text
- Player movement and interaction
- Freezer door mechanics
- Inventory and item collection
- Keys, locks, doors and drawers
- Keypad / password input
- Puzzle and clue interactions
- Periodic killer inspections
- Hiding inside the freezer
- Inspection timer and gas punishment
- Victory and defeat endings
- Audio and narrative presentation

The Settings option is visible in the main menu but is currently not implemented. It will be documented as an observed limitation rather than treated as a completed feature.

## Repository Structure

```text
morgue-escape-room-qa/
├── README.md
├── test-plan/
│   └── test-plan.md
├── test-cases/
│   └── test-cases.csv
├── test-execution/
│   └── execution-log.md
├── bug-reports/
│   └── bug-report-template.md
└── evidence/
    └── README.md
```

## Testing Status

Testing has not yet been executed for this portfolio project.

Test cases and execution results will be added after the game has been reviewed and tested. No test result or defect is claimed in advance.

## Notes

- The game is a university project.
- Some implementation code was created with AI assistance.
- The project uses third-party assets. The original Unity project is not distributed in this repository.
- Actual test results must be based on observed gameplay.
