---
title: "Choosing the RAG Pattern for ChatYourPage"
date: 2026-08-25T12:00:00+07:00
tags: ["Projects", "AI", "LLM", "Agent", "RAG"]
author: "Me"
showToc: true
TocOpen: false
draft: false
hidemeta: false
comments: true
description: "My experience implementing RAG in ChatYourPage — facing two architecture choices: simple & predictable 2-Step RAG vs flexible Agentic RAG, and why I ended up picking one of them."
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
ShowRssButtonInSectionTermList: true
UseHugoToc: true
editPost:
    URL: "https://github.com/ripabak/ripabak.github.io/content/posts/RAG-Pattern-ChatYourPage.md"
    Text: "Suggest Changes"
    appendFilePath: true
---

A while ago I wrote about [ChatYourPage](/en/posts/chatyourpage/), and in that post I mentioned that the agent uses `RAG` (*Retrieval Augmented Generation*) as one of its tools. Well, now I want to go deeper — about the part that was honestly the most fun (and a little stressful) to implement: **choosing which RAG pattern to use**.

## Why RAG, anyway?

The concept is actually pretty simple. LLMs have two big limitations:

1. **Limited context window** — you can't just feed the entire document to the model directly, especially when the data is large.
2. **Static knowledge** — an LLM only knows what's in its training data, so it won't know the latest information unless you actually give it to them.

That's where `RAG` comes in... instead of giving all the documents to the LLM directly (which doesn't always work with large data), we find the parts relevant to the user's question first, then feed only those parts to the LLM as context. The result is way more token-efficient, more relevant, and — as a bonus — if the documents keep getting updated, fresh information becomes available too. *It should make sense, right?*

## How RAG works

![RAG Flow](images/rag-pattern-chatyourpage/rag-flow.png)

There are basically two phases:

**1. Indexing** — documents (PDF, URL, or plain text) get split into *chunks*, turned into *vectors* using an *embedding model*, then stored in a *vector store*.

**2. Retrieval & Generation** — when a user asks something, the question gets *embedded* too, matched against the vector store for similarity, the *top-k most relevant chunks* are pulled out, and they're given to the LLM as context to generate the answer.

Simple, right? well, this is where the design problem starts.

## The two RAG patterns I faced

While implementing ChatYourPage, I was faced with 2 RAG architecture patterns I could use:

| Pattern | Description | Control | Flexibility | Latency | Use Case |
|---|---|---|---|---|---|
| **2-Step RAG** | Retrieval always happens before generation. Simple and predictable | ✅ High | ❌ Low | ⚡ Fast | FAQs, documentation bots |
| **Agentic RAG** | An LLM-powered agent decides when and how to retrieve during reasoning | ❌ Low | ✅ High | ⏳ Variable | Research assistants with multiple tools |
| **Hybrid RAG** | Combines both approaches with validation steps | ⚖️ Medium | ⚖️ Medium | ⏳ Variable | Domain-specific Q&A with quality validation |

### 1. 2-Step RAG

![2-Step RAG](images/rag-pattern-chatyourpage/rag-2step.png)

The simplest pattern: *retrieval always happens before generation*. The flow is fixed and predictable — question comes in → retrieve documents → generate answer. No negotiation, it just runs.

Pros:
- **Simple & predictable** — easy to debug, consistent behavior.
- **Fast & stable latency** — you already know how many LLM calls there'll be up front.
- Great for use cases with clear needs, like FAQ bots or documentation bots.

Cons:
- **Rigid** — retrieval always runs, even when the question doesn't need it.
- Control lives in the pipeline, not the model — hard to adapt when questions go off-script.

### 2. Agentic RAG

![Agentic RAG](images/rag-pattern-chatyourpage/rag-agentic.png)

The second pattern: *an LLM-powered agent decides when and how to retrieve during reasoning*. So it's not the pipeline deciding — it's the **agent itself thinking** — when it needs external info, which tool to use, and when to stop searching.

Pros:
- **Flexible** — the agent can decide whether a question needs retrieval at all.
- Can use multiple tools at once (retriever, page fetch, etc.) and pick whichever fits best.
- More natural for interactions that can't be predicted.

Cons:
- **Less predictable** — latency varies, depending on how many times the agent retrieves.
- Token usage can be higher due to the *reasoning* process.
- Harder to debug.

There's actually one more pattern, **Hybrid RAG** — a combination of both with *validation steps* (query enhancement, retrieval validation, answer validation).

![Hybrid RAG](images/rag-pattern-chatyourpage/rag-hybrid.png)

But honestly, that felt too *advanced* and not a good fit for ChatYourPage — imagine every question having to go through layered validation, while the chatbot is supposed to feel responsive... yeah, let's skip that one lol.

## The final decision

At the end, for [ChatYourPage](https://chatyourpage.com/) I chose **Agentic RAG**, and here's why:

1. **ChatYourPage is an agent, not just a RAG pipeline.** It has several tools — a RAG retriever, a page *fetch*, and awareness of the page the user is currently viewing. With a rigid 2-Step RAG, those other tools wouldn't get used to their full potential. The agent needs to *decide* internally when to search, when to fetch a page, and when to just answer on its own.

2. **Not every question needs retrieval.** Questions like "who are you?" or "what can you do?" don't need a vector store lookup — forcing retrieval anyway just wastes tokens and can make the context less relevant. With Agentic RAG, the agent can answer directly without retrieving when it doesn't need to. *It just makes sense*.

3. **Tool flexibility matters.** Users can ask about the page they're currently viewing, or about an FAQ living on a separate page. The agent needs to choose the right tool — not just search the documents, but also *fetch* specific pages. That only works when the agent holds the steering wheel.

There are trade-offs, of course — lower control and higher latency — but for a chatbot that needs to adapt, I'd rather prioritize relevant answers above everything else.

One interesting note: inside agentic RAG, the *retriever* tool itself still runs the 2-Step way (retrieve first, then generate). So they're not really rivals — they complement each other. *Agentic* decides when, *2-step* does the work.

For a full reference on these patterns, check out the [LangChain docs](https://docs.langchain.com/oss/python/deepagents/retrieval#building-a-knowledge-base).

If you're curious to see ChatYourPage in action, you can try it at [chatyourpage.com](https://chatyourpage.com/) — still BETA and free. Thanks for reading, hope it helps :)