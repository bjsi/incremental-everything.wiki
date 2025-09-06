# Changelog

This page documents the major changes and improvements for each version of the Incremental Everything (Plus) plugin.

---

## v0.1.5 (Plus Version) - September 5, 2025

* Improved the visibility of buttons for mobile.


## v0.1.4 (Plus Version) - September 3, 2025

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