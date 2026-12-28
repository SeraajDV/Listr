# Listr

A simple to-do list app where you can add, edit, complete and delete items.

**Live demo:** https://my-listr.netlify.app

## Overview

Listr is a small single-page React app. Items live in component state, so the list resets when the page is reloaded.

## Features

- Add new items (blank entries are ignored)
- Edit an item inline
- Click an item to mark it complete or incomplete
- Delete items
- Animated Lottie logo in the header

## Tech stack

- React 16 (Create React App / `react-scripts` 3.4.3)
- `react-icons`
- `react-lottie`

## Getting started

Requires Node.js and npm or Yarn.

```bash
npm install       # or: yarn
npm start         # dev server on http://localhost:3000
npm run build     # production build to build/
npm test          # run tests
```

No environment variables are needed.

## Project structure

```
src/
  App.js
  components/   Header, TodoList, Todo, TodoForm
  lottie/       Logo animation (logo.json)
public/         Static assets
```

## Deployment

Deployed on Netlify. Use `npm run build` as the build command and `build` as the publish directory.
