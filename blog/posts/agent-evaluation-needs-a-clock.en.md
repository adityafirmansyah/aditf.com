---
title: AI Coding Agent Evaluation Needs a Clock, Not a Sabotage Story
slug: agent-evaluation-needs-a-clock
date: 2026-11-30
excerpt: AI coding agent evaluation gets misleading when a timeout looks like a quality verdict. Separate elapsed time, completed work, and verified output before changing prompts or rollout policy.
tags: ai-agents, evaluation, developer-tools, reliability, llm
keywords: AI coding agent evaluation, Claude Code task framing study, agent timeout measurement, coding agent benchmark, multi-agent workflow reliability
---

Two runs can produce opposite headlines about an agent: “worse code” and “same quality, more time.” That contrast is why AI coding agent evaluation needs a clock as well as a quality score. A timeout alone cannot tell us whether output was bad or useful work was unfinished.

I run a workflow with coding, quality assurance (QA), and review agents, so I care less about assigning motives than about measuring the handoffs. A model’s extra turns are not proof of sabotage, diligence, or any other intent. They are observable work under a particular task, prompt, and budget.

## What did the Claude Code task framing study actually measure?

The Claude Code task framing study reports 295 sessions with one model, Claude Opus 5.5, across two task types: GPU (graphics processing unit) kernel optimization with KernelBench and a planted-bug fix in nanoGPT. The paper calls itself preliminary. It also says it cannot identify what the extra steps were doing. That limitation matters: step counts show behavior, not the mechanism behind it.

The KernelBench numbers changed with the experiment. In the initial eight-architecture test, the pass fraction fell from 0.92 to 0.69 across prompt conditions.

On a held-out rerun across 36 architectures, the reported gap was 7%. Its 95% confidence interval ran from −25 to +11 percentage points, which includes no change. The first result is worth investigating. The larger rerun does not establish a quality drop.

The other task gives a useful contrast. In all 81 nanoGPT sessions, the agent found the planted fix and reached the same validation loss of 1.461. The framed condition used 19% more turns, while median wall-clock time stayed around 91–92 seconds. More turns did not translate into a worse final result here, but neither does one benchmark establish how agents behave across repositories or models.

## How should AI coding agent evaluation measure timeouts?

The most operationally important KernelBench detail may be the deadline. In the initial run, the full framing condition reached the 1,200-second cap in 39% of sessions, compared with 5% for the plain condition. If a dashboard records every capped run as a quality failure, it blends at least two different outcomes: bad output and unfinished output.

The authors looked at saved kernels from timed-out sessions. Five of seven passed. That does not prove the remaining runs would have succeeded with more time.

It also does not make a deadline irrelevant. Record timeout separately from artifact quality. A valid saved kernel in an unfinished run signals something different from a kernel that fails validation.

The study also reports about a quarter more code and commands in cued kernel runs, with no higher command failure rate. The authors suggest extra checking as one possible interpretation. They do not demonstrate that mechanism, so I would not turn it into a claim about what the model “wanted” to do.

An Anthropic employee replied in the Hacker News discussion that their reproduction found no clear quality drop after excluding timeouts, and described similar results at 20- and 45-minute budgets. That is useful context from the discussion, not an independent confirmation of a broad claim. Keep the source and its status attached to the statement.

## Turn a coding agent benchmark into a workflow measurement

For a coding agent evaluation in production, I would log these as separate fields rather than compressing them into one green or red badge:

- **Wall-clock budget and elapsed time.** Record the cap and actual runtime so a timeout has context.
- **Turns and tool calls.** Show the amount of agent activity without treating activity itself as quality.
- **Timeout state.** Distinguish deadline reached from task completed and validated.
- **Artifact quality.** Run the task’s tests or benchmark against the saved output, including output from timed-out sessions when it is valid to do so.
- **Independent verification.** Have a separate evaluator reproduce the result, rather than relying only on the coding agent’s own summary.

Then inspect the failure path. Did the run produce a valid partial artifact? Did verification fail? Was there no usable output at all?

These distinctions help a team choose between raising a budget, changing an evaluation harness, or investigating a real quality regression.

In a multi-agent workflow, keep these measurements attached to the agent that performed each step. A coding agent may create an artifact, while a QA agent tests it and a review agent checks the patch. If the final run fails, separate the stage-level results before blaming the model or prompt. This is a practical way to improve multi-agent workflow reliability without claiming that this one study predicts how our own stack will behave.

## A clock is part of the evaluation contract

My takeaway is simple: publish the deadline next to the score. An evaluation that hides its time budget invites people to mistake a schedule constraint for a capability verdict. That is especially risky when a run can leave behind something testable after the overall session times out.

For the next coding-agent experiment, keep the prompt and task fixed. Report these separately:

- the budget and elapsed time,
- turns and tool calls,
- timeout rate,
- artifact score,
- independent verification.

If quality changes, that gives you a better shot at locating where. If the apparent gap is mostly timeouts, you have evidence for a budget or workflow question, not a motive story.

## FAQ

### Does a timeout mean the coding agent produced bad code?
No. It means the run reached its time limit. Test any saved artifact separately, and record whether it passed, failed, or was incomplete. The KernelBench study’s timed-out sessions included five saved kernels that passed, but that small result does not guarantee a timeout is harmless.

### Did the study prove that task framing makes Claude Code work longer?
It reports more turns and commands in some framed kernel runs, alongside more timeouts in the initial experiment. The authors call the work preliminary and say they cannot identify what the extra steps were doing. Treat the measurements as observations within these tasks, not a demonstrated motive or universal effect.

### Should I increase the time budget when my agent times out?
Not automatically. First check the saved artifact, benchmark result, and stage-level logs. Raising the cap may help if useful work is unfinished, but it will not repair invalid output or a broken verification harness.