# Plugin Widgets Reference
This page serves as a comprehensive visual and functional guide to every widget in the **Incremental Everything (Plus)** plugin.

## Table of Contents
- [In-Queue Flashcard Statistics](#in-queue-flashcard-statistics)
  - [Card Priority Display](#card-priority-display)
  - [Answer Buttons Action Bar](#answer-buttons-action-bar)
- [History & Progress Tracking](#history--progress-tracking)
  - [Flashcard Repetition History](#flashcard-repetition-history)
  - [Aggregated Repetition History](#aggregated-repetition-history)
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

## In-Queue Flashcard Statistics

### Card Priority Display
Displayed immediately below flashcards in your queue, this widget offers real-time insights into your review analytics and card importance.

<img src="./assets/DSR-stats.png" width="900" alt="Card Stats with FSRS DSR" />

**Features:**
- **Reps & Time**: See exactly how many times you've reviewed the card and your cumulative effort in minutes.
- **FSRS DSR Analytics**: Displays the current Difficulty (D), Stability (S), and Retrievability (R) percentages calculated natively by the plugin's embedded FSRS logic.
- **SInc (Stability Increase)**: Displays the multiplier for how much your stability will increase upon a successful review.
- **Priority Indicator**: Shows the explicit, inherited, or default priority value given to the card.

<img src="./assets/DSR-stats-zoom.png" width="900" alt="Card Stats with SInc Zoomed" />

### Answer Buttons Action Bar
A sleek, unobtrusive toolbar that handles queue progression and houses the Priority Shield and Repetition History trackers. Click the **📊** button to open the detailed History view.

<img src="./assets/reps-info-bar.png" width="600" alt="Repetition History Info Bar" />

---

## History & Progress Tracking

### Flashcard Repetition History
A detailed popup modeled after RemNote's Practice History but specifically focused on Incremental Rems and FSRS alignment. Press `Esc` or click away to close it.

<img src="./assets/flashcard-rep-history.png" width="900" alt="Flashcard Repetition History Popup" />

**Features:**
- **Rem Name Header**: Quickly identifying the parent concept holding this flashcard.
- **Total Review Time**: An aggregate summing total session minutes.
- **Optimum Next Repetition Date**: Provides an analytically ideal date your FSRS settings project you should practice to achieve a 90% recall capability.
- **Color-Coded Feedback**: Differentiates Manual Ease adjustments from Reschedule events and standard queue answers.
- **Detailed FSRS Rollup**: View Difficulty and Stability progression *per review step*.

<img src="./assets/repetition-history-popup.png" width="400" alt="Repetition History Small Popup" />

### Aggregated Repetition History
When triggered from a high-level Document or Folder, this widget maps the entire tree of progress metrics across all descendants. 

<img src="./assets/aggregated-repetition-history.gif" width="600" alt="Aggregated Repetition History" />

### Incremental Rem History
Located reliably in your Right Sidebar, this widget functions as a chronological log of all your recently seen Incremental Rems.
- Tracks up to 200 items.
- Sortable and searchable by text.
- Perfect companion to standard Flashcard History implementations.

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
