# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

WebShopList is a simple, mobile-friendly shopping list web application. It's a single-file static web app with no build process or external dependencies.

## Running the App

Open `index.html` directly in a browser:
```bash
open index.html
```

## Architecture

The entire application lives in `index.html`:
- **HTML**: Semantic structure with accessibility attributes (aria-labels)
- **CSS**: Embedded styles with mobile-first responsive design, safe-area-insets for notched devices
- **JavaScript**: Vanilla JS with localStorage persistence

### Key Features
- Drag & drop reordering (mouse + touch support via separate event handlers)
- Items stored in localStorage under key `shoppingList` as JSON array
- Each item: `{ text: string, completed: boolean }`

### Design Constraints
- Black and white color scheme only
- Minimum 44px touch targets for mobile accessibility
- No external dependencies or frameworks
