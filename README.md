# Sudoku App (React)

A simple web-based Sudoku game built with **React**. It generates a puzzle, lets you fill in numbers, check correctness, and reset the board.

## Features
- Generate a new Sudoku puzzle
- Click/select a cell and enter numbers
- Check the current board for correctness
- Reset the puzzle back to its initial state

## Getting Started

### Prerequisites
- Node.js (LTS recommended)
- npm (or yarn)

### Install
```bash
npm install
```

### Run (development)
```bash
npm start
```

### Build (production)
```bash
npm run build
```

## Environment Variables
This project may use the following environment variables (typically provided via `.env` in the container/workspace):

- `REACT_APP_API_BASE`
- `REACT_APP_BACKEND_URL`
- `REACT_APP_FRONTEND_URL`
- `REACT_APP_WS_URL`

If the app is frontend-only, these may be unused.

## Project Notes
For more detailed project context, see `sudoku-play-323793/PROJECT_DETAILS.md` in the workspace (if present in this repo’s copy).
