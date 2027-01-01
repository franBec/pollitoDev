---
author: "Franco Becvort"
title: "Dark software factories"
date: 2026-12-31
description: "A friend asked me if I was doing 100% vibe coding and I couldn't answer cleanly. So I read a pile of posts about dark software factories: where the term comes from, how people build one, and why they fail."
categories: ["Programming talk"]
thumbnail: /uploads/2026-12-31-dark-software-factories/thumbnail.png
draft: true
---

This post is part of my [Programming talk blog series](/en/categories/programming-talk/).

## How it started

A few days ago a friend sent me this on WhatsApp.

![A WhatsApp conversation where a friend asks if I have any active development with AI, any project with full AI, like 100% vibe coding](/uploads/2026-12-31-dark-software-factories/hector-whatsapp.png)

> bro: do you have any active development with AI? Like, are you currently developing any project with full AI? Like 100% vibe coding?

I've been experimenting with AI workflows on personal projects for months and I still didn't have a clean answer. Worse: I've been yapping about this with my partner, a non-tech person, and at therapy, where the person asking about work is also a non-tech person. Every retelling came out different. My ideas were all over the place, and the polite confused nods I got back were not a good sign.

This post is me putting those ideas in order. It got long, so it ships in two parts. This one is the theory: what a dark software factory is, how people build them, and why they fail. The second one, [warm lights factory](/en/blog/2026-12-31-warm-lights-factory), is what I actually do in my own project, which is a lot less dark.

## Take out the pink colored glasses

If you've been coding long enough before AI, you may have been (un)lucky enough to come across some horrible code and wonder "who wrote this piece of crap", only to find out it was you, a year ago.

Slop existed before AI, and most people seem to have forgotten that.

So I don't buy the "past times were better" argument. Past times had slop hack fixes too. If you don't believe me, be my guest and have a laugh at these leaked codebase reviews:

{{< youtube R_b2B5tKBUM >}}

{{< youtube T-BoDW1_9P4 >}}

{{< youtube akZinGn4vgI >}}

{{< youtube zNdChCP0l_4 >}}

With that out of the way, let's get to the deal of the blog.

## What is a dark software factory

The "dark" part comes from manufacturing. [FANUC](https://www.organizedergi.com/News/5493/robots-the-maker-of-robots-in-fanuc-s-dark-factory), the Japanese robot maker, has run factories staffed by robots for decades:

> Dark factories, which are fully equipped with automatic systems and do not require human presence, are gaining more and more say in production day by day.

No humans on the floor, so nobody needs the lights on. Hence "dark", also called lights-out manufacturing. [Addy Osmani](https://addyosmani.com/blog/software-factories/) points out FANUC has been running them since 2001, and Xiaomi opened one of its own in 2024.

The "software factory" part is older than you'd think. Addy traces it to [Bob Bemer's paper](https://en.wikipedia.org/wiki/R._W._Bemer) "The economics of program production", from 1968. The dream back then was the same as now: make software a repeatable production process instead of the craft of isolated individuals. For half a century it mostly didn't stick, because stamping out ideas is harder than stamping out car parts.

Put the two together and you get the term. [Alexey Grigorev](https://aishippingblog.com/p/dark-software-factories) defines it plainly:

> The term "dark software factory" is a combination of two ideas: dark factories, also known as "lights-out manufacturing" and software factories.

The version that stuck is from [Dan Shapiro](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/). He lays out five levels of AI-assisted programming, from spicy autocomplete at level 0 to the software factory at level 5, and borrows the dark factory name for the top:

> Why Dark? Maybe you've heard of the Fanuc Dark Factory, the robot factory staffed by robots. It's dark, because it's a place where humans are neither needed nor welcome.

[Simon Willison](https://simonwillison.net/2026/Jan/28/the-five-levels/) then talked to a small team actually running one (they turned out to be StrongDM's AI team). He described the pattern like this:

> - Nobody reviews AI-produced code, ever. They don't even look at it.
> - The goal of the system is to prove that the system works. A huge amount of the coding agent work goes into testing and tooling and simulating related systems and running demos.
> - The role of the humans is to design that system, to find new patterns that can help the agents work more effectively and demonstrate that the software they are building is robust and effective.

Read that third bullet twice. The humans didn't disappear. They moved upstairs, from writing code to designing the machine that writes code.

## How to build one

The building blocks come from Addy's mental model, stacked from small to large.

### Loop, harness, and factory

A loop is one agent doing a single job on repeat: gather context, take an action, check the result, go again until some condition is met. The loops have to stay small. [HumanLayer's 12-factor agents](https://github.com/humanlayer/12-factor-agents/blob/main/content/factor-10-small-focused-agents.md) says it in one line:

> As context grows, LLMs are more likely to get lost or lose focus

Keep each agent at 3 to 10 steps, maybe 20, and the performance stays high. Bigger context, worse results.

A harness is everything around the loop: the sandbox it runs in, the tools it can reach, the memory that survives between runs, and the gates that decide what "done" means. Hand a raw model no harness and it will happily spin forever.

A factory is many harnessed loops running at once, fed by a queue of work and drained through a review gate. Feeding the queue is its own discipline. Alexey's research on factories that actually run found the same practices everywhere: have a task backlog, use spec-driven development to refine tasks, and have agents verify other agents. The backlog matters because agents have no long-term memory. The specs matter because an agent will happily fill the gaps in a vague task, just not the way you needed.

### Deliver code you have proven to work

Then the part I care about most: proving the work. [Simon Willison](https://simonwillison.net/2025/Dec/18/code-proven-to-work/) keeps repeating the same sentence:

> Your job is to deliver code you have proven to work.

The proof has to be honest, and that's where the traps live. [John Wilger](https://johnwilger.com/blog/somebody-has-to-design-the-factory/) learned them building a factory of his own:

- a command that finishes without an error hasn't proved it did its job: an agent could appear to finish a task without actually finishing it, so a deployment only counts as done when the live URL responds
- an approval shouldn't outlive the change it approved: once the code changes, the old LGTM describes code that no longer exists, so the checks rerun after every change
- authors shouldn't sign off on their own work: the session that wrote the code carries its own assumptions, so a separate agent reviews each task in a fresh session, unable to edit while judging

The last piece is knowing when to call a human. [Brian McQuay](https://brianmcquay.com/blog/going-dark/) built Sandstorm, a pipeline that takes tickets from backlog to merge, and his rule is to decide ahead of time when an agent needs to involve a person. Lower-risk work merges automatically. Higher-risk or ambiguous work stops and waits for him.

Drop the human review gate entirely, and that's the dark factory. Everything above it is the same machinery.

## Why software factories fail

[HumanLayer's Dex Horthy](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md) wrote the long version of this, and it's worth the read. The short version: he went full lights-off in July 2025. A few months later his team was digging through months of unread agent code trying to find out what broke, his cofounder spent two weeks in plain VS Code ripping patterns out by hand, and the project eventually got rewritten from scratch.

His diagnosis is about how these models are trained. Coding benchmarks reward a pass or a fail, one or zero. In that setup:

> there is no penalty for eroding codebase maintainability

The tests pass, the reward lands, and nobody measures the mess left behind:

> Tests give you feedback in seconds, but the cost function of bad architecture is measured in weeks, months, maybe even years

And you can't just delegate the judging either, because judging is the hard part:

> if a model could reliably tell good code from bad, it might have written the good version to begin with

There's a second debt on top. Addy calls it [comprehension debt](https://addyosmani.com/blog/comprehension-debt/): the gap between how much code exists and how much any human still understands. A dark factory takes it on as fast as it can, with the tests green the whole way. The bill shows up when adding a feature that used to take minutes starts taking hours, and when bugs you fixed five times come back a sixth.

Dex's conclusion is where I landed too:

> For now, the judge is you

Put the code review back. Do a little planning up front, to reduce the odds of a long and difficult review. Which brings me to the lights.

## Turn on some lights in the factory

[A lit factory](https://addyosmani.com/blog/software-factories/) is the same pipeline as a dark one, with the lights left on where judgment lives. The agents still do most of the building. A human reads what comes out before it ships. And the judgment doesn't only sit at the end of the line: the biggest chunk of it moves upstream, to the product, the design and the architecture, before an agent starts a loop. Reviewing a 200-line plan is cheaper than reviewing 2,000 generated lines.

In the next post I go from theory to my actual setup: the skills, the guardrails, the harness, and the one review loop I actually run. [Warm lights factory](/en/blog/2026-12-31-warm-lights-factory).
