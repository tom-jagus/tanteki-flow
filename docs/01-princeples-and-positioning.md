# Tanteki flow – Principles & Positioning

> **Tagline**  
> Simplified, value-oriented, developer-first workflow that turns ambiguous
> work into thin, testable slices. Lead with clarity, protect focus time, ship
> small increments, document decisions in readable artifacts – simple guardrails,
> visible outcomes, momentum without ceremony.

---

## 1. Why Tanteki flow exists

Most teams don’t struggle because they lack “process”. They struggle because:

- Work arrives as **vague blobs** that are hard to start and even harder to finish.
- Developers are buried under **ceremonies and status reporting** that don’t
  improve the work.
- Boards and backlogs turn into **theatre**: things move columns, but meaningful
  slices ship slowly.
- Decisions are made in calls and chats and then **disappear** – nobody can see
  why something is the way it is.
- Tools multiply, but there is no **simple, shared mental model** for “where this
  work is” and “what happens next”.

Tanteki flow exists as a **developer-first alternative** that:

- Turns ambiguous work into **thin, testable slices** that can actually ship.
- Protects **focus time** instead of packing calendars.
- Produces **lightweight, reusable artifacts** instead of endless meeting notes.
- Stays **tool-agnostic**, but expects:
  - One **canonical work board** where slices live.
  - A code repository (e.g., Git) as the source of truth for code and technical assets.

You don’t need to know Scrum, Kanban, or any other methodology to use Tanteki flow.
It is based on a few simple ideas: understand the problem, slice it thin, protect
focus, and write down important decisions.

It is opinionated enough to be useful, but small enough that a single team can
adopt it without an org-wide transformation program.

---

## 2. Who Tanteki flow is for

Tanteki flow is designed for:

- **Developers and tech leads** who want to ship useful increments without
  drowning in process.
- **Small product teams** (or sub-teams) that own a product, service, or
  capability end-to-end.
- **Freelancers / consultants** who need a clear, repeatable way to structure
  work with clients.
- Teams working primarily in **software, data, automation, and internal tools**.

Typical environment:

- A **single work tracking system** (GitHub issues, Linear, Jira, YouTrack, etc.)
  as the **canonical place where slices live**.
- A **Git-based repository** (or equivalent) as the source of truth for code,
  infrastructure, and Markdown docs.
- Mix of async tools (issues, docs, PRs) and **minimal meetings**.
- Need for **visible progress** and **clear decisions**, more than for
  heavyweight governance.

---

## 3. When to use Tanteki flow (and when not)

### 3.1 Good fit

Use Tanteki flow when:

- You want to **reduce ceremony** but not slip into chaos.
- Work often arrives as **ambiguous ideas**, tickets, or requests and needs shaping.
- You care about **slicing**: shipping small, demonstrable increments of value.
- You already have a board or tracker and want it to **reflect reality**, not theatre.
- You can influence how your immediate team works, even if the wider
  organization has its own “default” way of working.

Examples:

- A small product/dev team building a SaaS feature set.
- A data team building/maintaining **pipelines, models, and reports**.
- A solo developer delivering work for multiple clients and wanting **one
  consistent way of working**.

### 3.2 Not a good fit

Tanteki flow is likely **not** ideal if:

- You’re in a **heavily regulated, documentation-heavy environment** where the
  methodology is prescribed (e.g., strict industry standards).
- You must comply with a **company-wide process** with no room for local adaptations.
- Your main work is **non-knowledge work** (e.g., repetitive operations, factory
  floor tasks) where other systems are already optimized.
- You need a **portfolio / budget governance framework** for many programs and
  departments. Tanteki can inform how teams work inside those programs, but it
  isn’t a portfolio management system.

---

## 4. What Tanteki flow is (and isn’t)

### 4.1 Tanteki flow _is_

- A **developer-first workflow**: designed to protect focus, reduce friction,
  and make it easier to do good work.
- A way to **turn noise into thin, testable slices** that can be seen, tested,
  and shown.
- A small set of **guardrails and artifacts**: problem briefs, milestones (optional),
  slice cards, decision notes, and a simple workflow loop.
- A **tool-agnostic pattern** that fits naturally with a work board and Git-based
  repositories.
- A **language for decisions**: what we’re doing, why, and what we’re
  explicitly not doing right now.

### 4.2 Tanteki flow is _not_

- A complete **company-wide transformation program**.
- A replacement for all **product management discipline**.
- A catalog of rituals to fill your calendar.
- A dogmatic “follow this or you’re doing it wrong” system.

You can run Tanteki **inside** larger structures as a more effective way of
working within a team.

### 4.3 Work item structure (Brief → Milestone → Slice → Task)

Tanteki keeps a **small, stacked structure** to connect day-to-day tasks with
real value:

1. **Problem Brief** – value and scope
2. **Milestone** (optional) – meaningful grouping / target
3. **Slice** – primary unit of flow on the board
4. **Tasks** – local implementation checklist

#### 4.3.1 Problem Brief

- Captures **why this matters** and **what is in / out**.
- Focused on:
  - Problem / opportunity
  - Desired outcomes (value)
  - Constraints & non-goals
  - Appetite (how much we’re willing to invest)
- Usually a **Markdown doc** (e.g., `docs/briefs/<slug>.md`) and/or a special
  “brief” card in the tool.

#### 4.3.2 Milestone (optional)

- Groups several slices into something **visible to stakeholders**.
- Feels like a thin release or checkpoint.
- Expresses:
  - A name and short description
  - A target (date, metric, or clear condition)
  - The list of slices included
- Can be a dedicated card type or label plus a short doc that lists included slices.

Teams with simpler work can **skip explicit milestones** and move directly from
brief → slices.

#### 4.3.3 Slice (primary unit of work)

- The **core Tanteki unit** and the main card on the board.
- Designed to be:
  - **Thin, end-to-end** where possible.
  - Small enough to complete in **days, not weeks**.
  - Demonstrable: we can **show how it works**.
- Every slice should have:
  - Link to its **Problem Brief**.
  - Link to its **Milestone** (if used).
  - Acceptance criteria and “how we’ll show it works”.
- Lives as a **normal work item** in your tool: issue / ticket / story.

#### 4.3.4 Tasks (checklist inside the slice)

- Break a slice into **implementation steps** for assignees.
- Not separate work items in the main workflow:
  - No separate status columns.
  - No performance theatre.
- Can live as:
  - A checklist inside the slice card.
  - Personal notes or a dev’s scratchpad.

Tanteki cares that **slices move** across the board; tasks are just how an
individual gets that slice to “Done”.

#### 4.3.5 Tiny example

For a feature like improving sign-in reliability, you might have:

- **Problem Brief:**  
  “Improve sign-in reliability so 99.9% of login attempts succeed without
  manual support.”

- **Milestone:**  
  `M1 – Stable sign-in path` with a clear definition of done (e.g., success
  rate, error reduction).

- **Slices:**
  - Instrument login failures and surface a basic error report.
  - Implement a safer retry path for transient errors.
  - Improve error messages for common user mistakes.

- **Tasks (per slice):**  
  Implementation subtasks inside each slice card (branch, tests, DB changes,
  etc.), not separately tracked on the main board.

---

## 5. Core principles

These principles are the non-negotiables. If you remove them, it stops being
Tanteki flow.

### 5.1 Developer-first

- Optimize for **flow efficiency** and focus, not for meeting utilization.
- Prefer **async updates and clear artifacts** over recurring synchronous
  status calls.
- Minimize the number of distinct places where work “lives”. Less hunting, more doing.

### 5.2 Thin, testable slices

- The primary unit of work is a **thin, end-to-end slice** that can be tested,
  shown, and reverted if needed.
- Every slice should have:
  - A clear **problem link** (which problem brief it contributes to).
  - Observable **acceptance criteria**.
  - A small enough scope to be **completed in days, not weeks**.
- Avoid big, horizontal “backend only” or “UI only” tickets that don’t
  create end-to-end value.

### 5.3 Minimal ceremony, maximum clarity

- No recurring meeting exists without:
  - A clear **purpose**.
  - A simple **artifact** produced (decision note, flow review note, etc.).
- Prefer:
  - **Short, focused sessions** to unblock or decide.
  - **Persistent, written outcomes** that anyone can find later.
- Remove or reshape any ritual that does not **improve slicing, focus, or
  decision clarity**.

### 5.4 Tool-agnostic board, Git-native code

- Tanteki doesn’t force a specific vendor, but assumes:
  - One **canonical work board** (in whatever tool) where **briefs, milestones,
    and slices are visible**.
  - A Git repository (or equivalent) as the **source of truth for code and
    technical assets**.
- Artifacts such as briefs and decision notes are **Markdown-first**, stored:
  - Next to the code (e.g., `/docs`) or
  - In a shared docs repo, as long as it’s easy to link from slices.
- The board is a **reflection of reality**, not a theatre:
  - If the work is happening, it’s represented.
  - If nothing is happening, nothing is dragged “for show”.

### 5.5 Learning loops over perfect planning

- The loop **capture → clarify → shape → slice → build & verify → show & learn**
  matters more than detailed upfront plans.
- Each shipped slice should:
  - Teach something about the problem, the solution, or the system.
  - Feed back into future briefs, slices, and decisions.
- Tanteki favors **small bets and fast feedback** over big bets and long horizons.

---

## 6. What Tanteki flow feels like day-to-day

This section is intentionally concrete. If you only remember one thing from this
document, remember this: **you always know what the next slice is and why it matters**.

### 6.1 Your board

On a typical day, you see:

- A small number of **Problem Briefs** linked at the top or in a separate lane.
- One or two **Milestones** that describe near-term targets.
- A focused list of **Slices** moving left to right, through a simple set of
  states (for example):  
  `Inbox → Clarifying → Ready → In progress → Verify → Done`.

You pull the next **Ready** slice when you have capacity. You don’t start three
things “just in case”.

### 6.2 Your work

For each slice:

- You understand **which brief it supports** and **what outcome it contributes to**.
- You have a clear **acceptance criteria** and a way to **show the result**
  (screenshot, demo, test, metric).
- You keep a small **checklist of tasks** inside the card or in your own notes.
- When you’re done, the slice:
  - Meets the acceptance criteria.
  - Has links to code, docs, or other assets.
  - Is easy to revisit later if something changes.

### 6.3 Your conversations

Most of your communication looks like:

- Short async comments on slices and briefs.
- Occasional **focused sessions** to:
  - Shape new briefs.
  - Slice a bigger problem.
  - Review and learn from shipped slices.

After each session, you have **a small artifact**:

- Updated brief.
- List of new slices.
- Decision note explaining why a path was chosen or dropped.

There are **few recurring meetings**, and each one has a clear purpose and
produces something written.

### 6.4 Your week

In a typical week:

- You **shape or refine** one or two Problem Briefs.
- You **complete** several slices end-to-end.
- You **show** at least one slice result to a stakeholder or teammate.
- You **capture key decisions** so future you (or someone else) understands why
  things are the way they are.

Progress doesn’t mean “we moved many cards”; it means **more real slices are
done and visible**, and the team understands better what to do next.

---

## 7. Non-goals and boundaries

To keep Tanteki flow focused, a few explicit non-goals:

- **Not** a full portfolio / program management framework.  
  You can layer it under such frameworks, but Tanteki doesn’t prescribe
  budgeting or cross-org prioritization.

- **Not** a replacement for good product management.  
  It gives structure to problem briefs and decisions, but does not define how to
  discover markets or strategy.

- **Not** a performance management system.  
  It is about **work** and **flow**, not individual ratings.

- **Not** a compliance framework.  
  It can coexist with required controls, but doesn’t provide them out-of-the-box.

These boundaries are intentional: Tanteki is a **workflow for delivery and
decision clarity**, not a universal operating system for an entire company.

---

## 8. Summary

Tanteki flow is a **simplified, developer-first workflow** for teams that want:

- Clear **problem framing** with lightweight briefs.
- Small, **thin, testable slices** as the main unit of work.
- **Minimal ceremonies** that always yield a concrete artifact or decision.
- A board that **reflects reality**, and a Git-native way of working where **code
  and decisions are easy to link**.
- A simple, repeatable loop from **vague idea to shipped slice to captured learning**.

If a choice ever feels unclear, come back to the core question:

> Does this protect focus, improve slicing, or improve decision clarity?

If not, it probably doesn’t belong in Tanteki flow.
