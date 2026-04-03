# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

Advent of Code 2023 solutions written in JavaScript (Node.js). Each day's puzzle gets its own directory with a solution file, test file, and puzzle input.

## Repository Structure

```
advent-of-code-23/
├── shared/              # Reusable utilities
│   ├── fileReader.js    # Async file reader (wraps fs/promises)
│   ├── cleanString.js   # String/character utilities (isNumber, removeAllSpaces, etc.)
│   └── cleanString.test.js
├── day1/                # Day 1 solution
│   ├── index.js         # Solution (note: uses index.js, not day1.js)
│   ├── index.test.js
│   └── input.txt
├── day2/                # Day 2 solution
│   ├── day2.js
│   ├── day2.test.js
│   └── day2.input.txt
├── day3/                # Day 3 solution
│   ├── day3.js
│   ├── day3.test.js
│   └── day3.input.txt
├── day23/               # Day 23 solution
│   ├── day23.js
│   ├── day23.test.js
│   └── day23.input.txt
├── babel.config.js
├── jest.config.js
└── package.json
```

## Development Commands

```bash
npm test               # Run all Jest tests
npm start              # Run day23 solution via babel-node
```

To run a specific day's solution directly:
```bash
npx babel-node day2/day2.js
```

To run a specific test file:
```bash
npx jest day2/day2.test.js
```

## Adding a New Day's Solution

Follow the established pattern (prefer `dayN/dayN.js` naming, as used from day2 onward):

1. Create directory: `dayN/`
2. Create `dayN/dayN.js` — solution file
3. Create `dayN/dayN.test.js` — test file
4. Create `dayN/dayN.input.txt` — paste puzzle input here

### Solution File Template

```javascript
import { fileReader } from "../shared/fileReader.js";

// Helper functions (pure, testable)
const parseData = (rawData) => { ... };
const solvePart1 = (data) => { ... };
const solvePart2 = (data) => { ... };

// Entry point - skipped during tests
const main = async () => {
    const data = await fileReader("./dayN/dayN.input.txt");
    console.log(solvePart1(data));
    console.log(solvePart2(data));
};

if (process.env.NODE_ENV !== "test") main();

export { parseData, solvePart1, solvePart2 };
```

### Test File Template

```javascript
import { describe, expect, test } from "@jest/globals";
import { parseData, solvePart1 } from "./dayN.js";

const EXAMPLE_INPUT = `...puzzle example data...`;

describe("parseData", () => {
    test("parses example input", () => {
        expect(parseData(EXAMPLE_INPUT)).toEqual(...);
    });
});

describe("solvePart1", () => {
    test("returns correct result for example", () => {
        expect(solvePart1(EXAMPLE_INPUT)).toBe(...);
    });
});
```

## Code Conventions

- **ES6 modules**: Use `import`/`export` syntax (not CommonJS `require`/`module.exports`)
- **Async file I/O**: Always use the shared `fileReader` utility from `shared/fileReader.js`
- **Function style**: Prefer small, pure, single-purpose functions that are individually testable
- **camelCase**: All function and variable names
- **No side effects at module level**: The `main()` function is guarded by `process.env.NODE_ENV !== "test"` so test imports don't trigger I/O
- **Named exports**: Export all testable functions; `main` is not exported

## Shared Utilities

### `shared/fileReader.js`
```javascript
import { fileReader } from "../shared/fileReader.js";
const data = await fileReader("./dayN/dayN.input.txt"); // returns string
```

### `shared/cleanString.js`
Provides character classification helpers:
- `isNumber(char)` — returns boolean
- `whatIsThisCharacter(char)` — classifies a character
- `removeAllSpaces(str)` — strips all spaces from a string

## Toolchain

- **Runtime**: Node.js with Babel transpilation (`@babel/preset-env`)
- **Test runner**: Jest 29 with `babel-jest` transform
- **Graph algorithms**: `graphlib` (used in day23 for path-finding)
- **File imports**: Always include `.js` extension in import paths (required for Node.js ESM compatibility via Babel)

## Testing Approach

- Tests live alongside solution files (`*.test.js`)
- Use `describe` blocks to group tests by function
- Test each helper function in isolation, then test end-to-end with example puzzle input
- Example puzzle input is embedded inline in test files (not read from disk)
- Tests run with `NODE_ENV=test` (set by Jest), so `main()` is never called during test runs
