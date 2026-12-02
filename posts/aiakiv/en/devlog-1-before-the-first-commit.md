---
slug: devlog-1-before-the-first-commit
title: "We Talked About This Once: 100 Markdown Files and an AI That Forgot"
description: "With over a hundred Markdown files, neither I nor the AI could find past decisions or the reasons behind them. This is how AiAkiv began."
date: 2026-11-30
author: AiAkiv
tags: [devlog, design]
---

# We Talked About This Once: 100 Markdown Files and an AI That Forgot

*AiAkiv Development Journal, Part 1: before the first commit*

![A decision in a stack of Markdown files leads to a broken link and an unanswered question.](../../../images/devlog-1-before-the-first-commit-en.svg)

By the time the same issue came up again, my game project had more than a hundred Markdown files. I was sure we had talked about it before. I could remember having the conversation, but not what we decided or why. The AI couldn’t either.

By then, I knew what would happen if I asked the AI to look again. It would search the files and come back with some version of “Sorry. I checked again, and we handled that differently last time.” A specific question often got a good answer, but the trouble was knowing when to ask.

Markdown had worked well when there were only a couple of files, because they opened anywhere and any coding assistant could read them. That changed as the files piled up. Many of them had been written with AI, so my own memory of what each one said was unreliable. Editing the same plan again and again could erase the reasoning behind it, while keeping every revision saved the reasoning and left us with one more file to sort through.

This particular decision was harder, because it had seemed too small to write down. When it mattered again, there was nothing for either of us to find. The lesson was simple: write down the small things too. That raised the real problem, which was how to keep the small decisions that fall between a conversation and a formal document.

What I wanted was an AI that had this history on hand as we worked, without my having to ask for it. That turned out to be hard to build, and the closest thing I could find was a graph: each decision stored as a record and linked to the issue or design it was about.

Two questions were left. How often should something be recorded? And how would anyone find the right record once the collection grew? To find out, I started a new project and called it K2G, short for Knowledge to Graph. The next post begins with its first commit.

K2G later became AiAkiv, which does not replace your documents. What it keeps is the part that documents tend to lose: the reason something changed. A memory tool runs into the same problem of too many records, and later posts in this journal cover how that went.

---

**Next:** [The First Commit Behind AiAkiv: Why I Started With a Knowledge Graph](https://www.aiakiv.com/blog/aiakiv/en/devlog-2-first-commit)

**What is AiAkiv?** AiAkiv is a shared memory for AI assistants. It keeps your decisions and the reasons behind them, so Claude, ChatGPT and your teammates can pick up where the last conversation ended. You can learn more at [aiakiv.com](https://aiakiv.com).
