# Three prompts, one room

Predicted 2026-12-23. Status: open.

## The prediction

Office work moves toward bureaucracy around agent work. I think the
bureaucracy ends up being a system of human checks, where every agent has a
person checking it.

## What it probably looks like

Three people are in one chat room with a problem. Each of them writes a
prompt with their own take on the solution, and the three prompts run at the
same time, each on its own agent.

A master prompt then gets made out of those three (I'd guess by an
orchestrator that sits in the room with them) and the master prompt is given
a try. The three original prompts still get run too, so the room can compare
and contrast the results and decide which end result they really want
deployed to the company-side system.

The agents don't necessarily share the same thread. They can each work in
their own thread as long as they are working on the same goal.

```mermaid
flowchart TD
    subgraph room[Chat room]
        P1[Person 1]
        P2[Person 2]
        P3[Person 3]
        O[Orchestrator]
    end
    P1 -->|prompt 1| A1[Agent 1]
    P2 -->|prompt 2| A2[Agent 2]
    P3 -->|prompt 3| A3[Agent 3]
    P1 & P2 & P3 -.->|their prompts| O
    O -->|master prompt| M[Master run]
    A1 & A2 & A3 & M --> C[Results compared in the room]
    C --> D[One result deployed to the company-side system]
```

## Why I think this

Right now the talk is about rogue agents. If the answer companies land on is
that every agent gets a human check, then this is probably what that looks
like... a room where a few people each run their own agent toward the same
goal and have to look at each other's results before anything gets deployed.

## What a company would need

* a chat room with the people in it
* an orchestrator
* three agents, one per person, each in its own thread or a shared one
* a way to put the results side by side before one gets deployed
