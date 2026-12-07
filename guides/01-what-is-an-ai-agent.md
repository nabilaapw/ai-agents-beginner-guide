# 1. What is an AI agent?

**Level:** beginner · **Reading time:** about 5 minutes

## The short answer

An AI agent is a program that uses an AI model to **pursue a goal on its own**, by deciding what to do next, doing it, and checking the result.

A normal chatbot answers one message and stops. An agent keeps going until the job is done, or until it decides it cannot finish.

## An everyday analogy

Imagine you ask two people to book you a train ticket.

- **Person A** only tells you how booking works. You still do every step yourself. This is like a chatbot.
- **Person B** opens the website, compares times, picks one, books it, and tells you the confirmation. This is like an agent.

Both are helpful. The difference is that Person B takes actions and handles the steps in between.

## The basic loop

Almost every agent repeats the same cycle:

1. **Look:** read the goal and what has happened so far.
2. **Think:** decide the next step.
3. **Act:** do it, for example search the web, read a file, or send a request.
4. **Check:** look at the result. If the goal is not met, go back to step 1.

This loop is the heart of an agent. Everything else in this guide series builds on it.

## What an agent is made of

| Part | What it does |
|------|--------------|
| **Model** | The "brain" that reads text and decides what to do next |
| **Instructions** | The rules and goal you give the agent |
| **Tools** | Things the agent can use to act (guide 2) |
| **Memory** | What the agent remembers during or between tasks (guide 4) |

## Agent or not?

| Example | Agent? | Why |
|---------|--------|-----|
| A chat window that answers a question | Usually no | One answer, no actions |
| A program that searches, reads results, and writes a summary | Yes | Several steps, it decides each one |
| A script that always runs the same 5 steps | No | The steps are fixed, nothing is decided |

The line is not sharp. Think of "agent" as a scale: the more the system decides for itself, the more agent-like it is.

## Limits to keep in mind

- Agents can make mistakes, and a mistake in an early step can carry into later steps.
- Giving an agent powerful tools means it can cause real changes. Start with low-risk tasks and review its work.
- An agent is only as good as its goal, instructions, and tools.

## Check yourself

- [ ] Can I explain the difference between a chatbot and an agent in one sentence?
- [ ] Can I name the four steps of the basic loop?
- [ ] Can I name the four parts an agent is made of?

**Next:** [2. Tools and tool use](02-tools-and-tool-use.md)
