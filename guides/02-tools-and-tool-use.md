# 2. Tools and tool use

**Level:** beginner · **Reading time:** about 5 minutes

## The short answer

A **tool** is something an AI agent can call to do or learn something it cannot do with text alone. **Tool use** is the agent deciding when to call a tool, and what to give it.

A language model on its own only reads and writes text. It cannot check today's weather, open your file, or send an email. Tools give it those abilities.

## An everyday analogy

Think of a kitchen helper who only knows recipes by heart. Without tools, they can describe how to bake bread. With an oven, a scale, and a timer, they can actually bake it. The tools do not make them smarter. They make them able to act.

## Common kinds of tools

| Kind | Example use |
|------|-------------|
| **Search** | Look up current information on the web |
| **Read and write files** | Open a document, save a result |
| **Calculator or code runner** | Do exact math instead of guessing |
| **Messaging** | Draft or send a message |
| **Data lookup** | Ask a database or an app for a record |

## How a tool call works

1. You describe each tool to the agent: its **name**, what it does, and what **inputs** it needs.
2. The agent reads your goal and decides a tool is needed.
3. The agent writes a **request** that names the tool and fills in the inputs.
4. Your program **runs the tool** and returns the result.
5. The agent reads the result and continues the loop from guide 1.

Important: the model asks for the tool call. Your program is what actually runs it. This is why you stay in control of what a tool is allowed to do.

## A small example, in plain words

**Goal:** "What is 18% of 2,450?"

- The agent sees it has a calculator tool.
- It requests: use calculator with the inputs 2450 and 0.18.
- The program runs the calculator and returns 441.
- The agent answers: "18% of 2,450 is 441."

The agent did not guess the number. It used a tool and reported the result.

## Good habits

- **Describe each tool clearly.** The agent chooses tools from your descriptions, so vague descriptions lead to wrong choices.
- **Give the smallest set of tools the task needs.** Fewer tools mean fewer ways to go wrong.
- **Be careful with tools that change things**, such as sending, deleting, or paying. Require a human to approve them.

## Check yourself

- [ ] Can I explain why a model needs tools to act?
- [ ] Can I list the five steps of a tool call?
- [ ] Do I know who actually runs the tool, the model or my program?

**Previous:** [1. What is an AI agent?](01-what-is-an-ai-agent.md) · **Next:** [3. MCP explained](03-mcp-explained.md)
