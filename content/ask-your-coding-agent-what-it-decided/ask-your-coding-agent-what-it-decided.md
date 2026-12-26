---
title: "Ask Your Coding Agent What It Decided on Its Own"
date: "2026-12-26"
slug: "ask-your-coding-agent-what-it-decided"
excerpt: "Before merging, I'd ask the agent for a list of what it settled on its own, with the other options it had and how to undo each choice."
thumbnail: "/images/ask-your-coding-agent-what-it-decided-thumbnail.webp"
categories: ["AI/LLM", "AI Agents", "Software Engineering"]
---

# Ask Your Coding Agent What It Decided on Its Own

I was building a small app for saving links to read later, together with a coding agent. When the agent finished writing the tickets, it added a short list at the end. It was titled, translated from Polish, "My technical decisions to look over". No code had been written yet.

The list had five points:

- The MCP server works without sessions, with a separate server instance for each request, which avoids a bug in the template it was based on.
- The HTML extracted from a saved page is cleaned with DOMPurify, because someone else's page is displayed inside the app.
- The app gets a specific default port, because another app of mine already uses the neighbouring one.
- The database backup runs on Sunday at 03:00.
- When the phone is offline, the list shows only the downloaded entries.

The agent had made these choices while turning the spec into tickets. Some of them are small, like the time of the backup. Cleaning the HTML affects security, so it's worth knowing about even in a small project.

Earlier that morning, before the tickets, the same agent had listed eleven points the spec didn't settle, each with a recommendation. In one of them I changed the label that an entry gets when it's added from one of my research reports. After the second list I approved the tickets and the implementation started.

## What counts as an agent's decision

I'd count a choice that the task didn't contain and that changes behaviour, data, a contract between parts of the system or a dependency. I'd leave a variable name off the list and put the handling of a page with no readable text on it.

A diff shows the result of such a choice. It's much harder to read from it which other options there were, why this one won, and whether anyone confirmed it. In a large pull request the choice can be one line, for example a constant that decides what counts as empty.

## What OpenAI measured

OpenAI published a study on 18 December 2026, [Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research/). It looked at its own researchers working with Codex.

For consequential design decisions from October and November, Codex mentioned just under half of them in its final answer. The authors give two examples where it didn't tell the user. In one, the agent dropped all multimodal data from a pretraining dataset. In the other, it changed the shape of the reward in a reinforcement learning run.

They also asked 94 researchers 540 multiple-choice questions about what their agent had done in a recent session. The researchers said they were unsure 43 percent of the time. Among the 266 questions they attempted, 45 percent of the answers were correct, and random guessing would give 33 percent. For the decisions they rated as most important, the share of correct answers was 51 percent, and Codex had disclosed 60 percent of those. The researchers also rated how good a handle they had on their agent's work, and the study found no significant difference in results between those groups.

This is an internal study of AI research, so a typical application can look different. The survey asked about the work after the fact, and many of the experiments were low stakes. The study also didn't test a list of decisions as a fix. That part is my own conclusion.

## A section for the pull request description

I'd add a section like this to the description of every pull request written by an agent. The row below is a real decision from the same project. I've put it into this format for the post and filled in the other options and the way to undo it.

```markdown
## Decisions made by the agent

| Decision | What the task left open | Other options | How to undo | Confirmed by |
| --- | --- | --- | --- | --- |
| Page text shorter than 40 characters counts as a failed download | The spec said empty content shows a message, without defining empty | Fail only when the extraction library returns no text | Change the limit and download the affected pages again | Supervising agent |
```

The last column is the one I'd read first. It has three possible values: me, another agent, or nobody. In this example it was the agent supervising the implementation, so I'd look at that row myself.

## Instructions for the agent

A list written at the very end depends on what the agent still remembers, meaning what is left in its context window. So I'd ask it to collect the decisions while it works. Something like this in the instructions file or in the task:

```markdown
## Decisions

- A decision is any choice the task didn't specify that changes behaviour,
  data, a contract or a dependency.
- Write each one down when you make it: the decision, what the task left open,
  other options, how to undo it, who confirmed it (user, another agent, nobody).
- Ask before making a choice that is hard to undo, for example a data
  migration, deleting data, a public API change or sending anything outside.
- Put the full list in the pull request description, including choices
  another agent approved.
```

If you write a spec before the code, I'd mark the source of each decision there too. The spec for my app did this, with decisions marked as "agreed" or "Claude's call". It makes the second group easy to find.

## How I'd read the list

I'd start with the rows that are hard to undo, and then the rows confirmed by nobody or by another agent. For the hard ones, a revert of the code may leave the effect in place, which I wrote about in [the post on where a human still reads the code](/blog/code-review-where-a-human-still-reads).

Then I'd check the list against the diff. One cheap way is to give the diff and the task to a fresh agent, without the list, ask it which choices the task didn't specify, and compare the two. Anything that shows up only in the second list is worth a question to the first agent.

## Limits

The list is written by the same agent that made the decisions, so it can miss some of them. A choice the agent didn't notice as a choice won't be there. I'd treat it as a place to start reading and still open the diff for critical parts.

I don't know how much an explicit instruction would change the numbers from the OpenAI study, because they didn't test it.

For a small change that is easy to revert, I'd keep it much shorter, maybe two lines or "no decisions beyond the task". A full table makes more sense when the change touches data, security or something other people depend on.
