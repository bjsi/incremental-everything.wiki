# The Core Loop: Reviewing Items in the Queue

This is where you'll spend most of your time with the plugin. During a study session, Incremental Everything presents your Incremental Rems one by one (intermingled with your flashcards). To interact with them, you'll use the Answer Buttons bar at the bottom of the screen.

Each button is designed for a specific action to manage your learning flow efficiently.


---
## The Answer Buttons

Here is a breakdown of each button and its function, from left to right.

* **Next:**
This is your primary action. Clicking "Next" marks the item as reviewed, calculates the next time you should see it based on the scheduling algorithm, and advances to the next card in your queue. The subtitle (e.g., "in 3 days") shows you the new interval that was just calculated.

* **Reschedule:**
This button opens a popup that gives you manual control over the item's schedule and priority. You can set a custom interval in days and adjust the priority value at the same time.

* **Done:**
When you have finished processing an item and no longer wish to see it in your queue, click "Done." This permanently finishes the item by removing its `Incremental` power-up.

* **Change Priority:**
This opens the advanced priority popup. The label on the button itself provides rich, at-a-glance information:
  * **The Number:** The Rem's absolute priority value (0-100, lower is more important).
  * **The Percentiles:** The Rem's rank within your entire Knowledge Base (`% of KB`) and within the current document (`% of Doc`).
  * **The Color:** The background color shifts from red (high priority) to blue (low priority) for an instant visual cue of its importance.

* **Review & Open:**
This is a powerful workflow tool. It performs two actions at once:
  1. It first **reviews** the item, just like the "Next" button.
  2. It then immediately **opens** the Rem in the main RemNote editor, exiting the queue.
This is perfect for when an item inspires you to do more detailed work, like extensive note-taking or using other plugins like an AI assistant.

* **Scroll to Highlight:**
This button appears **only for PDF or web highlights**. If you've scrolled away from a highlight while reading the document, clicking this will instantly snap your view back to the highlight's position.

* **Press 'P' to Edit:**
This is a non-clickable hint that appears **only for certain card types** (like regular Rem or PDFs). It reminds you that you can press the "P" key to open the Rem in the pop-up "previewer" for quick edits. This is the recommended way to edit, as typing directly in the queue can sometimes cause keyboard shortcut conflicts.