# Morgue Escape Room – Manual QA Testing

## Project Overview

This repository contains manual QA documentation for a 3D escape room game developed in Unity as a university project.

The game takes place in a morgue, where the player must solve puzzles, discover clues, collect items, unlock doors, and avoid being detected by a killer during inspection events.

The purpose of this project is to demonstrate manual testing skills, test case design, test execution, and defect documentation.

## Project Scope

The testing covers:

- Main menu functionality
- Narrative introduction and ending sequences
- Player movement and camera controls
- Interaction indicators
- Freezer door mechanics
- Item collection and inventory
- Keys and locked doors
- Laptop and keypad puzzles
- Notes and clues
- Killer inspection events
- Survival and death conditions
- Successful escape and death endings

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
## Testing Progress

Manual testing has been completed for all 19 planned test cases.

| Status | Count |
|---|---:|
| PASS | 19 |
| FAIL | 0 |
| BLOCKED | 0 |
| NOT RUN | 0 |
| **Total** | **19** |

All test execution results are documented in `test-execution/execution-log.md`.

## Known Limitations

- The Settings button is visible but its functionality is not implemented.
- This behavior was confirmed during testing and documented as a known limitation.

## Test Documentation

- [Test Plan](test-plan/test-plan.md)
- [Test Cases](test-cases/test-cases.csv)
- [Test Execution Log](test-execution/execution-log.md)
- [Bug Report Template](bug-reports/bug-report-template.md)
- [Evidence](evidence/README.md)

## Notes

- The game was developed as a university project.
- Some code was created with AI assistance.
- Third-party assets are used in the original game.
- The game build and original assets are not included in this repository.
- This repository contains QA documentation only.
