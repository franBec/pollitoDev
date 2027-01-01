---
author: "Franco Becvort"
title: "Warm lights factory"
date: 2027-01-01
description: "My warm lights factory in practice: the skills I joinked and the ones I wrote, guardrails that live in the build, a USD 12.30 a month harness, and the single review loop I run before every commit on my current project."
categories: ["Programming talk"]
thumbnail: /uploads/2027-01-01-warm-lights-factory/thumbnail.png
draft: true
---

This post is part of my [Programming talk blog series](/en/categories/programming-talk/), and it's the second half of [dark software factories](/en/blog/2027-01-01-dark-software-factories). There I went over the theory: factories where agents build everything and no human reads the code, and why they tend to rot the codebase while the tests stay green. My answer is to keep the lights on, and this post is the practical version: what my factory needs before it can run, and how I work on a real project with it.

Why "warm lights"? I like warm lights. At home I refuse to turn on the big white ceiling lamp and I live by the desk lamp instead. It's dim, it's yellow, and I can see everything I need to see. Full darkness makes me uneasy, and so does operating at stadium floodlights. Somewhere in between there's a level of light where I'm comfortable working, and that's also where I want my factories.

## The project

The project is a private monorepo where I'm porting two systems to Java 11, a version dictated by runtime and infrastructure limitations. One is the citizen portal of a municipality, the other is its procurement system. Both legacy apps are Grails 3 from the mid 2010s, both rewrites are Spring Boot 2.7 against the same SQL Server staging backups, and both UIs are Thymeleaf with htmx. The legacy repos are frozen and read-only, which means the spec is the old code: verbatim messages, exact validation order, recorded deviations when the rewrite does it better.

Sadly I can't share the codebase. What I can share is the shape of the thing and how I work on it, which is the part that transfers anyway.

## Prerequisites

### Skills

Skills are markdown files the agent loads when the task matches. I split mine in two groups.

The global ones travel with me to every project, and I introduced them in [a previous post](/en/blog/2026-12-02-guardrails-not-prompts):

- [caveman](https://github.com/JuliusBrussee/caveman), terse answers that keep every technical fact
- [grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling), interrogates my plans before any code
- [ponytail](https://github.com/DietrichGebert/ponytail), the smallest change that solves the task
- [no-comments](https://github.com/cursor/plugins/tree/main/pstack/skills/no-comments), kills comments that restate the code
- [unslop](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop), removes the AI tells from writing
- [cavecrew](https://github.com/franBec/nixos-dotfiles/tree/main/home-manager/opencode/skills/cavecrew), my own trio of subagents: one finds code, one makes small edits, one reviews diffs

Some of these are joinked literally, some are heavily modified for my taste and workflow. If you want any of them, follow their readme and install as indicated, or clone and customize to your needs and harness. Skills are markdown after all.

The custom ones created for this project are:

- `spring-hexagon`, the module anatomy and conventions for both apps
- `grails-to-spring`, the porting lifecycle: read the legacy, verify against schema and staging data, record deviations
- `pr-flow`, the delivery procedure: branches, verification, PR evidence
- `htmx-guidance` and `htmx-debugging`, for the UI stack, joinked from [htmx's own agent skills](https://github.com/bigskysoftware/htmx/tree/four/src/skills)
- `staging-e2e` and `staging-mssql-backup`, for running against the real staging databases

### Guardrails

The guardrails are where the factory gets its shape. Two things about them before any specifics.

First, not all of them existed on day 0, and none of them are set in stone. They grew as the project grew, and they change when the project changes. A guardrail is not a constitution, it's a check that earned its place.

Second, they're not all objective. Some force genuinely good constraints, like "no schema changes" or "no stored procedures in app code". Others force the code to be organized in a way I feel comfortable working with. That's totally subjective, my preferences and liking, because at the end of the day it's my codebase and I like to navigate it and read it sometimes. Yeah, I know, funny.

Most of them are convention tests, and a quick tour shows the range.

Some turn Java and Spring Boot best practices into build failures. `HexagonShapeTest` fails when a module stops being hexagonal, `WebPermissionConventionTest` fails any page route that doesn't name its permission, and `NoStoredProceduresTest` fails any stored procedure call in app code, because the legacy database objects stay untouched and unused. Its failure looks like this:

```text
HexagonShapeTest: <module> declares application/port/out/<Entity>RepositoryPort.java.
  CRUD modules go service -> JPA repository, with no port/out pair. Delete
  the port, or move the module to the outbound allowlist with a reason.
```

Some are pure taste. `WebRouteConventionTest` pins the URL naming, `StateLiteralConventionTest` pins the legacy state ids in one place instead of scattering magic numbers around, and `TemplateConventionTest` keeps the templates in the shape I like to edit them. Its failure looks like this:

```text
WebRouteConventionTest: GET /<entity>/detail/{id} is not a page route.
  Pages are server-rendered hypermedia: detail is /view/{id}, edit is
  /edit/{id}, create is /add. External contracts belong to @RestController.
```

And some are the ones I'd defend for any codebase, taste or not. `ModuleBoundaryTest` enforces the module boundaries, so no feature reaches into another one's internals. `CommentPolicyTest` enforces the comment policy: no narration, no javadoc essays, one fact in one home. And `TestLaneConventionTest` enforces that BDD is the default proof for user-visible behavior: a new unit test fails the build until it names why the browser scenarios can't reach that behavior. Its failure looks like this:

```text
ModuleBoundaryTest: <module-a> imports <module-b>.adapter.in.web.ThingController.
  Modules touch each other only through use-case ports. Import the port,
  not someone else's web adapter.
```

```text
dev.pollito.<app>.turnos.application.service.TurnoBookingLockTest:
write the scenario under src/test/resources/features, or add a
CURRENT_REASONS entry naming why Cucumber cannot reach it
```

The error message tells you what to do, which is half the reason this works.

This all sits at the top of [the trust pyramid from a previous post](/en/blog/2026-12-02-guardrails-not-prompts): a rule the build fails on beats a rule in prose, every time.

### An LLM harness

This is its own rabbit hole. There are many harnesses, many subscription plans, many ways to combine and switch between them, and I'm not going to pretend I surveyed the whole market.

My setup, from personal experience: [opencode v2 on desktop](https://opencode.ai/desktop), with an [opencode go](https://opencode.ai/console/go) subscription at USD 12.30 a month, running [deepseek-v4.1-flash](https://artificialanalysis.ai/models/deepseek-v4-1-flash) on the max variant. It's the best deal for the money I found. I never reached the monthly limit, and I'm not a light user: my history shows from 45 to 175 sessions a month on that model, 300+ over the last three months, most of them on this project.

The part that matters more than the price: the harness is model-agnostic. Skills, guardrails and commands live in the repos, not in the model. If I switch providers tomorrow, or a model disappears, the factory keeps running.

## How I run it

Now the workflow itself. A new feature goes more or less like this:

{{< mermaid >}}
flowchart TD
  Z[backlog, specs and notes] --> A["/next-slice in an old session"]
  A --> B[fresh session, paste the plan]
  B --> C{open decisions}
  C -->|I pick, or ask to rephrase| D[plan approved]
  D --> E[agent implements and runs the app itself]
  E --> F[cavecrew-reviewer subagent, fresh context]
  F -->|findings worth fixing| E
  F -->|no issues| G[commit and open the PR]
  G --> H[I scroll the diff]
  classDef human fill:#fdf3d8,stroke:#c8a24a,color:#5a4a1f
  classDef ai fill:#e8eef7,stroke:#5b7fb5,color:#1f3a5f
  class Z,D,H human
  class A,B,C,E,F,G ai
{{< /mermaid >}}

The yellow nodes are the human steps. The blue ones run on their own.

### Zero: the backlog

How does the LLM know what the "next slice" even is? Something has to keep track of what's done and what's left. This is step zero of the whole factory, and it's older than AI: the range goes from corpo tools like Jira, Trello or Redmine to plain markdown files in a special folder, version controlled or git ignored, whatever the devs on the project prefer.

In this repo it's markdown. A simplified tree of the folder, with what each file tracks:

```text
.opencode/plan/
├── roadmap.md        the wave order: what gets built, in which sequence
├── ledger.md         the decisions log, the hard constraints, the status per area
└── contexts/
    ├── <area-a>.md   one note per feature area, with a Pending list
    └── <area-b>.md   same shape; the next slice is the first open item here
```

The next slice is the first open item in a context note, reconciled against what the code actually shows.

There are spec-driven development frameworks built to help with exactly this step, like [GSD](https://github.com/open-gsd/gsd-core) and [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD). This step is not the make or break of a project, and you can quickly step in and out of a framework, or not even adopt one. Personally this is the part I vibe the most when starting a project.

### One: /next-slice

I run `/next-slice` in an existing session. It's a custom command, and in one sentence it drafts a handoff prompt for a fresh session to plan the next slice. The idea isn't mine: most spec-driven development frameworks have their own implementation of it, and the idea is the same in all of them. Check the backlog, compare it against the git state, determine what's next. Mine reads that backlog, gathers the legacy baseline hash, the database evidence and the code the slice will touch, then outputs exactly one markdown block that starts with `Paste this into a fresh session:`. Here is a redacted slice of a real output:

```markdown
Paste this into a fresh session:

You are planning <slice>: <title> for <app>. Work in <repo path>.
Start from main at <hash> (<subject>), last merged PR #<n>.
Do not assume features exist because the roadmap says so. Read the code first.

## Read first, in order
1. AGENTS.md
2. the roadmap, the ledger and the context note for this slice
3. the module this slice changes: entity, repository, service, port,
   controller, templates, feature file
4. the legacy file this slice replaces, at the recorded baseline hash

## Current state after the last increment
- what works today, where it lives, which routes and permissions are wired
- which prior-slice gaps this slice inherits

## Goal
Build:
- <what this slice adds>
Acceptance:
- <how we'll know it works>
Hard constraints that apply here: no schema changes, verbatim legacy
messages, one slice per PR, no comment unless it fits a policy category.

## What the plan must resolve
1. where the state transition lives, and what history it writes
2. which validation order the legacy app imposes, message by message
3. what the scenarios seed, and what stays mocked

## Output
Return open decisions in this shape, one item each:
- Fact. What the code, the legacy source or the restored DB actually does.
- Options. Two or three named alternatives, with trade-offs.
- Recommendation. One option and the reason.
- If you choose otherwise. The concrete change it implies.

End with `Reply "confirm N-M defaults" or name the numbers to change.`,
and a final line: `Ready for approval: <one-line scope>`.

No code or repo edits. Plan only. Wait for the user's go-ahead.
```

The design decision behind this command: planning and implementing never share a session. The planner gets a clean context and a written brief. The implementer gets a clean context and an approved plan. Nobody inherits three hours of chat scroll.

### Two: a fresh session plans

I open a fresh session and paste the plan. Most of the time as is. Sometimes I do small edits when I catch something that reads wrong, and the fact that I can catch those things is the point of keeping the lights on.

The planner comes back with "Open decisions", one per design question it couldn't settle from the code, each in that four-part shape: what the code actually does, the competing options with trade-offs, one recommendation, and what changes if I choose otherwise. I pick between the options, and when the choice isn't clear I say "explain it in other words" instead of picking blind. When a decision is about UI, it also generates HTML mockups side by side that I open in the browser. Here is a redacted example of what a plan looks like:

```markdown
## Open decisions

1. Where does the state transition live?
   - Fact. The legacy controller updates the row and writes its history
     entry inside the same request.
   - Options. (a) keep that order in the service, (b) move it after commit.
   - Recommendation. (a): the CAS token and the history stay atomic.
   - If you choose otherwise. Add an outbox table, a poller, and a scenario
     proving the out-of-order case.

2. What does the list show when the area filter is empty?
   - Fact. The legacy view shows every row when no area is selected.
   - Options. (a) keep that, (b) force a pick.
   - Recommendation. (a): verbatim parity with the legacy app.
   - If you choose otherwise. Add a validation message and record the
     deviation in the ledger.
```

Once the plan gets a LGTM, the same session moves to implementation.

### Three: the agent implements and checks itself

The agent implements the slice and runs the app itself so it checks its own work. In this repo that means:

- the test lanes: tiered gradle commands, from a fast no-database lane to the full suite
- the [Cucumber](https://cucumber.io/docs/) scenarios for the touched area
- screenshots, when the change is visible

The important part: the agent has to test behavior, not implementation. Driving the app like a user proves the feature works. Asserting that its own code matches itself proves nothing. I don't ask "does it work". The build and the BDD suite answer that.

### Four: the review loop, the only loop

Before every commit, the main session sends the uncommitted slice to a [cavecrew-reviewer](https://github.com/JuliusBrussee/caveman/blob/main/agents/cavecrew-reviewer.md) subagent. The reviewer starts with a fresh context, so it carries none of the assumptions from the main session, and judges the code. Findings come one line each, tagged by severity: red for bugs, yellow for risks, blue for nits, and a question mark when it needs author intent. No praise, no "looks good".

The main session reads the feedback and considers each finding. If one is worth fixing, it fixes it and sends the updated slice to a new reviewer subagent, which once again has a fresh context and no memory of the previous review. That loop, review, fix, fresh reviewer, is the only loop in my whole workflow, and it runs before a commit, not after a PR.

When a review comes back with no issues, the slice is done.

### Five: the PR gateways

The PR itself goes through gateways, and they all live in the repo. The template is the main one, redacted:

````markdown
## What and why
<!-- Two or three sentences. -->

## Flow
<!-- Required when the change alters a request or state flow. -->
```mermaid
sequenceDiagram
  actor User
  participant UI
  participant UseCase
  participant DB
```

## Verification
<!-- Exact commands and the observed result. "Tests pass" is not evidence. -->

## Screenshots
<!-- UI changes only, embedded as image attachments. A bare URL is a link,
     not an image, and the CI evidence job requires the embedded image. -->

## Checklist
- [ ] The fast test lane passes for every touched module.
- [ ] BDD ran for the touched area, or the change has no user-visible behavior.
- [ ] UI changes upload screenshots; no screenshot files were committed.
- [ ] This PR is open for review; I did not merge it without explicit approval.
- [ ] No direct push to `main`; the change arrives through this PR.
````

After the template, more gateways:

1. Branches follow `feature/<slug>` or `fix/<slug>`.
2. A CI job parses every mermaid block in the body, so a broken diagram can't merge.
3. A local pre-push hook refuses to push `main` directly.
4. The agent opens the PR, reports the URL and the check result, and stops there. Merging is my explicit instruction, always.

### Six: I scroll, and oddities become convention tests

In the PR I'm mostly scrolling, looking for antipatterns or things that look odd rather than really reading line by line. Call it lazy, call it smart, call it what you want. The heavy lifting already happened upstream: the plan was reviewed by me, the behavior was proven by the suite, and the diff was judged by a fresh-context reviewer. What's left for my eyes is the shape of the thing, and the shape is where taste lives.

Yes, there are times I catch odd behavior. Following poteto's guardrail policy, those become some kind of convention test, so the same oddity can't come back. A real one: in a recent hardening PR the review flagged broad catches swallowing errors. Instead of fixing them and hoping future LLM sessions don't reintroduce the pattern, the fix that stuck was a test that fails the build whenever a catch swallows without rethrowing, with an allowlist for the three audit interceptors where swallowing is deliberate:

```java
private static final Pattern BROAD =
    Pattern.compile("\\b(?:Exception|RuntimeException|Throwable)\\b");

@Test
void broadCatchesMustRethrow() { ... }
```

That's the whole flywheel. Every oddity I catch makes the next session's mistake impossible, and the factory gets a little more mine.

## It's a constant work in progress

I haven't got a grand conclusion, but I have three things I keep coming back to.

First: what I describe here works for me, and it is not applicable to every project to the finest detail. Each project has its own reality, its constraints, its risk profile. That's exactly why there is no common software factory. I think the developer skill that matters now is being able to grab the general tool that LLMs are, and adapt it to the project's context and limitations. The factories that fail are the ones where nobody adapted anything.

Second, this screenshot:

![A tweet from ThePrimeagen: I have officially hit the 'I cannot believe I use to program by hand' phase](/uploads/2027-01-01-warm-lights-factory/primagen-tweet.png)

The approach I explain here could be obsolete in the next six months. The models get better with every release, and every capability that moves into the model is one less thing my workflow has to carry. Some of it won't be obsolete though. The guardrails live in the build, not in the model, so they survive every release. The habit of proving work instead of asserting it survives. And the part where I decide where the lights go, that one is staying on my desk lamp setting for a while.

Third, and this one is a confession: calling what I do a factory is quite a stretch. A factory is many harnessed loops running at once. Mine is one slice at a time, with me standing next to it. Maybe some day the backlog fills itself and a fleet of reviewer agents argues with a fleet of implementer agents while I read. Until then: one slice at a time, warm lights, and markdown engineering.
