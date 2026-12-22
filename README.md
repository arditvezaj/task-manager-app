# Task Manager App

[![CI](https://github.com/arditvezaj/task-manager-app/actions/workflows/ci.yml/badge.svg)](https://github.com/arditvezaj/task-manager-app/actions/workflows/ci.yml)

A mobile task manager built with React Native, Expo SDK 54, Expo Router and TypeScript. Users create, search, filter, complete and delete tasks. Everything is saved on the device, so the app works offline.

## Features

- **Task list:** search by title, filter by status (all, not completed, completed), a task count, and empty states that match the current search or filter. Tasks can be completed or deleted straight from the list
- **Quick add:** a floating "+" button on the list screen
- **Add task:** title, description and status, with form validation
- **Task details:** full task information, with actions to mark it completed or not completed, or to delete it
- **Delete confirmation:** a modal before a task is removed
- **Local persistence:** tasks are saved on the device with `expo-secure-store` and loaded again on launch
- **Starter data:** on first launch, the app fetches sample tasks from the [JSONPlaceholder](https://jsonplaceholder.typicode.com) API, with an 8-second timeout. If the request fails, it uses bundled sample tasks instead
- **Safe loading:** stored data is checked with type guards, and invalid entries are skipped instead of crashing the app
- **Shared state:** a `TasksContext` keeps the list in sync across screens
- **Atomic components:** atoms → molecules → organisms

## Screens

| Route | Screen |
| --- | --- |
| `/` | Task list with search and filters |
| `/add-task` | Create a task |
| `/task/[id]` | Task details and actions |

## Tech stack

| Area | Choice |
| --- | --- |
| Framework | React Native 0.81 + Expo SDK 54 |
| UI library | React 19 (React Compiler on) |
| Language | TypeScript |
| Navigation | Expo Router 6 (typed routes) |
| State | React Context |
| Storage | `expo-secure-store` |
| Linting | ESLint (`eslint-config-expo`) |

## Project structure

```
app/
  _layout.tsx        # Root layout and navigation
  index.tsx          # Task list
  add-task.tsx       # Create task form
  task/[id].tsx      # Task details
components/
  atoms/             # Small shared UI pieces
  molecules/         # TaskListItem, TaskEmptyState, ...
  organisms/         # TaskListHeader (search + filters), DeleteTaskModal, ...
contexts/
  TasksContext.tsx   # Task state, persistence, first-launch seeding
constants/           # Types, sample tasks, theme values
hooks/               # Shared hooks
```

## Data model

```ts
type Task = {
  id: string;
  title: string;
  description: string;
  completed: boolean;
  createdAt: string; // ISO date
};
```

On first launch, with no saved tasks, the app requests `https://jsonplaceholder.typicode.com/todos?_limit=4`, turns the results into this shape and saves them.

## Getting started

Requirements: Node.js 20 or newer, and Expo Go or an Android/iOS simulator.

```bash
npm install
npx expo start
```

Then scan the QR code with Expo Go, or press `a` for Android or `i` for iOS.

| Script | What it does |
| --- | --- |
| `npm start` | Starts the Expo dev server |
| `npm run android` | Opens the app on Android |
| `npm run ios` | Opens the app on iOS |
| `npm run web` | Runs the app in the browser |
| `npm run typecheck` | Type-checks with `tsc --noEmit` |
| `npm run lint` | Runs ESLint |

## Roadmap

- [ ] Edit existing tasks
- [ ] Due dates and reminders with local notifications
- [ ] Move storage to AsyncStorage or SQLite for larger task lists (SecureStore is meant for small secrets)
- [ ] Unit tests for the tasks context and components
- [ ] Screenshots and a demo build in this README
