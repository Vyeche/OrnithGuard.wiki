What the guard does during real runs. In each one, Ornith had 20 minutes to build a small dungeon game from a written prompt.

## A rough run: the guard helped a little, and the game still failed

| Time | What Ornith did | What the guard said |
|---|---|---|
| 6 min | Tried 7 edits without testing | Nothing yet |
| 8 min | Was up to 9 edits, some of them refused, and still no test | "You have made 5 edits without a check. Verify before more edits." |
| 8 min | Ran its first test straight after the reminder. It failed | "The last check failed. Its output is the fact to work from." |
| 14 min | Third failed test, and nothing had passed in 35 turns | "Stop the current line of work: run the main check, pick the first requirement that fails and fix only that." |
| 16 min | Tried 5 more edits before testing again. That test failed too | "You have made 3 edits without a check", then the same advice as before |
| 20 min | Out of time. An edit in the last half minute had removed a bracket, so the game didn't start | |

The first reminder worked straight away. Later ones didn't. **The guard can point Ornith at the problem, but it can't make it listen, and it doesn't fix the code.** That's on purpose: it never gives the answer.

## A stuck run: it took two reminders

Ornith sent the same badly written edit four times in a row. The guard said to stop and change approach. Ornith read the file again, then sent the same kind of broken edit three more times. After a second reminder ("progress has stalled; prefer a different approach over retrying"), it rewrote the whole file instead, and that worked. The game passed.

We can't know whether it would have changed course without the guard.

## A smooth run: the guard stayed out of the way

Ornith made 2 changes, ran 25 checks and got one reminder. The game passed. In another run, building a seating planner, the guard said nothing at all and Ornith finished six minutes early.

These two runs used different sampling settings from the two above: see [[Tips for Ornith]]. We're still testing how much that matters.

## What this shows so far

- The guard does notice when Ornith repeats itself or stops testing.
- Some reminders work and some don't.
- **It hasn't been shown to make Ornith pass more often.** All the numbers, failures included, are in the [README](https://github.com/Vyeche/OrnithGuard#results).
