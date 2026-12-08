---
title: "Broken Windows and the Scout Rule When a Coding Agent Writes the Code"
date: "2026-12-12"
slug: "broken-windows-coding-agents"
excerpt: "A coding agent works with the code it finds next to the change, so the first code smell in a module can become the pattern for the next ten changes. The scout rule, a short catalog of smells and what to check in the agent's pull request."
thumbnail: "/images/broken-windows-coding-agents-thumbnail.webp"
categories: ["AI/LLM", "AI Agents", "Software Engineering"]
---

# Broken Windows and the Scout Rule When a Coding Agent Writes the Code

When I give a coding agent a task in an existing module, I work on the assumption that it takes its cues from the code around the change. If the neighbouring function is a 40-line method with six parameters, a new function written next to it will probably look similar. I haven't measured this, so treat it as a working assumption that I want to test, and I'll show below what the research says and what it doesn't.

Two old ideas fit this situation well. The first is the scout rule, which Robert C. Martin describes in *Clean Code*: leave the code a bit cleaner than you found it. The second is the broken windows theory, which comes from criminology and which Andrew Hunt and David Thomas brought into programming in *The Pragmatic Programmer*: one broken window that nobody fixes tells everyone that nobody cares, so more windows get broken. In code, once somebody has written a mess, it gets easier for everyone after them to do the same.

## What the research says, and what it leaves open

There are two preprints that look at what happens to repositories after they start using coding agents. Both are observational studies of open-source projects, and both are preprints.

He, Miller, Agarwal, Kästner and Vasilescu ([Speed at the Cost of Quality](https://arxiv.org/abs/2511.04427), v3) compared 806 GitHub repositories that adopted Cursor with similar repositories that didn't. They found a large but short-lived increase in development velocity: it was significant only in the first two months. The increase in static analysis warnings and in code complexity (both measured with SonarQube) lasted longer. In their main estimate warnings went up by roughly 30% and complexity by roughly 40%. The paper also reports a different complexity figure in a later section, so I'd read these numbers as approximate. The authors' model suggests that the growing warnings and complexity are a major reason why velocity slows down later.

Agarwal, He and Vasilescu ([AI IDEs or Autonomous Agents?](https://arxiv.org/abs/2601.13597)) looked at repositories where coding agents opened pull requests. They report that static analysis warnings rose by roughly 18% and cognitive complexity by roughly 39%, and that this persisted after the velocity gains faded.

These studies report how the quality metrics change after adoption, and the reason is left open. They don't test whether an agent copies the smells it finds, and I haven't found a study that does. So my assumption about copying stays an assumption. What the numbers give me is a reason to take the cleanliness of the code seriously when an agent works in it, and a reason to look at the agent's changes with static analysis and complexity in mind.

## The scout rule with an agent

The scout rule in its practical form is a small improvement of the code's structure, best in a separate commit. For example, you pull a variable out of a function so it can be injected, and you change no behaviour.

With an agent I would keep both parts of that sentence. The improvement is small, so it fits in a review without effort. The commit is separate, so the reviewer sees one commit that changes behaviour and one that only changes structure, and can check each against a different question. For the structural commit the question is whether the tests give the same results as before.

That last part is why I'd do it only where tests exist. I wrote about this in [What Will the Agent Check Its Result With?](/blog/what-will-the-agent-check-its-result-with): without a way to verify the result, a refactoring is a guess. In a module without tests the first scout commit is a test for the current behaviour.

## A short catalog of smells and what I'd check

A code smell is a place where the code still works but will soon be painful to change. The usual catalog groups them into five families. For each family below there is one typical example, and what I would look at when an agent has touched that code. These checks come from reasoning about the smells, and I haven't measured them on agents.

| Family | Typical smell | What to look at in the agent's change |
| --- | --- | --- |
| Bloaters | Long method, long class, long parameter list, primitive obsession | Did the change make a long method longer or add one more parameter? |
| Object-orientation abusers | `switch` or `if` chains that choose behaviour; a subclass that ignores what it inherits | Did the change add one more branch to an existing chain? |
| Change preventers | One change needs edits in many places; one class changes for unrelated reasons | How many files does a small change touch? |
| Dispensables | Dead code, commented-out code, classes that do almost nothing | Did the agent leave behind code that nothing calls anymore? |
| Couplers | One class reaching into another's data; long call chains | Did the change add one more `a.b.c.d` chain? |

Two of these have a standard remedy that is easy to show, so I'll show them.

### Primitive obsession and the value object

Business concepts passed around as plain numbers and strings:

```ts
function applyDiscount(price: number, percent: number, currency: string): number {
  return price - (price * percent) / 100;
}
```

Every function that works with money needs to know that `price` and `currency` belong together. A new function written by hand or by an agent will repeat the pair of parameters, and sooner or later one of them gets forgotten. A value object puts them together:

```ts
class Money {
  readonly amount: number;
  readonly currency: string;

  constructor(amount: number, currency: string) {
    this.amount = amount;
    this.currency = currency;
  }

  discountedBy(percent: number): Money {
    return new Money(this.amount - (this.amount * percent) / 100, this.currency);
  }
}
```

After this, the nearest code that the agent finds uses `Money`, and a new function has a natural place to take it from.

### A `switch` that decides behaviour and polymorphism

```ts
function shippingCost(carrier: string, weightKg: number): number {
  switch (carrier) {
    case "post":
      return 5 + weightKg * 0.5;
    case "courier":
      return 12 + weightKg * 0.8;
    default:
      throw new Error(`Unknown carrier: ${carrier}`);
  }
}
```

Each new carrier is one more `case`, and an agent adds it in the cheapest way, which is exactly one more `case`. The same chain usually exists in other places too (labels, tracking, returns), so every new carrier touches all of them. With polymorphism each carrier is a class with its own `cost` method, and a new carrier is a new class:

```ts
interface Carrier {
  cost(weightKg: number): number;
}

class Post implements Carrier {
  cost(weightKg: number): number {
    return 5 + weightKg * 0.5;
  }
}

class Courier implements Carrier {
  cost(weightKg: number): number {
    return 12 + weightKg * 0.8;
  }
}
```

I wouldn't do this for two carriers. A `switch` with two cases is fine. It turns into a smell when the same chain shows up in several places or the cases keep coming.

## STUPID, the list of things to avoid

Next to SOLID there is a less known list of the opposite practices: Singleton, Tight coupling, Untestability, Premature optimization, Indescriptive naming and Duplication. I don't want to go through all six, because most of them are covered by the catalog above and by the usual advice about names and tests.

One item is worth a second look when an agent writes the code: duplication. The point of this item is that duplication of behaviour is a problem, and that a wrong abstraction is worse than duplication. Agents like to extract a shared helper when they see two similar blocks. If the two blocks only look alike today and change for different reasons, the helper gets more and more parameters and flags, and it becomes a bloater itself. A question for the review is whether the two places have to change together. If they don't, leaving the duplication is the better option.

## What I would try

- Check the agent's change with static analysis and complexity next to the tests, since these are the metrics that moved in both studies.
- Ask for structural improvements in a separate commit from the change in behaviour, and only where tests cover the code.
- Fix the first smell in a module when you see it, as the broken windows theory suggests, so the next change has a better example nearby.
- In review, go through the catalog: did the change make a long method longer, add a branch to a chain, add a call chain.
- The instruction files are a separate place where a mess accumulates, and I described that in [Instruction Debt in CLAUDE.md and AGENTS.md](/blog/instruction-debt-drift-and-ballast).
