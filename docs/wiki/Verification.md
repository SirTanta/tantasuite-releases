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

## Version 0.1.7

| Step | Result |
|---|---|
| Offline tests | TO CONFIRM |
| Planted faults | TO CONFIRM |
| Install, update and rollback rehearsals | TO CONFIRM |
| Full server test on a test world | TO CONFIRM |
| Side-by-side tests with all add-ons together | TO CONFIRM |
| Independent review by ChatGPT models (Astra or Sol) | TO CONFIRM. Not done yet at the time of this draft |
| Play testing in the game | TO CONFIRM |

A step without a result is not a pass. What was tried with earlier versions is on the page [Known issues](Known-issues).
