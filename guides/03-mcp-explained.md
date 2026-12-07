# 3. MCP explained

**Level:** beginner · **Reading time:** about 5 minutes

## The short answer

**MCP** stands for **Model Context Protocol**. It is an open standard, introduced by Anthropic in late 2024, that defines **one common way for AI applications to connect to tools and data**.

Before a standard like this, every app had to build its own custom connection for every tool. MCP lets a tool be built once and used by many different AI applications.

## An everyday analogy

Think of a **USB port**. You do not need a different cable shape for every device. Any USB device works with any USB port. MCP aims to do the same for AI: one plug shape for connecting tools.

## The three roles

| Role | Plain meaning | Example |
|------|---------------|---------|
| **Host** | The AI application you use | A chat app or a coding assistant |
| **Client** | The part inside the host that talks to a server | Built into the host |
| **Server** | A small program that offers tools or data | A server that can read files or search a database |

One host can connect to many servers at the same time. Each server does one job.

## What a server can offer

- **Tools:** actions the agent can call (guide 2), such as "search" or "create a file"
- **Resources:** data the agent can read, such as documents or records
- **Prompts:** ready-made instructions for common tasks

## How it fits with guides 1 and 2

1. The agent loop (guide 1) decides what to do next.
2. Tools (guide 2) are how the agent acts.
3. MCP is a **standard way to plug those tools in**, so you do not rebuild the connection each time.

MCP does not make an agent smarter. It makes connecting an agent to tools easier and more consistent.

## Safety notes

- A server can only do what it is built to do, but **an agent using a server can still make real changes**. Check what each server is allowed to access.
- **Only install servers from sources you trust.** A server runs code, and a careless one can expose your data.
- Prefer read-only access when you are just exploring.

## Where to learn more

The official documentation and specification are at [modelcontextprotocol.io](https://modelcontextprotocol.io). Read it after this guide, because it goes into technical detail.

## Check yourself

- [ ] Can I say what MCP stands for and why it exists?
- [ ] Can I explain the USB analogy in my own words?
- [ ] Can I name the three roles: host, client, server?
- [ ] Do I know one safety rule before installing a server?

**Previous:** [2. Tools and tool use](02-tools-and-tool-use.md) · **Next:** [4. Memory and planning](04-memory-and-planning.md)
