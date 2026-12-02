---
description: Carry on one lane of an iomarkets.dev race in this repo, from its fork, without losing its work
argument-hint: <race id or link> <lane number>
---

Carry on the work of an iomarkets.dev race lane here: $ARGUMENTS

1. Call the `get_handoff` tool of the iomarkets MCP server with the race id and the lane number. If either is
   missing, ask for it. If it answers that there is no such public race or lane, say so and stop.
2. Read the packet: the task, which model ran which turns, the files it changed, its last test run and its plan.
3. Fetch its code as the packet says: one POST for a one-hour read-only clone URL, then `git fetch --update-shallow` the answer's `url` and branch (the fork is a shallow copy; the URL holds a token, so never print it)
   into a new local branch. Ask before running anything that changes the current branch, and never overwrite
   uncommitted work: stash or stop first.
4. Run the repo's tests, then carry on from where the lane stopped. Don't redo what it already did; if it stopped
   because it made no progress, check what it assumed before going on the same way.
5. When done, summarise what you changed on top of its work.
