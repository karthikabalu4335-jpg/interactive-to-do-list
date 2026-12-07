# Interactive To-Do List with LocalStorage

A responsive task manager built using HTML, CSS and vanilla JavaScript. Add tasks, mark them complete, filter the list, and delete tasks. Your list remains available after refreshing the page because it is saved in the browser's `localStorage`.

## Run in VS Code

1. Extract `Interactive-To-Do-List.zip`.
2. Open the extracted `interactive_todo_list` folder in Visual Studio Code.
3. Open `index.html` in a browser. For the easiest development workflow, install the **Live Server** extension in VS Code, right-click `index.html`, and choose **Open with Live Server**.

No framework, package installation, or build step is required.

## Features

- Add a task using the Add task button or Enter key.
- Mark tasks as complete or active.
- Delete individual tasks.
- Filter tasks: All, To do, and Completed.
- Clear all completed tasks.
- View total, active, completed, and progress statistics.
- Responsive layout for desktop, tablet, and mobile.
- Tasks persist after page reload using browser LocalStorage.

## How LocalStorage works

- When the app starts, `loadTasks()` reads the saved text using `localStorage.getItem()` and converts it back into an array using `JSON.parse()`.
- Whenever a task changes, `saveTasks()` converts the tasks array into text using `JSON.stringify()` and stores it with `localStorage.setItem()`.
- `renderTasks()` rebuilds the task list from the JavaScript array. User-entered text is inserted with `textContent`, not `innerHTML`.

The data is stored only in the browser and device/profile where the app is used. It is not automatically synced to other devices.

## Project structure

```text
interactive_todo_list/
├── index.html   # App structure
├── style.css    # Responsive design and styling
├── script.js    # DOM events, task state, and LocalStorage
└── README.md    # Setup and project explanation
```

## Test checklist

1. Open the app in a browser.
2. Add a task by clicking **Add task**.
3. Add another task by pressing **Enter**.
4. Mark one task complete.
5. Refresh the page and confirm the tasks are still present.
6. Try the filters and delete a task.
7. Open a private/incognito window: it should show an empty list because private browsing has separate browser storage.

## Submission

After publishing, add your live app URL and source-code URL to your submission form. You can publish the app with GitHub Pages and share the repository link for the code.
