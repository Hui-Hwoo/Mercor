# Support Triage Autopilot

**Time: ~40 minutes.** You won't finish everything — what you build first and what you cut is part of the signal. You're the architect; the AI is the implementer.

## Context

You are the head of support at a B2B SaaS — and you are a team of one. 200 tickets/day come in across email and chat, and there's no one to hand them to. Hiring your way out isn't on the table; you're going to build your way out instead.

The plan: an army of AI agents that triage, prioritize, route, and draft responses on your behalf — so a single person can run a support org that would normally take a whole team. You stay in the loop as the operator; the agents do the volume.

This is the first piece of that army: a triage autopilot that turns the daily surge into a ranked, pre-drafted queue you can clear in a fraction of the time.

## Your task

Build an AI-powered support triage tool that ingests a batch of incoming tickets, auto-classifies them, assigns priority using an impact/urgency matrix, and drafts first responses — so you, the one-person support team, can stay on top of all 200.

- Decide what needs to be built: figure out the requirements and what matters most to a one-person operator drowning in volume.
- Decide prioritization — what's in and out of scope — and explain why you'd prioritize each feature and what you'd need to deliver it.
- Then use an AI prototyping tool of your choice to build a demo of what this could be.

**Tooling.** Use whichever AI tools you like — Claude, GPT, Gemini, your own setup or subscriptions. Mock the model calls if that's faster for you. No tool is out of bounds.

The synthetic ticket data is in `tickets.csv`.

## Your demo should

- Show a queue of tickets, each with a topic/category and an **Impact** and an **Urgency**.
- Compute and display a **Priority** from Impact + Urgency, using explicit logic you can defend.
- Draft a first response for the top 5 tickets.

Your schema and your priority formula are your call — that's part of what we're evaluating. These are the minimum observable outputs; you may change them, and you'll be judged on your reasoning and on what you ship.
