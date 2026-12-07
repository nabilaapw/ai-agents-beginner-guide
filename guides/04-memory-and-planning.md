# 4. Memory and planning

**Level:** beginner · **Reading time:** about 5 minutes

## The short answer

- **Memory** is how an agent keeps track of information, both during a task and between tasks.
- **Planning** is how an agent breaks a big goal into smaller steps and decides the order.

Together they let an agent handle tasks that take many steps, not just one question.

## Memory

A language model does not remember anything by itself between separate conversations. What it "knows" during a task is only what is **in front of it right now**. That space is called the **context window**, and it has a limited size.

### Two kinds of memory

| Kind | What it is | Everyday analogy |
|------|------------|------------------|
| **Short-term** | Everything in the current conversation and task | Notes on your desk today |
| **Long-term** | Information saved outside the model and looked up later | A notebook you keep in a drawer |

### How long-term memory usually works

1. The agent (or your program) **saves** a useful fact, for example in a file or database.
2. Later, the agent **looks it up** and puts it back in front of the model.

The model is not changing. The system around it is handing back the right notes at the right time.

### Memory habits

- Save **only what is useful**. Too much clutter makes the agent worse, not better.
- Do not store private information unless you must, and know where it is kept.
- Memory can be wrong or out of date. Allow it to be corrected or deleted.

## Planning

Big goals are hard to do in one move. Planning means thinking through the steps first.

**Goal:** "Write a short report about electric bikes."

A simple plan:

1. Search for recent, reliable sources.
2. Read them and note the key points.
3. Outline the report.
4. Write a draft.
5. Check the draft against the sources.

### Planning habits

- **Make the plan visible.** A written plan is easier to check than a hidden one.
- **Be ready to change the plan.** If step 2 shows the topic is different from expected, update steps 3 to 5.
- **Add a checkpoint** before any step that changes something important, so a person can approve it.

## Putting it all together

An agent that plans, uses tools, and remembers is running the loop from guide 1:

1. **Look** at the goal and its memory.
2. **Think** about the plan and the next step.
3. **Act** with a tool (guides 2 and 3).
4. **Check** the result, update memory and the plan, and repeat.

## Check yourself

- [ ] Can I explain the difference between short-term and long-term memory?
- [ ] Can I say why an agent needs a plan for a big goal?
- [ ] Can I name one risk of storing too much in memory?

**Previous:** [3. MCP explained](03-mcp-explained.md) · **Back to:** [README](../README.md)
