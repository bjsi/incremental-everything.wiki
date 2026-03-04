# Plugin Widgets Reference
This page serves as a comprehensive visual and functional guide to every widget in the **Incremental Everything (Plus)** plugin.

## Table of Contents
- [In-Queue Widgets](#in-queue-widgets)
  - [Card Priority Display](#card-priority-display)
  - [Answer Buttons Info Bar](#answer-buttons-info-bar)
- [History & Progress Tracking](#history--progress-tracking)
  - [Flashcard Repetition History](#flashcard-repetition-history)
  - [IncRem Repetition History & Aggregated View](#increm-repetition-history--aggregated-view)
  - [Incremental Rem History](#incremental-rem-history)
- [Prioritization & Sorting Widgets](#prioritization--sorting-widgets)
  - [Full Priority Widget](#full-priority-widget)
  - [Light Priority Widget](#light-priority-widget)
  - [Sorting Criteria Menu](#sorting-criteria-menu)
- [Analysis & Visualization](#analysis--visualization)
  - [Priority Distribution Graphs (Document & KB)](#priority-distribution-graphs)
  - [Priority Shield Graph](#priority-shield-graph)
- [List & Overview Views](#list--overview-views)
  - [IncRem List & Main View](#increm-list--main-view)
- [Utility Popups](#utility-popups)
  - [Reschedule Widget](#reschedule-widget)
  - [Parent Selector](#parent-selector)

---

## In-Queue Widgets

### Card Priority Display *(Flashcards only)*
Displayed immediately below flashcards in the queue, this widget shows the card's priority, review statistics, and FSRS memory state.

<img src="./assets/DSR-stats.png" width="900" alt="Card Stats with FSRS DSR" />

**Features:**
- **Priority Indicator**: Shows the card's priority value (explicit, inherited, or default) with a color-coded badge.
- **Card Priority Shield**: A real-time counter showing how many of your highest-priority cards are still due. See [Priority Shield](Prioritization-&-Sorting#priority-shield) for details.
- **Reps & Time**: Total number of reviews and cumulative time spent on this card.
- **FSRS DSR Analytics**: Difficulty (D), Stability (S), and Retrievability (R) computed by the plugin's embedded FSRS v6 engine.
- **SInc (Stability Increase)**: The multiplier showing how much stability will grow after a successful review. Hover to see projections for Hard / Good / Easy.

<img src="./assets/DSR-stats-zoom.png" width="900" alt="Card Stats with SInc Zoomed" />

### Answer Buttons Info Bar *(Incremental Rems only)*
An info bar shown below the answer buttons when reviewing an Incremental Rem in the queue. It displays review stats, the [Priority Shield](Prioritization-&-Sorting#priority-shield) counter, and a **📊** button to open the [IncRem Repetition History](Getting-Started#repetition-history-widget).

<img src="./assets/reps-info-bar.png" width="600" alt="Answer Buttons Info Bar" />

---

## History & Progress Tracking

### Flashcard Repetition History *(Flashcards only)*
A detailed popup for regular flashcards, enriched with FSRS analytics. Open it via the 🔬 button on the [Card Priority Display](#card-priority-display), or press `Ctrl+Shift+H` while a flashcard is showing. Press `Esc` to close.

<img src="./assets/flashcard-rep-history.png" width="900" alt="Flashcard Repetition History Popup" />

**Features:**
- **Rem Name Header**: Identifies the parent Rem holding the flashcard, plus Card ID and Rem ID.
- **Total Reviews & Time**: Aggregate review count and cumulative time spent.
- **Date Summaries**: Next repetition scheduled, optimum next repetition (Last practice + Stability), date the card becomes stale (Last practice + 2× Interval), and current interval with stability ratio.
- **Retrievability Gradient**: R is displayed with a dynamic color gradient — red (≤ 70%) through green (100%).
- **SInc per grade**: Color-coded Stability Increase projections for 🟠 Hard / 🟢 Good / 🔵 Easy with hover tooltips showing projected stability.
- **History Table**: Every review with rating (color-coded), response time, target vs. practice date, delay, next interval, per-step D & S (in friendly units), SInc ratio, and pluginData.
- **Color-Coded Markers**: Visual markers distinguish standard reviews, queue reschedules (📅), editor command reviews (⌨️), and manual date resets.

📖 **Full documentation:** [Card Stats & FSRS Integration](Reviewing-Items-in-the-Queue#card-stats--fsrs-integration)

### IncRem Repetition History & Aggregated View *(Incremental Rems only)*
Two interconnected popups for Incremental Rems, both accessed via `Ctrl+Shift+H`:

- **Single History** — triggered on an individual IncRem (in the queue via the 📊 button, or in the editor via `Ctrl+Shift+H`). Shows the Rem's full repetition log: date, time spent, scheduled interval, priority at the time of review, and event type markers (📅 reschedule, ⌨️ editor review, etc.).

<img src="./assets/repetition-history-popup.png" width="400" alt="IncRem Repetition History Popup" />

- **Aggregated History** — triggered on a Document or Folder that contains incremental descendants. Displays a hierarchical tree of all child IncRems with aggregated metrics (total reps, total time, item count) for each node and its subtree. A toggle button in the header lets you switch between Single and Aggregated views.

<img src="./assets/aggregated-repetition-history.gif" width="600" alt="Aggregated Repetition History" />

The `Ctrl+Shift+H` command **intelligently routes** to the right view: Single for individual items, Aggregated for folders. If triggered on a flashcard, it opens the [Flashcard Repetition History](#flashcard-repetition-history) instead.

### Incremental Rem History *(Right Sidebar)*
A distinct widget that serves as a **chronological log** of IncRems you have recently viewed in the queue — unlike the popups above which show *per-item review details*, this widget tracks *what you saw and when*.
- Tracks up to 200 items, filtered by the current Knowledge Base.
- Searchable by text content; shows "seen X time ago" for each entry.
- Useful companion to the [History and Final Drill](https://www.remnote.com/plugins/final_drill_and_history) plugin.

<img src="./assets/incremental-history.png" width="400" alt="Incremental Rem History Widget" />

---

## Prioritization & Sorting Widgets

### Full Priority Widget
**Shortcut:** `Opt+P` (or `/Prioritize`, or the Change Priority button in the queue)

The comprehensive priority interface. Displays the item's absolute priority (0–100), its relative percentile rank within the Knowledge Base or a specific document, the closest ancestor's priority for inheritance context, and a color-coded slider. Best for deep analysis and scope comparison.

<img src="./assets/priority-dialog.png" width="500" alt="Priority Dialog" />

### Light Priority Widget
**Shortcut:** `Ctrl+Opt+P`

A zero-lag alternative that opens instantly by skipping expensive KB-wide calculations. Provides absolute-priority sliders for both Incremental Rem and Flashcard priorities, with keyboard arrows and acceleration for rapid adjustment. Ideal for routine adjustments on mobile, web, or during fast review sessions.

<img src="./assets/light-priority-widget.png" width="400" alt="Light Priority Widget" />

### Sorting Criteria Menu
**Access:** Three-dot menu in the top-right corner of the queue (or using the `Sorting Criteria` command)

Controls three aspects of your queue algorithm: **IncRem Randomness** (how strictly the queue follows priority order), **Flashcard Randomness** (used for [Priority Review Documents](Priority-Review-Document)), and **Flashcard Ratio** (the balance between flashcards and IncRems per session).

<img src="./assets/Sorting-Criteria-randomness.png" width="500" alt="Sorting Criteria" />

📖 **Full documentation:** [Prioritization & Sorting](Prioritization-&-Sorting) — covers the priority system, inheritance, all priority tools, sorting criteria, and the Priority Shield.

---

## Analysis & Visualization

### Priority Distribution Graphs
Understand the shape of your Knowledge Base prioritization. These graphs clarify exactly where you've clumped tasks using percentile distributions.

**Document Level:**
<img src="./assets/priority-graph-doc.png" width="600" alt="Document Priority Graph" />

**Knowledge Base Wide:**
<img src="./assets/priority-graph-KB.png" width="600" alt="Knowledge Base Priority Graph" />

These can also be output directly at the top of generated subsets:
<img src="./assets/priority-review-doc-graphattop.png" width="800" alt="Priority Review Doc Graph" />

### Priority Shield Graph
Monitors what percentage of priority material you're pushing through consistently.

<img src="./assets/Priority-Shield-for-Cards.png" width="700" alt="Priority Shield Graph" />

---

## List & Overview Views

### IncRem List & Main View
A comprehensive table representation. Provides filtering by Rem Type (PDF Extract, Web Highlght, etc), Due Dates, and priority modification *directly within* the rows.

<img src="./assets/increm-list-priority-and-review.gif" width="800" alt="IncRem List Workflow" />

---

## Utility Popups

### Reschedule Widget
Brings keyboard-driven rescheduling natively to Incremental items. Access it via the standard interval override shortcuts and use `Up` / `Down` arrows to accelerate interval days.

<img src="./assets/reschedule.png" width="400" alt="Reschedule Widget" />

### Parent Selector
Used when triggering an extraction from PDF and Web Highlights, offering a hierarchical selection tree to place specific highlights as children beneath structured header records.

<img src="./assets/Parent-Selection.png" width="600" alt="Parent Selector Hierarchy" />
