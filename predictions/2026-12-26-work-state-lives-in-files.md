# Work state lives in files

Predicted 2026-12-26. Status: open.

## The prediction

I think the state of an agent's work gets kept in files, so a run can be
picked up again after the agent gets cut off or forgets.

## What it probably looks like

The model is kind of the dude from Memento... it forgets every few minutes.
So the goal, a checklist, and notes live in files, and the agent has to tick
the checklist after every item. When a run gets killed by a usage cap, or
the model loses track, the next run reads the files and starts from the
first unticked box. Attempts on a task get numbered, and a task that keeps
failing gets split up or skipped.

## Why I think this

I thought of it and it worked well, so someone else probably did too.

Related: [The system holds the wait](2026-12-26-the-system-holds-the-wait.md).
