# The system holds the wait

Predicted 2026-12-26. Status: open.

## The prediction

Agents stop promising to watch things. I think the system around the agent
ends up holding the wait, and it wakes the agent when the thing is done.

## What it probably looks like

An agent that says "I'll let you know when it's done" can only keep that
promise while its turn is still running. So the agent registers the wait
with the system: what it is waiting on, how to check it, and a deadline. The
system does the checking and puts a message back into the same chat when the
check passes or the deadline runs out, so the chat gets an answer either
way.

## Why I think this

I thought of it and it worked well, so someone else probably did too.

Related: [Work state lives in files](2026-12-26-work-state-lives-in-files.md).
