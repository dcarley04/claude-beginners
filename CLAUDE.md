# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a simple Tic Tac Toe game implemented in a single HTML file. The game features:
- A 3x3 game board
- Two players (X and O) taking turns
- Win detection for all possible winning combinations
- Draw detection
- Visual highlighting of winning cells
- Reset functionality

## Code Structure

The code is organized in three main sections:
1. HTML structure defining the game board and UI elements
2. CSS styling for visual presentation
3. JavaScript logic implementing game mechanics

Key components:
- `gameBoard`: Array representing the current state of the board
- `currentPlayer`: Tracks which player's turn it is
- `winPatterns`: All possible winning combinations
- `handleCellClick()`: Main game logic for processing moves
- `checkWin()`: Determines if a player has won
- `checkDraw()`: Determines if the game is a draw
- `resetGame()`: Resets the game state

## Version Control Workflow

This repository uses Git for version control and is hosted on GitHub. When making changes to the codebase, follow these steps:

1. Make your changes to the files
2. Stage your changes with `git add .` or `git add <specific-files>`
3. Commit your changes with a clear, descriptive commit message:
   ```
   git commit -m "Description of changes made"
   ```
4. Push your changes to GitHub regularly with:
   ```
   git push
   ```

Commit messages should be concise but descriptive, focusing on what was changed and why. Good commit messages help track the evolution of the project and make it easier to revert to specific points in history if needed.

## Common Development Tasks

### Modifying Game Logic
- Game rules are implemented in the JavaScript section
- Win conditions are defined in the `winPatterns` array
- Player switching logic is in `handleCellClick()`

### Styling Changes
- CSS styles are in the `<style>` section
- Cell appearance controlled by `.cell` and `.winning-cell` classes
- Responsive design using Flexbox

### Testing Changes
Since this is a client-side HTML application:
1. Save changes to the file
2. Open in a web browser
3. Play through various scenarios to test functionality
4. Check browser console for any JavaScript errors

## Useful Browser Developer Tools

- Inspect element to examine UI structure
- Console to check for JavaScript errors
- Network tab to verify no external dependencies