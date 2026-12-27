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

## Version 0.1.8e

A hotfix for GambitsRevamped, with the job hats for everybody. The other add-ons are the same as in 0.1.8. I was unable to reproduce some of the issues that were shown, so I am releasing this hotfix with that in mind.

- **Passed:** updating from 0.1.8, Rollback to exactly the files from before, updating again, and Remove everything, on a made-up v0.5.7 game folder with XI Forever's real server files.
- **Window tests outside the game:** 696 of the tests I chose passed and 34 failed. 11 of those fail the same way on the test version before, 21 compare the shipped lists with an older copy of them, and 2 expected the older words; I corrected those 2 and did not run them again.
- **Not run:** no test server.
- **In the game:** I tried the test version before this one (0.1.8d) for a short time: copying a list, saving a new gambit, and the hats. I have not tried 0.1.8e itself yet.

## Version 0.1.8

| Step | Result |
|---|---|
| Offline tests | Passed. TantaSuite itself 787 with XI Forever's files of v0.5.0 and 787 with those of v0.5.7, the setup 635, AP XI Radar 10050, Wayfarers 7163, GambitsRevamped 3602, Squads 676, Camp 629, Tactician 567. Ten tests failed, each because the test or one of its lists was out of date, and none because of an add-on |
| Planted faults | Caught: 8 of 8 with all add-ons together, 17 of 17 in AP XI Radar |
| Install, update and rollback rehearsals | Passed. 23 of 23 rehearsals on made-up folders. On copies of a real game folder: update over an older version, Rollback, all the way back, a damaged copy that has to be refused, and the setup killed in the middle of an update |
| Full server test on a test world, XI Forever v0.5.0 | Passed. All 566 checks in 14 tests, with mates, PNPCs, camps and fights, and the ten minutes with everything loaded. The game's files in this release are the same bytes that were tested |
| Server test on XI Forever v0.5.7 | In part: the server starts with TantaSuite in it, with no missing name and no new error. No mates and no fights were tested on it |
| Side-by-side tests with all add-ons together | Passed, 115 of 115 |
| Independent review by a ChatGPT model (Sol) | Passed for exactly this file, on 25 December 2026. Two builds before it were refused: Rollback could leave an older TantaSuite on a version it does not know, and an update that was cut off could not be finished there. Both are fixed |
| Play testing in the game | Only begun: tried briefly on XI Forever v0.5.7. Bugs were seen in Camp, and in how Sneak Attack and Trick Attack work together |

A step without a result is not a pass. What was tried with earlier versions is on the page [Known issues](Known-issues).
