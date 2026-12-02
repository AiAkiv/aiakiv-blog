---
slug: devlog-2-first-commit
title: "The First Commit Behind AiAkiv: Why I Started With a Knowledge Graph"
description: "The March 5, 2026 initial commit and concept note, and why the project started with a knowledge graph."
date: 2026-11-30
author: AiAkiv
tags: [devlog, design]
---

# The First Commit Behind AiAkiv: Why I Started With a Knowledge Graph

*AiAkiv Development Journal, Part 2: March 5, 2026*

![The March 5, 2026 entry pairs the initial K2G commit with a concept note.](../../../images/devlog-2-first-commit-en.svg)

The earliest K2G records I can trace are dated March 5, 2026: an initial commit and a concept note. The commit message is short enough to quote in full: “Initial commit.” Back then the project was called K2G, short for Knowledge to Graph, and the AiAkiv name did not arrive until June.

The concept went one step past what the code does. The goal was a knowledge base where, long after the work was done, you could still find out why something was built that way. Finding a place to start was rarely the problem, since the current code, a plan, or the project notes were always there to read. What was missing was the connection between those things and the discussion that had shaped them.

A knowledge graph offered a starting point. The plan, the decision and the code could each have their own record, and a link between them could carry a specific meaning: this piece of code came from this decision, and that decision answered this requirement. A future maintainer could then start with whichever part was still familiar and work backward.

The records have a gap, and it is fair to say so. They do not include the conversation that led to the first commit, so the story in the previous post comes from my own memory of events before March 5.

The graph database itself did not last. By late April the storage was being rebuilt on SQL, which is a story for a later post. What stayed was the idea of following links between records.

On March 5, all of this was still a concept. Four days later, the design work narrowed it to a software maintenance question: when the plan and the code have both moved on, how much of the original intent can someone still recover?

---

**Previous:** [We Talked About This Once: 100 Markdown Files and an AI That Forgot](https://www.aiakiv.com/blog/aiakiv/en/devlog-1-before-the-first-commit)

**Next:** [Can Code Remember Why It Was Written? Linking Code to Design Decisions](https://www.aiakiv.com/blog/aiakiv/en/devlog-3-linking-code-to-decisions)

**What is AiAkiv?** AiAkiv is a shared memory for AI assistants. It keeps your decisions and the reasons behind them, so Claude, ChatGPT and your teammates can pick up where the last conversation ended. You can learn more at [aiakiv.com](https://aiakiv.com).
