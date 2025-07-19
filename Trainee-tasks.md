Collection of task that can be done by new contributors.
Feel free to work on them, send draft PRs so we can discuss it.

### c99 style variable declarations

Lots of code is still written for c89, which required variables ontop of functions and didn't support scoped variables.

Goal: declare and initialize variables where needed (instead of ontop)

## request dispatch: move request byteswap from SProc* into Proc*

Extensions have separate dispatch handlers for swapped (starting letter S) and non-swapped case. Future rework (see branch wip/swapping_new) will move that into macros).

As preparational step, the logic from the SProc's shall be moved into corresponding Proc*'s. (if client->swapped is true), so the SProcs can be removed.

