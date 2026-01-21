# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [ ] ⏳ **Initialize Project and Structure**
  Set up a new React + Vite project. Clean up default boilerplate code (logos, default CSS). Create a basic folder structure: `src/components`, `src/hooks`, `src/styles`. Ensure the app runs cleanly.

- [ ] ⏳ **Implement Base Layout and Global Styles**
  Create a responsive container layout. Define global CSS variables for a minimalist color palette (grays, white, accent color). Create a `Header` component with the app title.

## Phase 2

- [ ] ⏳ **Design Task Data Model and State Hook**
  Define the TypeScript interface (or shape) for a Task (id, text, completed, createdAt). Create a custom hook `useTaskManager` that manages the list of tasks using `useState`. Implement basic `addTask` and `deleteTask` logic within the hook (logic only, no UI yet).

- [ ] ⏳ **Create Task Input Component**
  Build a `TaskInput` component containing a text field and a submit button. Connect it to the `addTask` function. Ensure it handles empty strings and resets the input after submission.

- [ ] ⏳ **Create Task List and Item Components**
  Build `TaskList` (container) and `TaskItem` (individual row) components. The Item should display the task text and a delete button. Render the list based on the state from `useTaskManager`.

- [ ] ⏳ **Implement Task Completion Toggle**
  Update the state logic to include `toggleTask`. Add a checkbox or clickable area to the `TaskItem` component. Apply visual strikethrough styling when a task is completed.

## Phase 3

- [ ] ⏳ **Implement LocalStorage Persistence**
  Modify the `useTaskManager` hook to initialize state from `localStorage`. Add a `useEffect` to save the task list to `localStorage` whenever the tasks array changes.

- [ ] ⏳ **Add Filtering Functionality**
  Create a `FilterBar` component with buttons: 'All', 'Active', 'Completed'. Add filter state to the main app. Update the `TaskList` rendering logic to show only tasks matching the current filter.

- [ ] ⏳ **Implement Edit Task Feature**
  Allow users to double-click a task text to edit it. Replace the text with an input field on activation. Save changes on 'Enter' or blur. Update state logic to support `editTask`.

## Phase 4

- [ ] ⏳ **Polish Styling and UX**
  Refine CSS. Add hover states to buttons. Ensure the input field focuses automatically. Add a subtle empty state message if the list is empty.

## Phase 5

- [ ] ⏳ **Final Testing and Cleanup**
  Verify all features work (CRUD, Filter, Persistence). Check console for warnings. Ensure responsive design works on mobile widths.

---

_Last updated by dev0 automation_
