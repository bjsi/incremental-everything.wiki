>  Does the plugin still prioritise items that are due today over older items? This always caused my older items to get buried and never surface again. (username Morte_, Sept 19, 2025, Reddit)

No, the plugin is designed to prevent older, overdue items from getting buried. The primary factor for sorting is the **Priority** value you set on a Rem, not how long it has been due. You also have direct control over the queue's predictability via the "[Sorting Randomness](Prioritization-&-Sorting#sorting-criteria)" setting.

---
### How the Plugin Prioritizes Due Items

Here is a complete breakdown of how the plugin decides which incremental item to show you next. The process balances strict priority with controlled variability.

1.  **Sorts All Items by Priority First**
    The plugin begins by gathering *all* of your incremental rems—both due and not yet due—and sorts them into a master list. This initial sort is based purely on the **Priority** value you have set. Items with a lower number are considered higher priority and are moved to the front of the line. The due date is completely ignored during this step.

2.  **Filters for Due Items**
    Next, the plugin takes this priority-sorted list and filters it down, keeping only the items that are currently ready for review. It does this by checking if an item's `nextRepDate` is today or any day in the past. The result is a perfectly ordered list of all your due items, with the highest-priority ones at the top.

3.  **Applies Controlled Randomness (The "Shuffle")**
    This is where the "[Sorting Randomness](Prioritization-&-Sorting#sorting-criteria)" setting comes into play. After creating the perfectly sorted list of due items, the plugin applies a degree of "shuffling".
    * **At 0% randomness (the default):** No shuffling occurs. The list remains perfectly sorted by priority, and the plugin will deterministically show you the highest-priority due item.
    * **At >0% randomness:** The plugin performs a series of random swaps on the items in the sorted list. A higher randomness setting results in more shuffling. This introduces a controlled chance for a lower-priority (but still due) item to appear before a higher-priority one, achieving the aim of preservation of strict priorities with a tiny bit of serendipity. *Note: The randomness slider is built on an exponential curve—reserving the first 50% of the slider dial specifically for safely fine-tuning low amounts of randomness.*

4.  **Selects the Top Card**
    Finally, the plugin picks the item at the very top of this final, potentially shuffled list and presents it to you in the queue.

---
### Summary

To address your concern directly: by default, older items will **not** get buried. The system is built to surface your highest-priority due material first, regardless of how long it has been overdue. The **[Sorting Randomness](Prioritization-&-Sorting#sorting-criteria)** setting is a tool that allows you to introduce variability, preventing the queue from becoming too rigid and ensuring that even lower-priority items get a chance to surface over time.

---
### See Also
* [[How the Incremental Queue takes priority and due date in consideration]]
* [[IncRem Scheduler|IncRem-Scheduler#scheduling-and-the-queue]]