# Each model has its fallacies

Predicted 2026-12-23. Status: open.

## The prediction

Every model leans on some fallacies more than others, and which ones depends
on the environment it is working in. I think mitigating that becomes a
regular part of running agents.

## What it probably looks like

The person gives the agent an instruction along the lines of:

> Read the last couple of times my solution was better, or the issues you
> have that I don't get to see, and try to build little snippets of memory
> or scripts around the prompts that help keep a session going smoothly.

The agent looks back over its own sessions for the times the person's
solution was better than its own, and for the issues it ran into that the
person never saw. From those it builds scripts
that sit around the prompts, so the next session in that environment goes
more smoothly. The mitigation is just a wrapper around the prompt or a wrapper around it's 
behavior, so tokens aren't used and it doesn't have to notice.



## Why I think this

I thought of it and it worked well, so someone else probably did too.

Related: [Memories become scripts](2026-12-23-memories-become-scripts.md).
