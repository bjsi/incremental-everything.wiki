# Changelog

This page documents the major changes and improvements for each version of the Incremental Everything (Plus) plugin.

---

## v0.1.6 - September 17, 2025

### New Feature: Priority Shield & History Graph (= Priority Protection)

Inspired by advanced metrics in SuperMemo, this update introduces the **Priority Shield**, a powerful diagnostic tool to help you understand and manage your learning process. This feature gives you a clear, numerical value for your "Priority Protection"—your capacity to process high-priority material on any given day.

The core purpose of the Priority Shield is to move beyond guessing and provide you with concrete data to build a sustainable and effective study strategy. By knowing the exact priority of the most important item you have yet to review, you can answer critical questions about your learning habits:

-   **Am I creating new material faster than I can review it?** If you consistently see a low Priority Shield value (e.g., your Relative Priority Shield is only protecting 4% of your top priority Incremental Rems), it's a strong indicator that the inflow of new Incremental Rems is too high, and your most important knowledge is at risk of being forgotten.
-   **Is my "Sorting Criteria" setting right for me?** The Priority Shield gives you direct feedback on your randomness setting. If your shield value is too low, you might want to decrease the randomness to focus more strictly on high-priority items. Conversely, if you feel your reviews are too rigid, you can increase randomness and watch how it affects your shield value over time.
-   **Am I at risk of burnout?** The history graph allows you to see trends. If you notice your Priority Shield value steadily declining over days or weeks, it may be a sign that your workload is becoming unmanageable, allowing you to adjust your strategy *before* you feel overwhelmed.

This new feature includes:

* **Real-Time Status in the Queue**: A "Priority Shield" display appears below the answer buttons, giving you an at-a-glance status of your protection for both your entire Knowledge Base and the current document you are studying.
<img width="1802" height="238" alt="image" src="https://github.com/user-attachments/assets/8353b2ed-a2a1-4ee7-999d-9abd97f82734" />

* **Historical Graph**: A new "Priority Shield History" menu item in the queue opens a popup with a detailed graph, allowing you to track your performance over time with two key metrics: **Absolute Priority** and **Relative Priority (%)**.
<img width="805" height="549" alt="image" src="https://github.com/user-attachments/assets/717ed7e3-f42a-413a-a695-432d24346473" />
<img width="5120" height="2880" alt="image" src="https://github.com/user-attachments/assets/ffef4686-c8c4-4f18-82f0-12c5de2ff285" />

* **Customizable Display**: The real-time display can be toggled on or off in the plugin's settings to keep your UI as clean as you prefer.
<img width="1022" height="939" alt="image" src="https://github.com/user-attachments/assets/97104082-fd43-4fd3-8ee7-7d9cbba01798" />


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