# Verification

How I check a release before you get it, and what this one has really passed.

## The steps

| Step | What it is |
|---|---|
| Offline tests | Tests that run on my PC with a stand-in for the game. |
| Planted faults | I break something on purpose. The tests must notice it. |
| Rehearsals | Install, update and rollback on game folders made for the test. |
| Full server test | The game's server runs on a test world, without the game window. |
| Side by side | All add-ons loaded together, to see that they leave each other alone. |
| Independent review | ChatGPT models (Astra or Sol) read the work. They did not write it. |
| Play testing | I play it in the game. |

The work itself is built with Claude (Opus and Sonnet 5.6) and directed by me.

## Version 0.1.8

| Step | Result |
|---|---|
| Offline tests | @OFFLINE@ |
| Planted faults | @FAULTS@ |
| Install, update and rollback rehearsals | @REHEARSALS@ |
| Full server test on a test world, XI Forever v0.5.0 | @SERVER@ |
| Server test on XI Forever v0.5.7 | In part: the server starts with TantaSuite in it, with no missing name and no new error. Nothing was played there |
| Side-by-side tests with all add-ons together | @SIDE@ |
| Independent review by a ChatGPT model (Sol) | @REVIEW@ |
| Play testing in the game | Not done for this version |

A step without a result is not a pass. What was tried with earlier versions is on the page [Known issues](Known-issues).
