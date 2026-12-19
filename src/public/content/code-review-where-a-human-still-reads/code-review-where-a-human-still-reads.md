---
title: "Where a Human Still Reads the Code When Agents Write the PRs"
date: "2026-12-19"
slug: "code-review-where-a-human-still-reads"
excerpt: "When agents write most of the PRs, I read the critical changes myself, like payments or anything that could read the database. Changes that are easy to roll back can go on after an agent checks them."
thumbnail: "/images/code-review-where-a-human-still-reads-thumbnail.webp"
categories: ["AI/LLM", "AI Agents", "Software Engineering"]
---

# Where a Human Still Reads the Code When Agents Write the PRs

When a change touches something critical, a person has to read it. By critical I mean payments, core functions the business depends on, and security, for example an endpoint that could read the database. When a change is easy to roll back, I let it go further with an agent checking it, and I don't think it needs a big code review.

This is also how I work. If an element of the system is critical, I check and verify it myself. If it isn't, the change moves on, because it's easy to undo when something goes wrong.

## Code review does several jobs at once

When I ask what code review is for, I get a list. It prevents errors. It spreads knowledge about the codebase. It keeps out malicious changes, like a bad library. It covers compliance. It also checks whether the change makes sense at all.

Once the jobs are separate, I can ask which of them a person has to do. Below is my proposal.

| Job of the review | Who could take it over (proposal) |
| --- | --- |
| Preventing errors | Better CI/CD, tests and an agent reviewer |
| Sharing knowledge | Reviewing whole clusters of changes together, visualising what changed |
| Malicious changes | Hard rules about what is allowed to reach production |
| Compliance | Nobody. A person reviews the critical modules, for example payments |
| Does the change make sense | An agent that has the data and rejects changes itself |

Some other things work as signals of risk, and I count them separately from the jobs. A big PR is one, so I'd keep PRs small. A change in a shared library is another, because many places depend on it. How much I trust the author in a given repository also counts, and that can differ between repositories.

## What I learned from building a reviewer

At a previous company I built the first version of an LLM-based PR reviewer that ran in the CI pipeline on GitHub. It left one comment with findings sorted into critical, important and nice to have, and it didn't block the merge. Each repository had its own rules, written by the team that owned it.

With hindsight I think the comments add work for the developer. Today I'd let the reviewer do the review and the fixes, and the developer would check the critical elements, depending on the case.

## What easy to roll back means

The term for this is a two-way door. It comes from Jeff Bezos, who wrote in his [2015 letter to shareholders](https://www.sec.gov/Archives/edgar/data/1018724/000119312516530910/d168744dex991.htm) about Type 1 and Type 2 decisions. A two-way door is a decision you can reverse, so it can be made quickly. A one-way door is hard to reverse, so it needs more care.

For code, the simplest picture is a revert. A small change in a screen or in a script can be reverted, and then the system is back where it was.

I'd be careful with the word "easy", because a revert of the code doesn't always revert the effect. These are cases I'd look out for. A data migration may have already changed the data. An email or a notification may have already been sent. A change in a public API may already have been used by someone else. Security is another case: if an endpoint exposed data for an hour, the revert doesn't take that hour back. In these cases I'd treat the change as critical, even if the diff is small.

## What Anthropic reports

Anthropic described how it handled the growth of pull requests in [“Our PRs doubled every 45 days. Here's how code review kept up”](https://claude.dev/blog/our-prs-doubled-every-45-days/) (Mohamed Hegazy, 8 December 2026). It's the company's own data about its own tools and I haven't seen an independent check, so I read it as one example.

According to the post, by early November 96% of changes in their repositories went in with one human or fewer, and about a third had no human review at all, where policy allows. From June to October the revert rate fell from 4.9 to 1.6 per 1,000 merged changes, while they merged more than seven times as many changes. By the end of September their Code Review tool was catching close to 80% of the real incidents in their evaluation, which they also used to tune it.

For me the useful part is which areas always keep a person: billing, handling user data, security, logging in, managing credentials, and paths covered by industry regulations. It's close to my rule, although it comes from a much bigger organisation. The post also says that after zero-approval merges were allowed, people still asked for reviews and blocked their own changes until someone had looked at them. I take it as a sign that trust in this setup takes time.

## What I do with it

I look at two things. The first is whether the change is critical, meaning payments, core business functions or security. The second is whether I can roll it back easily. If the first answer is yes or the second is no, I read the change myself. Otherwise an agent checks it and the change goes on.
