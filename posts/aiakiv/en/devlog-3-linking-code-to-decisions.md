---
slug: devlog-3-linking-code-to-decisions
title: "Can Code Remember Why It Was Written? Linking Code to Design Decisions"
description: "If plans, design notes and code stay linked, can you still recover the original intent after the code changes?"
date: 2026-11-30
author: AiAkiv
tags: [devlog, design]
---

# Can Code Remember Why It Was Written? Linking Code to Design Decisions

*AiAkiv Development Journal, Part 3: March 9, 2026*

![A check in the code links to a compatibility decision, which leads back to an older client's input format.](../../../images/devlog-3-linking-code-to-decisions-en.svg)

Here is a made-up example of the problem. You open a file to remove a check that looks redundant. The code shows which input it rejects, and the tests still pass after the change. What you cannot see is why someone added the check in the first place. Was it a safeguard for an older client that still sends data in a format the tests never check?

On March 9, 2026, four days after the first commit, a K2G design document took on that kind of maintenance problem. It named three sources: the plan, which explains the requirement; a design note, which explains the decision; and the code, which shows how it was built. Each is useful on its own, and the hard part is keeping the three connected as the project changes.

The proposal was to make those connections part of the project’s long-term memory. A maintainer looking at a function could follow a link to the decision behind it, then to the requirement it addressed. Starting from a requirement, the maintainer could follow the links in the other direction and find the code worth inspecting before making a change.

A Phase 0 guide from the same day described the first modules and how data moved between them, which means the building had already started alongside the proposal.

The real test came later. On April 12, K2G was run on its own repository to see whether it could match code to the documents that explained it, and that test has its own post.

---

**Previous:** [The First Commit Behind AiAkiv: Why I Started With a Knowledge Graph](https://www.aiakiv.com/blog/aiakiv/en/devlog-2-first-commit)

**Next:** [Why Code and Fiction Belonged in the Same Prototype: The Real Problem Was Keeping Context](https://www.aiakiv.com/blog/aiakiv/en/devlog-4-code-and-fiction-in-one-prototype)

**What is AiAkiv?** AiAkiv is a shared memory for AI assistants. It keeps your decisions and the reasons behind them, so Claude, ChatGPT and your teammates can pick up where the last conversation ended. You can learn more at [aiakiv.com](https://aiakiv.com).
