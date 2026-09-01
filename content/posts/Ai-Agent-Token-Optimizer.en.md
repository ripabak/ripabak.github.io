---
title: "Saving Token Usage in AI Agent Apps | Delete Tool Context"
date: 2026-09-01T10:00:00+07:00
tags: ["AI", "LLM", "Agent"]
author: "Me"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: true
description: "Tool outputs piling up in the context window bloat token usage and drag down LLM accuracy. One fix: delete tool context you no longer need."
showReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
cover:
    image: "images/ai-agent-token-optimizer/banner.png"
    alt: "Illustration of clearing old tool context to save tokens"
    caption: "Context editing: clear old tool outputs, save tokens"
    hiddenInSingle: true
editPost:
    URL: "https://github.com/ripabak/ripabak.github.io/content/posts/Ai-Agent-Token-Optimizer.md"
    Text: "Suggest Changes"
    appendFilePath: true
---

So, a while ago I wrote about [CV-Tailor](/en/posts/cv-tailor/), and in that post I shared how the agent calls `get_current_html()` every time it wants to edit an HTML resume. From that experience I learned something that matters for anyone building **LLM apps**:

> Keeping the context window in check isn't just about API costs, it's about answer quality.

## Why a bloated context window is a problem

A context window that's too large doesn't just make your API bill bigger, it also **affects the LLM's output itself**, and the potential for hallucination grows. The more *noise* you feed in, the harder it is for the model to focus on what's actually relevant to the user's question.

That's why being able to **choose which context still gets forwarded to the model** is so important. And there's no universal rule for it, it really depends on the *design* of each AI agent.

Quick small example: imagine your agent gets access to a SQL database. It can query the database directly. Cool, right? But the output can be **thousands of rows** that quickly fill the model's context window. One query alone is already costly; imagine the agent running those queries over and over.

## CV Tailor AI

Now for a closer example, check out this project I built before, [CV-Tailor](/en/posts/cv-tailor/). The use case is simple: Under the hood, the agent gets access to a set of tools for editing the user's HTML resume.

Every time the user wants to update their resume, the agent **always** calls a tool to get the current HTML (enforced via the system prompt). The goal is accuracy: `get_current_html()` returns the full HTML **with accurate line numbers**, which the `edit_lines(start, end, new_content)` tool relies on.

Why go through all that trouble? Say the user makes several adjustments. Imagine how many times `get_current_html()` gets called. Every edit changes the line numbers, and **LLMs are still really bad at guessing line numbers**, so this approach exists to keep the agent supplied with fresh, correct info.

Here's the catch:

> The context window bloats faster, not because of the AI's own input/output, but because of **the tool's output**.

A single `get_current_html()` call can add thousands of tokens (especially as the resume grows), and if old outputs never get cleaned up, 10 adjustments = 10 full copies of the HTML riding along until the end of the conversation. Do the math, and you'll see the token count spiraling.

## The fix: delete tool outputs you no longer need

Old tool outputs are usually not needed anymore. In CV-Tailor's case, the agent only needs the latest version of the HTML. Instead of letting them sit in the context window forever, it's much better to just delete them.

![Context window before & after pruning](images/ai-agent-token-optimizer/context-window.png)

In LangChain-land, this is called **context editing**, and there's a built-in middleware ready to use: `ContextEditingMiddleware` with the `ClearToolUsesEdit` edit strategy.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ContextEditingMiddleware, ClearToolUsesEdit

agent = create_agent(
    model="gpt-5.5",
    tools=[get_current_html, edit_lines, read_lines],
    middleware=[
        ContextEditingMiddleware(
            edits=[
                ClearToolUsesEdit(
                    trigger=50000,           # pruning runs once context tokens pass 50k
                    keep=3,                  # keep the output of the last 3 tool calls
                    placeholder="[cleared]", # cleared outputs are replaced with this text
                ),
            ],
        ),
    ],
)
```

Here's how it works:

1. The middleware **monitors the token count** of the conversation (`token_count_method` can be `"approximate"` or `"model"`).
2. Once it passes the `trigger` value, the oldest tool outputs get cleared, but the `keep` most recent results are **always preserved**.
3. Cleared outputs are replaced with the `placeholder` (default `"[cleared]"`), so the model still knows the tool was called without having to read the full output.

There's also `exclude_tools` if you want to lock certain tool outputs so they never get cleared, and `clear_tool_inputs=True` if you want to strip the tool call arguments from the AI message as well.

### Without LangChain

Not using LangChain? The concept is straightforward: just filter the *message list*:

```python
from langchain_core.messages import AIMessage, ToolMessage

def prune_old_tool_outputs(messages, keep: int = 3):
    """Drop old tool outputs, keeping the `keep` most recent ones."""
    tool_msgs = [m for m in messages if isinstance(m, ToolMessage)]
    keep_ids = {m.tool_call_id for m in tool_msgs[-keep:]}

    cleaned = []
    for m in messages:
        if isinstance(m, AIMessage):
            # also drop tool_calls whose outputs were removed, to stay consistent
            m.tool_calls = [tc for tc in m.tool_calls if tc["id"] in keep_ids]
            cleaned.append(m)
        elif isinstance(m, ToolMessage):
            if m.tool_call_id in keep_ids:
                cleaned.append(m)
            # anything else: skip, no longer needed
    return cleaned

messages = prune_old_tool_outputs(messages, keep=3)
```

One small note: this is a heavily simplified version, just to show the concept. In production, prefer the battle-tested built-in middleware, and besides, it doesn't literally *drop* the messages, it replaces them with a placeholder so the tool call flow stays consistent.

## Closing thoughts

Deleting tool context is just **one** way to manage the context window. There are other token-saving methods, like **summarization**, where old conversation history gets condensed into key points so the context survives without taking up the full space. Maybe I'll cover that in the next write :)

For the full details on LangChain's built-in middleware, check out [Context editing in the LangChain docs](https://docs.langchain.com/oss/python/langchain/middleware/built-in#context-editing).

Thanks for reading, hope it helps :)