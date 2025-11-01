# Keyboard Shortcuts

Using keyboard shortcuts is the fastest way to interact with the Incremental Everything plugin. This page provides a reference for all the shortcuts added by the plugin, as well as native RemNote shortcuts that are essential to the workflow.

---
## Plugin Shortcuts

This table lists all the custom keyboard shortcuts that are unique to the Incremental Everything plugin.

| Shortcut | Command Name | Function | Context |
| :--- | :--- | :--- | :--- |
| `Alt` + `X` | Incremental Everything | Tags the currently focused or selected Rem as "Incremental", attributing the user's defined default priority. | Editor Only |
| `Alt` + `Shift` + `X` | Extract with Priority | Tags the currently focused or selected Rem as "Incremental" and immediately opens the "Set Priority" popup. | Editor Only |
| `Alt` + `P` | Set Priority | Opens the "Set Priority" popup for the currently focused Rem. (If the rem is not an Incremental Rem, it will work exactly like `Alt` + `Shift` + `X`) | Editor and Queue |
| `Ctrl` + `J` | Reschedule | Opens the "Reschedule" popup for the currently focused Incremental Rem. (If the rem is not an Incremental Rem, a toast will inform the user that the rem is not incremental) (In **MacOS** the shortcut is also `⌃+J`, not ~~⌘+J~~!) | Editor and Queue |
| `Alt` + `Shift` + `R` | Create Priority Review Document | Creates a Priority Review Document with IncRems and cards selected by their priorities. | Editor Only |
| `Alt` + `Shift` + `P` | Batch Priority Change for IncRems | Opens the popup to change priorities of Incremental Rems in bulk of the current selected rem (Increase, Decrease, Spread evenly or Adjust proportionally). | Editor Only |
| `Alt` + `Shift` + `C` | Batch Assign Card Priority for tagged rems | Opens the popup to attribute card priorities in bulk for all flashcard tagged with the currently focused rem. | Editor Only |

---
## Important Native RemNote Shortcuts

While not part of the plugin itself, these native RemNote shortcuts are crucial for an efficient incremental learning workflow.

| Shortcut | Name | Function | Context |
| :--- | :--- | :--- | :--- |
| `P` | Open in Previewer | Opens the current incremental Rem in a popup editor for quick edits. | Queue Only |
| `G` | Go to Rem | Exits the queue and navigates to the current Rem in the main editor. **Note:** This does *not* register your review of the card. For that, use the "Review & Open" button. | Queue Only |