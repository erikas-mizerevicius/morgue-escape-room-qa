# Test Plan – Morgue Escape Room

## 1. Objective

The objective of this test plan is to define the scope, approach and test areas for manual testing of the Morgue Escape Room game.

Testing will focus on verifying the main gameplay flow, puzzle interactions, inventory, inspection mechanic and game endings.

## 2. Test Item

- **Application:** Morgue Escape Room
- **Application type:** 3D Unity game
- **Operating system:** Windows 11
- **Unity version:** 2022.3.2f1
- **Input devices:** Keyboard and mouse

## 3. Game Overview

The player starts inside a morgue freezer. After escaping the freezer, the player explores the morgue and solves puzzles by finding items, keys and clues, and entering codes.

At periodic intervals, the killer performs a camera inspection. The player has 20 seconds to restore the room to its expected state and hide inside the freezer. If the inspection detects that the room has been disturbed or the player is not hidden correctly, gas is released and the player loses.

The game includes separate narrative screens for the victory and defeat outcomes.

## 4. Scope of Testing

### In Scope

1. Main menu navigation (Play and Quit)
2. Intro narrative screen, including text and audio
3. Player movement (WASD) and camera control (mouse)
4. Freezer door opening and closing
5. Item collection and inventory
6. Keys, locked doors and drawers
7. Keypad and password input
8. Puzzle interactions and clue usage
9. Killer inspection timing and sequence
10. Restoring room state before an inspection
11. Hiding inside the freezer
12. Gas punishment and defeat flow
13. Victory flow and ending narrative
14. Defeat flow and ending narrative
15. Audio playback and narrative text

### Out of Scope / Known Limitation

- Settings functionality: the option is visible in the main menu but is currently not implemented.
- Source-code quality review and security testing.
- Compatibility across platforms that are not available for testing.

## 5. Test Approach

Manual functional testing will be performed by playing the game and comparing observed behaviour with expected results.

Testing will include:
- Positive scenarios (valid actions and correct puzzle solutions).
- Negative scenarios (invalid codes, incorrect actions and missed inspection requirements).
- Boundary and timing scenarios (inspection countdown and the 20-second hiding period).
- Basic UI and audio observations.

Test cases will be created before execution. Actual results, statuses and evidence will be recorded only after the relevant tests are performed.

## 6. Test Environment

The following details must be recorded before test execution:

| Item | Value |
|---|---|
| Operating system | Windows 11 |
| Game build / version | Standalone Windows Build (.exe) |
| Unity version | 2022.3.2f1 |
| Display resolution | To be recorded |
| Input devices | Keyboard and mouse |
| Player movement | WASD |
| Camera control | Mouse |
| Killer inspection timer | 20 seconds (Unity Inspector configuration) |

## 7. Entry Criteria

- A playable build or runnable Unity project is available.
- The game can be launched.
- The tester can access the main gameplay sequence.

## 8. Exit Criteria

- All planned test cases have been executed or explicitly marked as blocked / not run.
- Actual results and statuses are recorded.
- Reproducible defects are documented.
- Relevant screenshots or video evidence are added where available.

## 9. Risks and Notes

- Some gameplay behaviour may depend on Unity Inspector settings, not only script defaults.
- The inspection timer is configured to 20 seconds in the Unity Inspector. A script default of 15 seconds was also observed; the configured Inspector value is the intended test value.
- Puzzle solutions and exact expected outcomes must be confirmed during gameplay before detailed test cases are finalized.
- The Settings option is currently not implemented.
