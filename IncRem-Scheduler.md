# IncRem Scheduler

This page explains how the plugin calculates the **next review interval** each time you press **Next** on an Incremental Rem in the queue.

> [!NOTE]
> "Interval" here means _days until the next review **after** pressing Next_. This is separate from the **Initial Interval** setting, which controls how many days pass between tagging a Rem as incremental and its first appearance in the queue (before any review happens).

---

## Default Scheduler (Exponential)

The default scheduler uses a simple **exponential** formula:

```
interval = ⌈Multiplier ^ N⌉  days
```

where **N** is the review number (1st, 2nd, 3rd…) and **Multiplier** is a configurable setting (default `1.5`).

### Example progression (Multiplier = 1.5)

| Review | Exponent | Raw | Interval |
|--------|----------|-----|----------|
| 1st | 1.5¹ | 1.50 | **2 d** |
| 2nd | 1.5² | 2.25 | **3 d** |
| 3rd | 1.5³ | 3.38 | **4 d** |
| 5th | 1.5⁵ | 7.59 | **8 d** |
| 8th | 1.5⁸ | 25.63 | **26 d** |
| 10th | 1.5¹⁰ | 57.67 | **58 d** |

### Strengths

- Extremely simple — only one setting to tune.
- Grows naturally for items you only need to revisit a few times.

### The problem with pure exponential growth

Incremental Rems cover a **wide range of processing depth**. A single Rem may be:

| Stage | Example | Typical reviews |
|-------|---------|-----------------|
| 📕 Raw import | An entire PDF book | 20–50+ |
| 📄 First extract | A chapter or section | 10–20 |
| 📝 Refined extract | A paragraph | 5–10 |
| 💡 Atomic fact | A sentence to cloze | 2–4 |

With the default scheduler:

- **Books/chapters (many reviews needed):** After the 8th review the interval is already **26 days** and keeps growing. This means you'll barely touch the material, making it nearly impossible to finish processing.
- **Single sentences (few reviews needed):** The early intervals might feel too short (2 → 3 → 4 days) when you've already extracted the key idea and just want to space things out.

---

## Beta Scheduler — Saturating Curve ✨

> Enable this via **Settings → Use Beta Scheduler (Saturating Curve)**.

The beta scheduler solves both problems with a **saturating curve** that:

1. **Starts at a comfortable interval** you choose (default **5 days**).
2. **Gradually approaches a ceiling** you set (default **30 days**), growing slower the closer it gets.
3. **Never exceeds the ceiling**, so high-volume items are always revisited in time.

### Formula

```
interval = ⌈ firstReviewInterval + (maxInterval − firstReviewInterval) × (N−1) / (N−1+4) ⌉
```

The constant `4` controls how quickly the curve saturates: by review 5 you're **halfway** between your first-review interval and the max.

### Example progression (First Review Interval = 5, Max Interval = 30)

| Review | Fraction | Interval |
|--------|----------|----------|
| 1st | 0 % | **5 d** |
| 2nd | 20 % | **10 d** |
| 3rd | 33 % | **14 d** |
| 4th | 43 % | **16 d** |
| 5th | 50 % | **18 d** |
| 6th | 56 % | **19 d** |
| 8th | 64 % | **21 d** |
| 10th | 69 % | **23 d** |
| 15th | 78 % | **25 d** |
| 20th | 83 % | **26 d** |

### Why one global setting works for all item types

Because the curve **saturates**, the same settings naturally adapt to different items:

- **Books and chapters**: You can do 20+ reviews and the interval stays under your Max. You'll reliably come back often enough to continue processing.
- **Single sentences**: The first interval is already 5 days (not 2), giving you room to breathe before the next review, especially when you've already made a cloze deletion.
- **Everything in between**: The curve automatically adapts — early reviews grow quickly, later reviews settle into a steady rhythm.

---

## Settings Reference

| Setting | Type | Default | Scheduler | Description |
|---------|------|---------|-----------|-------------|
| **Initial Interval** | Number | `1` | Both | Days before a **new** IncRem first appears in the queue (before any review). |
| **Multiplier** | Number | `1.5` | Default | Base of the exponential formula (`Multiplier ^ N`). Ignored when the Beta Scheduler is enabled. |
| **Use Beta Scheduler** | Boolean | `false` | — | Toggle between the default exponential and the beta saturating curve. |
| **First Review Interval** | Number | `5` | Beta | Interval in days after the **first** review. |
| **Max Interval** | Number | `30` | Beta | Ceiling the interval gradually approaches but never exceeds. |
