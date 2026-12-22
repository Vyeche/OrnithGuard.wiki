These are the limits in version 0.2.0, with `--mode life`. An "edit" is a change to a file. A "check" is a test, a build or a run.

| What happens | What the guard does |
|---|---|
| The same step or the same error, 3 times | Says to stop and change approach |
| A check fails | Quotes the check's own error lines and says to fix only those |
| 8 edits before the first check | Says firmly to run one |
| 15 edits with no real check | A firm note. At 30, it ends the run |
| 25 turns with no passing check | A note. At 40, it ends the run |
| 2 or more made-up names | Says to look them up |
| A reply that repeats itself for 2,000 characters | Cuts the reply and asks for a short redo. After 3 cut replies in a row, it ends the run |
| 5 tool results in a row held back by a security tool | Ends the run, because the model is working blind |

It also:

- **limits thinking:** long for the first plan, short while building, and longer after a failed check;
- **shortens very long tool output** (over 8,000 characters), keeping the start and the end;
- **keeps a "life" score** from 100 down. Repeats and failures lower it, progress raises it, and the run ends when it gets too low (15).

No note contains a fix, code or anything about how the result will be judged.
