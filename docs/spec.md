# NAC26
## Line Specials

| Number | Activation | Description                        |
| ------ | ---------- | ---------------------------------- |
| 270    | WR         | Teleport (preserve height)         |
| 273    | WR         | Teleport (silent, preserve height) |
| 274    | S1         | Teleport (preserve height)         |
| 275    | SR         | Teleport (preserve height)         |
| 276    | W1         | Teleport (preserve height)         |
| 277    | W1         | Teleport (silent, preserve height) |
## General Fixes/Changes
- Projectiles with zero damage will no longer trigger actor's pain state chance on contact.
## Codepointers

| Name                      | Description                                                              | args[0]          | args[1]                       |
| ------------------------- | ------------------------------------------------------------------------ | ---------------- | ----------------------------- |
| A_JumpIfTargetHealthBelow | Jumps to a state if caller's target is below a certain amount of health. | State to jump to | Health value to check against |
| A_ClearTarget             | Clear current target.                                                    |                  |                               |
| A_RandomState             | Randomly chooses a state from args evenly.                               |                  |                               |

