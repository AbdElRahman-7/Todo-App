# Kanban Todo App

A Kanban-style task board built with React and TypeScript. Tasks are saved in the browser, so they stay after a refresh.

> Learning project: built to practise React Context, drag and drop, and form handling.

## Features

- Three columns: Todo, In Progress, and Done
- Add, edit, and delete tasks
- Drag and drop tasks between columns
- Labels and a checklist on each task
- Search tasks and filter them by label
- Tasks saved in `localStorage`

## Tech stack

React 19, TypeScript, Vite, React DnD, Formik, Sass

## Run locally

Requires Node.js 20.19 or newer.

```bash
git clone https://github.com/AbdElRahman-7/Todo-App.git
cd Todo-App
npm install
npm run dev
```

The app is served under `/Todo-App/`. Open the address that Vite prints in the terminal.

## Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and create a production build |
| `npm run lint` | Check the code with ESLint |

## Project structure

```text
src/
  components/   Board, Column, TaskList, Task, AddTask
  context/      Task state and localStorage persistence
  styles/       Sass variables, mixins, and global styles
  types/        Shared TypeScript types
```

## Current limitations

- Tasks are stored in one browser only. There are no accounts and no sync.
