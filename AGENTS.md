# Tic Tac Toe Project - Agent Context

## Overview
A simple web-based Tic Tac Toe game built with React and TypeScript, optimized for rapid development using Vite.

## Tech Stack
- **Runtime**: Node.js
- **Build Tool**: Vite
- **Library**: React (Functional components + Hooks)
- **Language**: TypeScript
- **Styling**: CSS

## Project Structure
- `src/App.tsx`: The heart of the application. Contains game state logic (current board, next player), turn management, winning condition checks, and the main UI component tree.
- `src/App.css`: Component-specific styling for the game board, squares, and layout.
- `src/index.css`: Global styles and reset rules.
- `src/main.tsx`: The entry point that initializes the React application into the DOM.

## Core Logic Details
- **State Management**: Uses React's `useState` hook to manage the 3x3 grid (represented as a flat array of 9 elements), tracking filled squares and determining which player ('X' or 'O') is next.
- **Game Rules**: Implements a deterministic winning condition check via a helper function that evaluates all possible winning line combinations (rows, columns, diagonals).
- **Winning Logic**: The game can result in a win for either player or a draw if the grid is full without a winner.

## Instructions for Agents
- **Logic Modifications**: When adjusting game rules or win conditions, ensure `calculateWinner` correctly identifies all valid paths to victory.
- **Type Safety**: Always maintain strict TypeScript typing. If adding new state variables or props, define their types explicitly to prevent runtime errors and aid navigation.
- **Style Updates**: Use `src/App.css` for most UI changes related to the game board. Prefer localized component styles over global ones where appropriate.
- **Feature Expansion**: When adding new features (e.g., difficulty levels, player scoring, or history playback), prioritize maintaining a clear separation between state logic and presentation components.
