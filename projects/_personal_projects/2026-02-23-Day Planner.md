---
layout: post
title: "Day Planner: An AI-Assisted Task Scheduler"
subtitle: Intelligent scheduling that keeps humans in control
tags: [Task Planning, FastAPI, Vue.js, LLM, ADK, Ollama, Scheduling, Python]
comments: true
---

For a personal project, I built **Day Planner**—an AI-assisted scheduling system that helps you organize tasks, plan your day, and execute plans with confidence. The key principle: the system is intelligent because it **decides when to reason**, not because it uses an LLM everywhere.

## Status: MVP

This project is a **minimum viable product**. I deliberately cut development short at this stage to avoid scope creep and ship a focused, working system. The deterministic scheduler, task management, and preview-confirm flow work end-to-end. What's intentionally out of scope: recurring tasks, team collaboration, calendar sync integrations, and advanced analytics. The modular architecture means these features can be added later without reworking the core.

## Motivation

Most planning tools fall into two camps:
- **Fully deterministic:** Fast and predictable, but inflexible.
- **LLM-first:** Powerful but expensive, slow, and hard to debug.

I wanted something in between: a planner that works completely offline with simple rules, but can optionally call an LLM for complex scenarios. Human approval before any calendar changes. No hidden LLM costs.

```
┌─────────────────────────────────┐
│  User Input                     │
│  (Chat / Commands / Buttons)    │
└──────────────┬──────────────────┘
               │
        ┌──────▼──────┐
        │  Controller │ ← Decides: LLM needed?
        └──────┬──────┘
               │
      ┌────────┴────────┐
      │                 │
  ┌───▼─────┐      ┌────▼──────┐
  │Determine│      │  LLM      │
  │istic    │      │  Planner  │
  │Scheduler│      │           │
  └────┬────┘      └───┬───────┘
       │               │
       └───────┬───────┘
             ┌─▼─────────┐
             │  Preview  │ ← User-in-the-loop
             │           │
    ┌────────┴────┬──────┴───────┐
    │             │              │
┌───▼────┐   ┌────▼────┐   ┌─────▼────┐
│ Confirm│   │ Cancel  │   │Execution │
│        │   │         │   │(Module F)│
└────────┘   └─────────┘   └──────┬───┘
                                  │
                         ┌────────▼────────┐
                         │ Task Store      │
                         │ Calendar        │
                         └─────────────────┘
```
*System layers: deterministic core + optional LLM reasoning*

## What It Does

**Day Planner** manages your tasks, understands your calendar, and proposes optimal schedules:

- **Add tasks** with deadlines, priorities, and energy requirements
- **View availability** and detect calendar conflicts
- **Schedule deterministically** using heuristics (no LLM needed)
- **Preview plans** before committing them to your calendar
- **Explain decisions** when you ask "Why is this task at 3pm?"
- **Work fully offline** — LLM is entirely optional

## Architecture: Modular by Design

The system is built in nine independent modules, each with a single responsibility:

1. **Task Management** — CRUD operations (no LLM)
2. **Calendar Abstraction** — View events and availability (no LLM)
3. **Scheduling Utilities** — Heuristic-based task placement (no LLM)
4. **Controller** — Routes input and decides if LLM is needed
5. **Planner Agent** — Optional LLM for complex optimization
6. **Executor** — Write confirmed plans to calendar (no LLM)
7. **Reconciliation** — Handle task completion (no LLM)
8. **Explanation Agent** — Optional LLM to explain decisions
9. **Preview & Confirmation** — Two-phase commit (no LLM)

**Key rule:** Slash commands (`/add`, `/schedule`, `/done`) are always deterministic. Free-form chat optionally escalates to the LLM.

![Day Planner UI screenshot](/assets/img/day_planner_home.png)

*Web interface with scheduled blocks, chat and response panel*

## The Decision Gate

Here's where it gets interesting. When you ask to `/schedule`:

1. The system attempts **deterministic scheduling** using simple heuristics (sort by deadline, avoid conflicts, respect energy levels).
2. If that works → create a preview, done. No LLM.
3. If there are conflicts or ambiguity → escalate to LLM for optimization.
4. Either way, you review the **preview** and approve with `/confirm` before anything writes to the back-end.

This explicit, two-phase approach means:
- No surprises
- Full control over when LLM is used
- Predictable costs (0 or 1 LLM call per plan)

## Implementation Highlights

- **Backend:** FastAPI + SQLite for task persistence
- **Frontend:** Vue.js single-page app with real-time updates
- **LLM:** Google Gemini, Local LLM (ollama/gemma3:12b) → (configurable)
- **Timezone-aware:** Handles GMT+1 / Central European Time
- **Fully tested:** Test coverage for core modules

![Day Planner workflow gif](/assets/gifs/day_planner_flow.gif)
*Add task → Schedule → Preview → Confirm*

## Key Features

### Slash Commands (Deterministic)
```
/add "Write report" 90 by Friday
/schedule
/confirm
/done task_123
/free today
/help
```

### Free-form Chat (Optional LLM)
```
Help me reorganize my week, I'm overwhelmed
Why is the meeting at 3pm?
What should I focus on today?
```

### Preview & Confirmation
Review proposed schedules before they hit your calendar. Cancel anytime with `/cancel`.

![Day Planner preview panel](/assets/img/day_planner_preview.png)

*Preview shows proposed blocks before confirmation*

## Design Philosophy

- **Deterministic by default** — All core features work without AI
- **LLM as advisor, not executor** — You approve everything
- **Explicit control** — You decide when AI gets involved
- **Predictable costs** — Minimal, optional LLM calls
- **Works offline** — No internet required for basic operations

## Lessons Learned

1. **Modular architecture pays off.** Each layer is independently testable and replaceable. Swapping the LLM later is trivial.
2. **Two-phase commits are powerful.** Preview + confirm eliminates surprises and gives users confidence.
3. **Not all tasks need an LLM.** Heuristic-based scheduling works well for 80% of cases, keeping costs low.
4. **Explicit routing matters.** Being clear about *when* the LLM is invoked makes debugging and auditing much easier.

## Try It Out

The project is open-source. To run it locally:

```bash
# Backend
uvicorn app:app --reload

# Frontend (separate terminal)
cd frontend && npm run dev
```

Visit `http://localhost:5173` to access the web UI.

Check out the [repository](https://github.com/wardvdnb/day-planner-agent) for deeper dives into each module.

---

*Day Planner demonstrates that intelligent systems don't require LLMs at every step—they require thoughtful architecture and explicit control.*
