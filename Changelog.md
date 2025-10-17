# Changelog

This page documents the major changes and improvements for each version of the Incremental Everything (Plus) plugin.

---

## v0.2.0 - [to be released]


### 🎯 New Feature: Priority Review Document

Create custom review sessions that combine flashcards and Incremental Reading items based on their priorities, ensuring you review the most important content first.

#### Key Capabilities

- **Create Mixed Review Documents**: Generate documents containing both flashcards and Incremental Rems (IncRems) sorted by priority
- **Flexible Scope Selection**: Review from a specific document/folder or your entire knowledge base
- **Customizable Content Mix**: Control the ratio of flashcards to IncRems (e.g., 6 flashcards per IncRem, only flashcards, or only IncRems)
- **Priority-Based Selection**: Items are selected using the same sorting criteria and randomness settings as your regular queue
- **Rem Reference-Based Review**: All items appear as rem references in the review document
- **Tagged for Easy Management**: Documents are tagged with "Priority Review Queue" for easy finding and bulk management

#### Use Cases

- **Overwhelmed Queues**: When you have thousands of due items, create a manageable review session of your top 50-100 priority items
- **Focused Study Sessions**: Review high-priority content from a specific course or project without distractions
- **Priority Triage**: Ensure critical information gets reviewed even when you can't complete your entire queue (what is the norm in Incremental Reading flows)
- **Document-Specific Practice**: Review due items from a particular document while respecting their priorities

#### Access Points

- **Keyboard Shortcut**: `Opt+Shift+R` to create from current document
- **Document Menu**: Right-click any document to create a review from its scope
- **Queue Menu**: Create while in queue to use current queue scope
- **Command Palette**: "Create Priority Review Document" command

#### 🔧 Technical Implementation

- **Smart Scope Detection**: Priority Review Documents identify their original scope document (IncRem and Card document-level Relative Priorities and Priority Shield refer to the original scope document, not to the generated filtered document itself)
- **Rem References in Titles**: Document titles contain actual rem references to their source scope
- **Accurate Priority Shields**: When reviewing through a Priority Review Document, priority shields and percentiles reflect the original document's scope, not the temporary review document
- **Persistent History Tracking**: Priority Shield history is saved under the original document, ensuring continuity even after the review document is deleted
- **Comprehensive Scope Calculation**: Reviews include all relevant content:
  - Document descendants
  - Portal contents
  - Referenced rems (to the scope rem)
  - Sources and backlinks (to the scope rem)
  - Folder queue items

#### Workflow

1. Navigate to a document or focus on a rem
2. Create a Priority Review Document (via shortcut or menu)
3. Choose number of items and review in the generated document
4. Practice using RemNote's standard queue from this curated list
5. Delete the review document after completion
6. Priority history and statistics are preserved under the original scope

This feature is essential for managing information overflow - a core challenge in Incremental Reading workflows where the volume of material naturally exceeds available review time.



### 🎯 Comprehensive Scope System

### Overview
Implemented a **comprehensive scope calculation system** that significantly expands what Incremental Rems are included when studying a document queue or what Incremental Rems and Flashcards are included when generating a Priority Review Document. The plugin now captures all semantically related content, not just hierarchical descendants.

#### What's Included in Document Scope

When you study a document, the queue now includes (only IncRems for regular RemNote queue, IncRems + Flashcards for Priority Review Documents):

1. **Hierarchical descendants** - All child rems (as before)
2. **Document/Portal context** - Rems appearing in portals, tables, and search portals within the document
3. **Folder queue rems** - Content from RemNote's native folder queue system
4. **Sources** - Sources, like PDFs, of the scope document
5. **Backlinks** - Rems that reference this document (with smart filtering to exclude property values)

#### What Changed

##### Updated Components:
- **QueueEnter Event Handler** - Builds comprehensive scope cache at queue start for ultra-fast lookups
- **Priority Widget** - Uses comprehensive scope for accurate relative priority calculations
- **Card Priority Shield** and **IncRem Priority Shield** - Display shield values based on comprehensive scope
- **Priority Review Document Generator** - Creates review documents with comprehensive scope

##### Performance Optimization:
- Scope is calculated **once** at queue start and cached in session storage
- All subsequent lookups use the pre-calculated cache for instant performance
- Cache includes pre-calculated percentiles for both Incremental Rems and Flashcards

#### Why This Matters

**Before:** Studying a literature note would only show IncRems (+flashcards in case of Priority Review Document) from that note's children.

**After:** Studying a literature note now includes IncRems (+flashcards in case of Priority Review Document):
- from the note itself and its children
- from source papers referenced in the note  
- from notes that reference this literature note
- appearing in any portals/tables within the note

This creates a much more **contextually complete** study session, especially useful for:
- 📚 Literature review documents with many source citations
- 🗂️ Index documents that aggregate content via portals
- 🔗 Hub notes with extensive backlinks
- 📊 Documents using tables and search portals to organize content

#### Technical Implementation

The comprehensive scope uses RemNote SDK methods:
- `scopeRem.getDescendants()` - Hierarchical children
- `scopeRem.allRemInDocumentOrPortal()` - Portal/table context
- `scopeRem.allRemInFolderQueue()` - Folder queue rems
- `scopeRem.getSources()` - Sources (of the scope document only!; do not include sources of its descendants)
- `scopeRem.remsReferencingThis()` - Backlinks (with property filtering) (to the scope document only!; do not include links to its descendants)

All sources are deduplicated and stored in `currentScopeRemIdsKey` session storage for consistent access across the plugin.

#### User Experience

No configuration needed - the comprehensive scope is **automatic**! When you:
- Enter a document queue → Scope is calculated and cached
- View priority in queue → Uses fast cached scope
- Check priority shield → Reflects comprehensive scope
- Create review document → Includes comprehensive scope

The plugin now provides a more **complete and intelligent** view of what content is truly related to the document you're studying.



## v0.1.7 - September 30, 2025

### ✨ New Feature: **🚀 Introducing Batch Priority Change!**

This version introduces a powerful new widget for managing the priorities of multiple incremental Rems at once. This feature is designed to streamline your workflow, especially in large documents with many nested items. Now you can modify all incremental Rems under a specific parent with a single, unified interface. You can use it after a test to batch decrease priority of a document/branch, or when your interest for a given subject increases or decreases.

* **Access the widget in multiple ways:**
    * Via the **Command Palette** by searching for "Batch Priority Change".
    * Using the new keyboard shortcut `Option+Shift+P` (`opt+shift+p`).
    * From the **Document Menu** (`...` on a Rem) on any Rem to act on it and its descendants.
<img width="250" alt="batch-priority-change-documentmenuitem" src="https://github.com/user-attachments/assets/8589e1e8-1af1-410c-b705-5b56c9e6ee56" />
<img width="800" alt="batch-priority-change-command" src="https://github.com/user-attachments/assets/228dbe9d-7f53-4969-b7b3-3400989d3b92" />


* **Powerful Priority Operations:** Select a group of Rems and apply one of four bulk operations:
    * **Increase Priority**: Makes items more important by multiplying their priority value by a percentage.
    * **Decrease Priority**: Makes items less important.
    * **Spread Evenly**: Distributes priorities linearly across a range you define.
    * **Adjust Proportionally**: Remaps priorities to a new range while maintaining their relative spacing.

* **Advanced Table and Filtering:**
    * View all incremental Rems within a hierarchy in a single, interactive table.
    * See detailed information including current priority, percentile rank, type, next repetition date, and repetition count.
    * **Filter** your view by name, item type (e.g., Extract, PDF, YouTube), or a specific priority range.
    * **Sort** the table by any column to organize your Rems exactly how you need them.
    * Includes a "Preview Changes" mode to see the impact of your operations before committing and an "Export to CSV" option for external analysis.

<img width="800" alt="batch-priority-change-widget" src="https://github.com/user-attachments/assets/823c53ef-c6dc-4def-b4b7-1c85cbd6f345" />


### ✨ New Feature:  No Incremental Rem Mode (especially for mobile)

- **15-minute timer:** When activated, incremental rems are disabled for exactly 15 minutes
_ **Auto-cleanup:** The timer automatically clears itself when expired
- **Visual feedback:** Toast notifications inform the user when the timer is activated/cancelled
- **Manual cancel option:** Users can cancel the timer early via a command
- **Queue refresh:** The queue automatically updates when the timer is set or expires
- **Mobile-friendly:** Allows mobile users to focus on flashcard review without incremental rem editing

This solution effectively creates a temporary "flashcards-only" mode that's designed for mobile users who want to review without dealing with the complexities of incremental reading on a small screen.

<img width="300" alt="no-inc-rem-queue-menu" src="https://github.com/user-attachments/assets/819d37a0-94d2-40eb-af92-0dc97935666b" />

<img width="800" alt="no-inc-rem-indicator-widget" src="https://github.com/user-attachments/assets/affc9547-ccca-4336-a828-5b49f1eafe1b" />

<img width="312" alt="no-inc-rem-sorting-criteria" src="https://github.com/user-attachments/assets/afe2eb81-460b-4734-90c4-4dcb5b99c85f" />


### ⚙️ UI/UX Improvements for Answer Buttons and PDF Reader Metadata

#### Summary
Redesigned the answer buttons and PDF reader metadata section to improve visual hierarchy and user experience.

#### Changes Made

##### Answer Buttons (`answer_buttons.tsx`)
- **Improved visual hierarchy**: 
  - Primary actions (Next, Reschedule, Done) grouped together
  - Secondary actions separated by visual dividers
  - Color-coded buttons (blue primary, gray secondary, red destructive)
- **Enhanced priority display**: Combined priority badge and shield info into single compact bar with dynamic color visualization
- **Highlight button emphasis**: Added golden color scheme and pulse animation to "Scroll to Highlight" button for better visibility when reviewing highlights

##### PDF Reader Metadata (`Reader.tsx`)
- **Streamlined metadata bar**: 
  - Reduced padding (6px → 4px vertical)
  - Removed redundant "Incremental Rem" label
  - Prevented line wrapping with `flexWrap: 'nowrap'`
- **Fixed reading history**: Changed to record only one entry per reading session (on component unmount) instead of multiple entries during navigation
- **Improved page controls**: Fixed input field to properly track page changes in real-time

#### Visual Improvements
- More compact design saves ~60px of vertical space
- Cleaner, more professional appearance with consistent spacing
- Better accessibility with clear button labels and sublabels
- Responsive design maintains functionality on different screen sizes

#### Technical Improvements
- Fixed page tracking reliability by removing DOM detection methods
- Optimized reading history to prevent duplicate entries
- Improved component performance with proper React hooks usage

<img width="1000" alt="new-answer-buttons-and-pdf-metadata2" src="https://github.com/user-attachments/assets/ee717077-8319-48a4-a010-c0afeeb7a3f1" />


<img width="1000" alt="new-answer-buttons-and-pdf-metadata" src="https://github.com/user-attachments/assets/cf63f571-a1e4-4b49-ba91-1d5e90bbb205" />


### Other minor improvements / bug fixes

- As RemNote SDK `queueInfo.numCardsRemaining` info wasn't showing to be reliable, we ensured the plugin will not interfere in the queue card counter, except by adding the <+ nr of inc rem> after the remaining number of flashcards.
- Reverted a change to the "Done" button that was causing the untagged rem to reappear in the same session.
- Solved strange rendering issues of iOS (iPhone) that were crashing RemNote and making the plugin unusable; in my testes PDF Reader and ExtractViewer now render in iOS, although PDFs will not show the metadata section (will be hidden by the PDFWebViewer). Best possible solution for the moment.

## v0.1.6 - September 25, 2025

This update introduces four powerful new features designed to make your workflow faster and more intuitive: **PDF Advanced page controls** to help you track your progress within longer PDFs, **Priority Shield** to allow you to grasp your degree of processing of your high priority material, **Priority Inheritance** for smarter topic management and an "**Open Editor in New Tab**" button to restore a critical PDF review workflow.

### ✨ New Feature: PDF Control Panel (Advanced PDF Page Controls)

- You can now set specific start and end page ranges for any Rem that has a PDF source, allowing you to break large documents into smaller, manageable incremental items (e.g., chapters).
- A new **"Set Page Range" popup** can be opened from the editor or directly from the queue.
- The popup intelligently discovers and lists all other Rems using the same PDF, with visual indicators for those that are also incremental items.
- From the PDF Control Panel you can **set the page ranges** of *all other rems using the same PDF* source, as well as their priorities, and even tag one of these rems "incremental".
- Page range settings are saved persistently and remain even if a Rem is untagged as incremental.
- You can also see the **Reading History** of any of these PDF "Chapters", making a full assessment of your progress in that PDF.

<img width="608" alt="pdf-control-panel" src="https://github.com/user-attachments/assets/62a32b02-e517-4600-9875-4c71c3a14da1" />
<img width="900" alt="set-page-range-in-queue" src="https://github.com/user-attachments/assets/2e84cb06-578f-4f84-a5fc-0396e1f37f57" />
<img width="871" alt="pdf-control-panel-command-in-editor" src="https://github.com/user-attachments/assets/945be4b9-edf6-43e6-aa58-30026d431f0f" />


### ✨ New Feature: [[Priority Shield | Prioritization-&-Sorting#priority-shield]] & History Graph (= Priority Protection)

Inspired by advanced metrics in SuperMemo, this update introduces the **Priority Shield**, a powerful diagnostic tool to help you understand and manage your learning process. This feature gives you a clear, numerical value for your "Priority Protection"—your capacity to process high-priority material on any given day.

The core purpose of the Priority Shield is to move beyond guessing and provide you with concrete data to build a sustainable and effective study strategy. By knowing the exact priority of the most important Incremental Rem you have yet to review, you can answer critical questions about your learning habits:

-   **Am I creating new material faster than I can review it?** If you consistently see a low Priority Shield value (e.g., your Relative Priority Shield is only protecting 4% of your top priority Incremental Rems), it's a strong indicator that the inflow of new Incremental Rems is too high, and your most important knowledge is at risk of being forgotten.
-   **Is my "[[Sorting Criteria | Prioritization-&-Sorting#sorting-criteria]]" setting right for me?** The Priority Shield gives you direct feedback on your randomness setting. If your shield value is too low, you might want to decrease the randomness to focus more strictly on high-priority material. Conversely, if you feel your reviews are too rigid, you can increase randomness and watch how it affects your shield value over time.
-   **Am I at risk of burnout?** The history graph allows you to see trends. If you notice your Priority Shield value steadily declining over days or weeks, it may be a sign that your workload is becoming unmanageable, allowing you to adjust your strategy *before* you feel overwhelmed.

This new feature includes:

* **Real-Time Status in the Queue**: A "Priority Shield" display appears below the answer buttons, giving you an at-a-glance status of your protection for both your entire Knowledge Base and the current document you are studying.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/8353b2ed-a2a1-4ee7-999d-9abd97f82734" />


* **Historical Graph**: A new "Priority Shield History" menu item in the queue opens a popup with a detailed graph, allowing you to track your performance over time with two key metrics: **Absolute Priority** and **Relative Priority (%)**.

<img width="800" alt="priority-shield-graph" src="https://github.com/user-attachments/assets/a0ca9daf-72dd-4a65-a0c7-ac10dd5be17b" />

* **Customizable Display**: The real-time display can be toggled on or off in the plugin's settings to keep your UI as clean as you prefer.
<img width="700" alt="image" src="https://github.com/user-attachments/assets/462f56e5-c179-4e5e-a3b9-fd8ce6469886" />


### ✨ New Feature: [[Priority Inheritance System | Prioritization-&-Sorting#priority-inheritance-system]]

This feature mimics SuperMemo's hierarchical priority system, making the management of complex topics effortless.

#### The Problem It Solves

When breaking down a large topic (like a key chapter in a textbook) into smaller incremental rems (sections, extracts...), you had to manually set the priority for each new item. This was repetitive and made it easy for child rems to be badly prioritized.

#### How It Works & When to Use It

Now, when you create a new incremental rem, it automatically inherits the priority of its closest parent or ancestor that is also an incremental rem.

-  **Use Case 1: Deconstructing a High-Priority Document**

Imagine you have a PDF of a crucial research paper with a priority of 10. As you read and create highlights (extracts) from it, each new highlight will automatically be assigned a priority of 10. This ensures that all the core concepts from that paper are reviewed together and with the urgency they deserve, without any manual adjustments.

-  **Use Case 2: Hierarchical Note-Taking**

If you have a parent rem for a broad topic like "Quantum Mechanics" with a set priority, any new child rems you create under it (e.g., "Wave-Particle Duality," "Superposition") will inherit that priority. This keeps your knowledge hierarchy organized and ensures that foundational topics and their sub-topics are treated with the same level of importance in your reviews.

The "Set Priority" and "Reschedule" popups have also been updated to display the ancestor's priority, giving you immediate context when you decide to manually override the inherited value.

<img width="315" alt="priority-popup-ancestor-context" src="https://github.com/user-attachments/assets/2b00dfb4-e02f-4769-a831-6a60910d38dc" />



### ✨ New Feature:  "[[Open Editor in New Tab | Reviewing-Items-in-the-Queue#open-editor-in-new-tab-for-pdfs]]" Button for PDFs

This button is a direct response to a recent RemNote UI change and serves as an essential workaround to restore a seamless PDF review workflow.

####  The Problem It Solves

RemNote recently removed the ability to open an editor pane on the left side of the screen when reviewing a PDF highlight in the queue (PDFWebViewer). This made it impossible to take notes and paste extracts without exiting the queue entirely, breaking the review flow (not always the *Previewer* - pressing "P" - is sufficient to this flow, nor does it allow having the PDF and editor side by side).

####  How It Works & When to Use It

This new button appears in the answer bar exclusively for PDF and PDF highlight rems. Clicking it instantly opens the full source document in a new browser tab, right at the location of your highlight/PDF document.

-  **Use Case: In-Depth Note-Taking During Review**
A highlight sparks a complex new idea that requires more space than a simple comment. Or you want to take notes of what you are reading in a PDF section, and paste highlighted extracts right there (tagging it "incremental" in the editor note rather than in the PDF highlight itself, for easier manipulation and future flashcard creation). Use the button to open the full editor, where you have access to all of RemNote's formatting tools, can link to other ideas, and can write extensive notes alongside the original PDF. This allows you to capture detailed thoughts without being constrained by the queue's limited interface.

<img width="800" alt="open-editor-new-tab" src="https://github.com/user-attachments/assets/32fefa9b-a770-4009-8006-b9276b3c704b" />


####  ⚙️  New Setting: Preferred RemNote Environment

For users who primarily work on the beta version of RemNote, a new "Preferred RemNote Environment" setting has been added. This dropdown menu in the plugin settings allows you to choose whether the "Open Editor in New Tab" button directs you to the stable (`www.remnote.com`) or beta (`beta.remnote.com`) environment. This ensures a seamless workflow by keeping you in your preferred version of RemNote.


<img width="750" alt="remnote-environment" src="https://github.com/user-attachments/assets/3f69d55a-75b4-4696-9a55-61969eabefa0" />

### ⚙️ UI/UX Improvements

####  Enhanced Queue Viewer UI

- **Breadcrumbs**: Both the PDF Reader and the Extract Viewer now feature a breadcrumb navigator at the top to show the document's position in your knowledge base.
- **Metadata Footers**: A rich metadata footer has been added to the viewers, displaying useful statistics like direct children, descendant, flashcard, and highlight counts.
- **PDF Page registry**: The PDF Reader now includes a footer bar where you can manually track your current page number (easier to find where you were in the next review).
-- **Automatic Page Saving**: The reader automatically saves your last-viewed page for each incremental PDF item and returns to it on your next review.


## v0.1.5 - September 5, 2025

* Improved the visibility of buttons for mobile.


## v0.1.4 (Plus Version release) - September 3, 2025

This initial version is a fork of the original Incremental Everything plugin, focused on enhancing the user interface, adding powerful new features for prioritization, and fixing core layout and compatibility issues.

### ✨ New Features & Major Enhancements

* **Interactive Priority Popup:** The "Set Priority" popup has been completely redesigned for a more intuitive workflow. It now features a new **"Relative Priority" slider** with a full-color gradient, allowing you to set a Rem's priority by either typing an absolute value or visually selecting its desired percentile rank.
* **At-a-Glance Priority Assessment:** The "Change Priority" button is now enhanced with a **color-coded indicator** (red for high priority, blue for low) and a label showing the Rem's relative rank within your entire Knowledge Base (`% of KB`) and the current document (`% of Doc`).
* **Reschedule Button:** A new button has been added to the answer bar that opens a popup for manually setting the next review interval in days.
* **"Scroll to Highlight" Button:** A convenient button now appears for PDF highlight cards, allowing you to instantly jump back to the highlight's position in the PDF.
* **"Change Priority" Button:** You can now quickly change a Rem's priority directly from the queue via a new button on the answer bar.
* **Customizable Default Priority:** A new option in the plugin settings allows you to set your own default priority for new incremental Rem.
* **Improved Sorting Logic:** The "Flashcard Ratio" slider in the Sorting Criteria has been completely overhauled to be more linear and intuitive. This fixes persistent bugs in the queuing logic, ensuring the selected card sequence is now reliable and accurate.
Of course. Here are the summaries for your Changelog and README files.

* **"Review & Open" Button:** A new button has been added to the answer bar that performs a repetition (like the "Next" button) and then immediately opens the Rem in the main editor. This provides a seamless workflow for when you need the full power of the editor for a specific item in your queue.


### ⚙️ UI/UX Improvements

* **"Enter" Key to Close Popup:** The priority popup can now be submitted and closed by pressing the "Enter" key, speeding up your workflow.
* **Streamlined PDF Highlighting:** Creating an incremental Rem from a PDF highlight now immediately triggers the **priority popup**, allowing you to instantly set the priority or press enter to accept the default.
* **"Press 'P' to Edit" Hint:** A helpful, non-intrusive button now appears for applicable cards, reminding users of the native shortcut to open the editor and avoid keyboard conflicts.

### 🐛 Bug Fixes & Compatibility

* **Conditional Queue Styling:** The plugin no longer applies a permanent style to the queue. Layout fixes are now applied **conditionally** only when an incremental Rem is active, preserving the native layout for standard flashcards.
* **Plugin Compatibility:** A conflict with the "Flashcard Repetition History" plugin has been resolved. Its widget is now automatically hidden during incremental reviews to prevent layout issues.