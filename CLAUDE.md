# CLAUDE.md - AI Assistant Guide for 2048 Game Project

This document provides comprehensive guidance for AI assistants working on this codebase.

## Project Overview

This is a **2048 game** implementation built for WeChat Mini Program using the **WePY framework** (v1.6.0). WePY is a Vue.js-like framework that provides component-based development for WeChat Mini Programs with features like single-file components, two-way data binding, and plugins.

**Project Name**: 2048
**Framework**: WePY 1.6.0
**Target Platform**: WeChat Mini Program
**Language**: JavaScript (ES6+)
**Styling**: LESS
**Current Status**: Basic game implemented, animations not yet added (as noted in README)

## Codebase Structure

```
2048/
├── src/                          # Source code directory
│   ├── app.wpy                   # Main application entry point
│   ├── pages/                    # Page components
│   │   └── index.wpy            # Main game page
│   ├── components/               # Reusable components
│   │   └── game.wpy             # Core game logic component (354 lines)
│   ├── mixins/                   # Shared mixins
│   │   └── test.js              # Test mixin
│   └── index.template.html       # HTML template for web build
├── dist/                         # Build output directory (gitignored)
├── node_modules/                 # Dependencies (gitignored)
├── wepy.config.js               # WePY build configuration
├── package.json                  # Project dependencies and scripts
├── .eslintrc.js                 # ESLint configuration
├── .editorconfig                # Editor configuration
├── .gitignore                   # Git ignore rules
└── README.md                     # Project documentation (Chinese)
```

## Technology Stack

### Core Dependencies
- **wepy** (^1.6.0): Main framework for WeChat Mini Program development
- **wepy-async-function** (^1.4.4): Async/await support for WePY
- **wepy-com-toast** (^1.0.2): Toast component

### Development Tools
- **Babel**: JavaScript transpiler with ES6+ support
  - Presets: `env`
  - Plugins: class properties, decorators, object spread, export extensions
- **ESLint**: Code linting (Standard style)
- **LESS**: CSS preprocessor with compression
- **cross-env**: Cross-platform environment variable support

### Build Pipeline
- **wepy-compiler-babel**: Babel compiler integration
- **wepy-compiler-less**: LESS compiler integration
- **wepy-eslint**: ESLint integration
- **uglifyjs**: JavaScript minification (production only)
- **imagemin**: Image optimization (production only, 80% quality for JPG/PNG)

## File Formats

### .wpy Files (WePY Single File Components)
WePY components use `.wpy` extension and follow this structure:

```vue
<style lang="less">
  /* Component styles */
</style>

<template>
  /* Component template (WeChat Mini Program XML syntax) */
</template>

<script>
  import wepy from 'wepy'

  export default class ComponentName extends wepy.component {
    // or wepy.page or wepy.app
    data = {}
    methods = {}
    // Lifecycle hooks: onLoad, onShow, etc.
  }
</script>
```

**Important**: The order matters - `<style>`, `<template>`, then `<script>`.

## Key Components

### 1. app.wpy (Main Application)
- **Location**: `src/app.wpy`
- **Purpose**: Application entry point and global configuration
- **Key Features**:
  - Defines page routes (currently only `pages/index`)
  - Sets navigation bar styling (white background, black text)
  - Initializes WePY plugins (`requestfix`, `promisify`)
  - Contains global data and lifecycle hooks

### 2. index.wpy (Main Page)
- **Location**: `src/pages/index.wpy`
- **Purpose**: Container page for the game
- **Key Features**:
  - Imports and renders the `game` component
  - Fetches user info on load using `wepy.getUserInfo()`
  - Sets page title to "2048"

### 3. game.wpy (Core Game Component)
- **Location**: `src/components/game.wpy` (354 lines)
- **Purpose**: Implements complete 2048 game logic
- **Key Features**:
  - **Game State Management**:
    - `numbers`: 16-element array representing 4x4 grid
    - `recentScore`: Current game score
    - `bestScore`: Highest score (persisted to storage)
  - **Core Methods**:
    - `_init()`: Initialize game board and load best score
    - `_randomAdd()`: Add random 2 (90%) or 4 (10%) to empty cell
    - `_reset()`: Reset game state and add two initial numbers
    - `_T(arr, n)`: Matrix transpose for handling different swipe directions
    - `_move(i)`: Handle tile movement and merging logic
    - `_saveGame()`: Save game state to WeChat storage
    - `_isPass()`: Check win/lose conditions
  - **Touch Handling**:
    - Captures touchstart/touchend events
    - Calculates swipe direction (left/right/up/down)
    - 30px minimum threshold to prevent accidental touches
  - **Storage**:
    - Saves game state (`numbers`, `recentScore`) to continue later
    - Persists best score across sessions

## Development Workflow

### Setup
```bash
npm install
```

### Development Mode
```bash
npm run dev
```
- Runs WePY build with `--watch` flag
- Auto-rebuilds on file changes
- Outputs to `dist/` directory
- Source maps enabled

### Production Build
```bash
npm run build
```
- Sets `NODE_ENV=production`
- Disables source maps
- Enables LESS compression
- Runs UglifyJS on JavaScript files
- Optimizes images (JPG/PNG to 80% quality)
- Outputs to `dist/` directory

### Testing
Currently, no tests are configured (`npm test` will fail).

## Code Style Guidelines

### ESLint Configuration
- **Base**: JavaScript Standard Style
- **Parser**: babel-eslint
- **Key Rules**:
  - No parentheses required for arrow functions
  - Async/await allowed
  - Debugger allowed in development, error in production
  - No space required before function parentheses
- **File Extensions**: Lints `.html` and `.wpy` files

### Editor Configuration (.editorconfig)
- **Charset**: UTF-8
- **Indent Style**: Spaces (2 spaces)
- **Line Endings**: LF
- **Final Newline**: Required
- **Trim Trailing Whitespace**: Yes

### Naming Conventions
- **Private Methods**: Prefix with underscore (e.g., `_init()`, `_move()`)
- **Components**: PascalCase classes (e.g., `class Index extends wepy.page`)
- **Files**: lowercase with hyphens (though current uses lowercase)

## Build Configuration Details

### Path Aliases (wepy.config.js)
```javascript
{
  counter: 'src/components/counter',
  '@': 'src'
}
```

### Production Optimizations
- JavaScript uglification (all `.js` files)
- LESS compression
- Image compression (JPG/PNG to 80% quality)
- Source maps disabled

### App Configuration
- **noPromiseAPI**: `['createSelectorQuery']` - Prevents promisification of this API

## WeChat Mini Program Specifics

### Storage API
The game uses WeChat's storage APIs:
- `wepy.getStorage({key})`: Async read from storage
- `wepy.setStorage({key, data})`: Async write to storage
- `wepy.getStorageSync(key)`: Sync read
- `wepy.removeStorageSync(key)`: Sync remove

### Modal API
- `wepy.showModal({title, content, ...})`: Shows native modal dialogs
  - Used for win/lose game conditions

### User API
- `wepy.getUserInfo()`: Fetches WeChat user information

## Game Logic Deep Dive

### Matrix Transformation (_T method)
The `_T(arr, n)` method rotates the game board matrix:
- `n=0`: No rotation (left swipe)
- `n=1`: 90° clockwise (down swipe)
- `n=2`: 180° (right swipe)
- `n=3`: 270° clockwise (up swipe)

This clever approach allows using the same `_move()` logic for all directions.

### Movement Algorithm (_move method)
1. Transform board based on swipe direction
2. For each tile, from left to right:
   - If previous cell is empty, move tile left
   - If previous cell has same value AND neither has been combined, merge them
   - Track combined cells to prevent double-merging
3. Add score for each merge
4. Transform board back to original orientation
5. If any movement occurred, add a new random tile

### Win/Loss Conditions (_isPass method)
- **Win**: Any tile reaches 2048 → Show modal asking to continue
- **Loss**: No empty spaces AND no adjacent matching tiles → Show game over modal

## Color Scheme (LESS Variables)

The game uses a warm color palette:
- **Background**: `#bbada0` (brown)
- **Empty Cell**: `#ccc0b3` (light brown)
- **Tile Colors** (progressively brighter):
  - 2: `#eee4da`
  - 4: `#ede0c8`
  - 8: `#f2b179`
  - 16: `#f59563`
  - 32: `#f67c5f`
  - 64: `#f65e3b`
  - 128: `#edcf72`
  - 256: `#edcc61`
  - 512: `#9c0` (green)
  - 1024: `#33b5e5` (blue)
  - 2048: `#09c` (cyan)
  - 4096: `#a6c` (purple)
  - 8192: `#93c` (dark purple)

## Important Notes for AI Assistants

### When Making Changes

1. **Preserve WePY Syntax**: WePY has specific syntax requirements
   - Component structure: `<style>` → `<template>` → `<script>`
   - Class-based components extending `wepy.component`, `wepy.page`, or `wepy.app`
   - Data and methods as class properties

2. **WeChat Mini Program APIs**: Use `wepy.*` wrapper methods, not native `wx.*`
   - Examples: `wepy.getStorage()`, `wepy.showModal()`, `wepy.getUserInfo()`

3. **File Extensions**: Use `.wpy` for components, not `.vue`

4. **Build Output**: Never commit `dist/` directory (it's gitignored)

5. **ESLint Compliance**: Follow JavaScript Standard Style
   - 2-space indentation
   - No semicolons
   - Single quotes for strings

6. **Testing Touch Events**: WeChat Mini Program uses its own event system
   - Events: `@tap`, `@touchstart`, `@touchend`
   - Access via `e.touches[0]`, `e.changedTouches[0]`

### Limitations & TODOs

1. **No Animations**: README mentions animations are not implemented yet
   - Consider adding transitions for tile movements
   - Use WeChat's animation API or CSS transitions

2. **No Tests**: Test infrastructure not set up
   - Could add unit tests for game logic
   - Consider WePY testing utilities

3. **Single Page**: Only one game page currently
   - Could add menu, settings, or leaderboard pages

### Common Tasks

#### Adding a New Component
```javascript
// src/components/newComponent.wpy
<style lang="less">
  /* styles */
</style>

<template>
  <view class="component">
    /* markup */
  </view>
</template>

<script>
  import wepy from 'wepy'

  export default class NewComponent extends wepy.component {
    data = {}
    methods = {}
  }
</script>
```

Then import in parent:
```javascript
import newComponent from '../components/newComponent'

export default class Parent extends wepy.page {
  components = {
    newComponent
  }
}
```

#### Adding a New Page
1. Create `.wpy` file in `src/pages/`
2. Add to `config.pages` array in `src/app.wpy`
3. WePY will auto-register the route

#### Modifying Game Logic
- Core logic is in `src/components/game.wpy`
- Private methods prefixed with `_`
- Touch handling in `methods.handleTouchStart/End`
- State updates require `this.$apply()` for reactivity

## Git Workflow

### Branch Naming
- Feature branches: `claude/feature-name-XXXXX`
- All commits should go to designated feature branches

### Commit Messages
- Clear, descriptive messages
- Focus on "why" rather than "what"
- Examples:
  - "Add animation transitions for tile movement"
  - "Fix score calculation bug when merging tiles"
  - "Refactor matrix transformation for better performance"

### What to Commit
- Source files in `src/`
- Configuration files (`.eslintrc.js`, `wepy.config.js`, etc.)
- Documentation updates

### What NOT to Commit
- `node_modules/`
- `dist/`
- `.idea/`
- WeChat IDE cache files (`.wepycache`, etc.)

## Resources

### Documentation Links
- [WePY Official Docs](https://tencent.github.io/wepy/index.html)
- [WeChat Mini Program Docs](https://developers.weixin.qq.com/miniprogram/dev/framework/)
- [JavaScript Standard Style](https://standardjs.com/)
- [LESS Documentation](http://lesscss.org/)

### Understanding the Codebase
- **Language**: Chinese comments in original code (README in Chinese)
- **Game Rules**: Standard 2048 rules - combine tiles to reach 2048
- **Storage Keys**:
  - `bestScore`: Persisted high score
  - `game`: Saved game state (numbers + recentScore)

## Quick Reference

### npm Scripts
| Command | Description |
|---------|-------------|
| `npm run dev` | Development mode with watch |
| `npm run build` | Production build |
| `npm test` | Run tests (not implemented) |

### Key Files to Know
| File | Purpose | Lines |
|------|---------|-------|
| `src/app.wpy` | App entry point | 42 |
| `src/pages/index.wpy` | Main page | 40 |
| `src/components/game.wpy` | Game logic | 354 |
| `wepy.config.js` | Build config | 74 |
| `.eslintrc.js` | Linting rules | 30 |

### Data Flow
```
app.wpy (global config)
  └── pages/index.wpy (page container)
      └── components/game.wpy (game logic + UI)
          └── WeChat Storage (persistence)
```

---

**Last Updated**: 2025-12-25
**WePY Version**: 1.6.0
**Target Platform**: WeChat Mini Program
