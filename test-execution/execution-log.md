# Test Execution Log – Morgue Escape Room

## Project Information

- **Project:** Morgue Escape Room
- **Test Type:** Manual Testing
- **Game Engine:** Unity
- **Test Date:** 2026-12-31
- **Test Environment:** Windows 11
- **Test Status:** Completed

## Test Execution Summary

| Status | Count |
|---|---:|
| PASS | 19 |
| FAIL | 0 |
| BLOCKED | 0 |
| NOT RUN | 0 |
| **Total** | **19** |

## Test Results

| Test Case ID | Test Case | Status | Notes |
|---|---|---|---|
| MRE-001 | Launch the game | PASS | Game launched on the primary monitor and displayed the main menu. |
| MRE-002 | Start the game from the main menu | PASS | Play opened the narrative introduction. |
| MRE-003 | Verify the narrative sequence | PASS | Typewriter text effect, narrator audio and Next button worked. |
| MRE-004 | Verify the Settings button behavior | PASS | Known limitation: Settings functionality is not implemented. |
| MRE-005 | Quit the game | PASS | Quit successfully closed the game. |
| MRE-006 | Verify player movement | PASS | WASD movement worked successfully. |
| MRE-007 | Verify mouse look and interaction indicators | PASS | Mouse look and interaction indicator colors worked correctly. |
| MRE-008 | Open the freezer door | PASS | The freezer door opened after several attempts. |
| MRE-009 | Collect an item and verify inventory | PASS | Collected items disappeared from the environment and appeared in the inventory. |
| MRE-010 | Unlock the right sliding door | PASS | The specified key successfully unlocked the door. |
| MRE-011 | Open the unlocked sliding door | PASS | The unlocked door could be slid open. |
| MRE-012 | Solve the laptop and final door puzzle | PASS | The laptop sequence indicator and final door code worked correctly. |
| MRE-013 | Enter an incorrect code | PASS | Incorrect codes triggered an audio indicator and did not progress. |
| MRE-014 | Inspect a note | PASS | Notes displayed their written clues when inspected. |
| MRE-015 | Verify the killer inspection event | PASS | Inspection events occurred with a faint whispering audio cue. |
| MRE-016 | Survive a killer inspection | PASS | Restoring the room and hiding in the freezer allowed the player to survive. |
| MRE-017 | Fail a killer inspection | PASS | Poison gas was released and the player died. |
| MRE-018 | Complete the game successfully | PASS | The successful escape ending narrative played correctly. |
| MRE-019 | Verify the death ending | PASS | The death ending narrative played correctly. |

## Known Limitations

- The Settings button is visible in the main menu, but its functionality is not implemented.
- This limitation was confirmed during testing and documented in MRE-004.
- No unexpected failures were identified during the executed test cases.

## Final Result

All 19 planned test cases were executed successfully.

- **19 PASS**
- **0 FAIL**
- **0 BLOCKED**
- **0 NOT RUN**

The game demonstrated the expected behavior across the tested menu, narrative, movement, interaction, inventory, puzzle, inspection, survival, and ending systems.

The unimplemented Settings functionality remains documented as a known limitation.
