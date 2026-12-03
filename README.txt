INTERACTIVE TO-DO LIST WITH LOCALSTORAGE
========================================

PROJECT FILES
-------------
index.html  - Page structure
style.css   - Design and responsive layout
script.js   - Task actions and LocalStorage logic

HOW TO RUN
----------
1. Extract the ZIP file.
2. Open the extracted folder.
3. Double-click index.html.
   OR
4. Open Command Prompt in this folder and run:
      start index.html

No Python, Node.js, or internet connection is required.

FEATURES
--------
- Add tasks using the Add Task button or Enter key.
- Mark tasks as completed.
- Delete individual tasks.
- Clear all completed tasks.
- View total, remaining, and completed task counts.
- Tasks remain saved after refreshing or reopening the page in the same browser.

HOW DATA IS SAVED AND LOADED
----------------------------
The JavaScript stores all tasks in an array. Whenever a task is added,
completed, deleted, or cleared, saveTasks() converts the array into JSON
using JSON.stringify() and saves it in browser LocalStorage.

When the page loads, loadTasks() reads the saved text using
localStorage.getItem() and converts it back into an array using JSON.parse().
renderTasks() then rebuilds the task list on the page.

SUBMISSION NOTES
----------------
Live app link:
[Paste your published website URL here]

Code link:
[Paste your GitHub repository URL here]

Data persistence description:
"Tasks are stored in the browser's LocalStorage. The task array is converted
to JSON with JSON.stringify() whenever it changes. On page load, the saved
JSON is retrieved and converted back into an array using JSON.parse(), so
tasks remain available after a page refresh."
