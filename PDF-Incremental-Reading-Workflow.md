# PDF Incremental Reading Workflow

This page documents how to use the **Incremental Everything** plugin to incrementally read long PDFs by breaking them into chapters or sections, each managed as a separate Incremental Rem.

---

## Overview: The PDF Split Approach

The core idea is to **link multiple Incremental Rems to the same PDF**, each covering a different page range. This lets you:

- Queue chapters independently with their own priorities and schedules
- Use the **PDF Control Panel** to manage all chapters from a single interface
- Switch between reading the PDF and processing your notes per chapter

---

## Step-by-Step Setup

### 1. PDF Structure Setup

```
📁 Book Title (folder rem, contains the PDF)
  ├── Chapter 1  ← Incremental Rem, PDF source, pages 1–50
  ├── Chapter 2  ← Incremental Rem, PDF source, pages 51–120
  └── Chapter 3  ← Incremental Rem, PDF source, pages 121–200
```

1. Create a parent folder rem for the book and add the PDF as its source (or as a direct child rem).
2. Create child rems for each chapter.
3. Tag the first chapter as Incremental (`Alt+X`) and add the PDF as its source.
4. Use **Copy & Paste Rem Sources** (below) to efficiently propagate the PDF source to all other chapters.
5. Open **PDF Control Panel** (`Command Palette → PDF Control Panel`) on any of the rems with that PDF source to assign the page range to all chapters.

---

## 2. Copying and Pasting Sources

When you have many chapters, manually adding the PDF source to each one would be tedious. Two commands automate this:

| Command | Shortcut | Description |
|---------|----------|-------------|
| **Copy Rem Sources** | `Ctrl+Shift+F1` | Copies all sources from the **focused Rem** into a session clipboard |
| **Paste Rem Sources** | `Opt+Shift+V` / `Alt+Shift+V` | Adds the copied sources to **all selected Rems** (or the focused Rem if nothing is selected) |

### Workflow

1. **Focus** your template chapter (the one already linked to the PDF).
2. Press `Ctrl+Shift+F1` → a toast confirms how many sources were copied (e.g., *"📋 1 source copied"*).
3. **Select** all remaining chapter rems in the outliner (hold `Shift` and click, or use `Shift+↑/↓`).
4. Press `Alt+Shift+V` → each selected rem receives the same PDF source. A summary toast reports how many sources were added and how many were already present.
5. Open **PDF Control Panel** on any chapter to set page ranges.

> [!TIP]
> The paste operation is **idempotent** — sources already present on a target rem are silently skipped. You can safely run paste multiple times or on a mix of rems that already have the source and rems that don't.

> [!NOTE]
> The clipboard is **session-scoped** — copied source IDs are stored in session storage and discarded when you close the tab. There is no cross-session contamination.

---

## 3. PDF Control Panel

The **PDF Control Panel** (`Command Palette → PDF Control Panel`) is the central hub for managing all rems that share the same PDF.

**Features:**
- Set and adjust the page range for each chapter
- Edit priorities inline with visual feedback
- View reading histories and time spent
- Make rems Incremental without leaving the panel
- Sort chapters by page range for logical reading progression

---

## 4. Flexible Processing Modes

Each chapter rem can be opened in two modes, controlled by tags:

### Default Mode (PDF Reader)
Without any special tag, selecting a chapter in the queue opens the PDF Reader at the configured page range. This is the standard reading mode.

### ExtractViewer Mode
Add the **`extractviewer`** tag to a chapter rem to open it in the ExtractViewer instead. This lets you see your notes and children, process highlights, and work with your extracted material — all without losing the PDF source connection needed for the PDF Control Panel.

Toggle behavior simply by adding or removing the `extractviewer` tag:

| State | Opens in |
|-------|----------|
| No tag | PDF Reader (configured page range) |
| `#extractviewer` tag | ExtractViewer (notes and children) |

### `#preferthispdf` Tag (Multiple Sources)

If an Incremental Rem has **multiple PDF sources** (unusual but supported), the plugin defaults to the ExtractViewer because it cannot determine which PDF to open. To force a specific PDF to open in the Reader:

- Add the tag **`#preferthispdf`** (or `#prefer this pdf`) to **exactly one** of the PDF source rems.
- The plugin will identify it as the primary PDF and open the Rem directly in the Reader for that document.
- If multiple sources carry the tag, the plugin falls back to the ExtractViewer and shows a warning toast.

---

## Summary

| Feature | How |
|---------|-----|
| Link chapters to a PDF | Add PDF as source to each chapter rem |
| Quickly propagate sources | **Copy Rem Sources** (`Ctrl+Shift+F1`) → select chapters → **Paste Rem Sources** (`Alt+Shift+V`) |
| Assign page ranges | PDF Control Panel (`Command Palette → PDF Control Panel`) |
| Read a chapter | Queue the chapter — opens PDF Reader at its configured pages |
| Process notes | Add `#extractviewer` tag to open in ExtractViewer |
| Multiple PDF sources | Tag one with `#preferthispdf` to designate the primary |