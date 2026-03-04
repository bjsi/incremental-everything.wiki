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
A detailed popup for regular flashcards, enriched with FSRS analytics. Open it via the 🔬 button on the [Card Priority Display](#card-priority-display), or press `Ctrl+Shift+H` while a flashcard is showing.

<img src="./assets/flashcard-rep-history.png" width="900" alt="Flashcard Repetition History Popup" />

**Features:**
- **Rem Name Header**: Identifies the parent Rem holding the flashcard.
- **Date Summaries**: Next repetition, optimum next repetition (based on FSRS stability), date at which the card becomes stale, and current interval.
- **Total Review Time**: Aggregate time spent across all sessions.
- **SInc per grade**: Color-coded Stability Increase projections for Hard / Good / Easy.
- **History Table**: Every review with rating (color-coded), target vs. practice date, delay, interval, and per-step D, S, and SInc values.
- **Color-Coded Markers**: Visual markers distinguish standard reviews from reschedules, editor command reviews, and manual date resets.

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
The heavy-lifter. Opened via `/Priority` or standard keyboard shortcuts, this widget tracks Relative Percentile across your Knowledge Base. It features deep background syncing with your Card Priority queues and supports Absolute/Percentile sliders. 

<img src="./assets/priority-dialog.png" width="500" alt="Priority Dialog" />

### Light Priority Widget
The zero-lag alternative. Used heavily on Web and Mobile, this streamlined priority view strips out expensive KB tracking to allow rapid priority adjustment using keyboard arrows up and down to change integers in quick jumps.

<img src="./assets/light-priority-widget.png" width="400" alt="Light Priority Widget" />

### Sorting Criteria Menu
Central command for shaping your queue algorithm and shuffling randomness intervals.

<img src="./assets/Sorting-Criteria-randomness.png" width="500" alt="Sorting Criteria" />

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
