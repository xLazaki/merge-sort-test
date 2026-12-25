# Merge Sorted Arrays

Merges three pre-sorted integer arrays into one ascending array, without using any sort function.

```ts
merge(collection_1: number[], collection_2: number[], collection_3: number[]): number[]
```

| Input | Order |
| --- | --- |
| `collection_1` | max to min |
| `collection_2` | min to max |
| `collection_3` | min to max |

## Requirements

- Node.js 18 or later
- npm

## Install dependencies

```bash
npm install
```

## Run the example

```bash
npm start
```

## Run the unit tests

```bash
npm test
npm run test:coverage
```

## How it works

The function keeps one pointer per collection. `collection_1` is read from its end because it is
descending; the other two are read from the start. Each step compares the three current values,
adds the smallest to the result, and moves that pointer.

- Time: O(n), where n is the total number of items
- Space: O(n) for the result

## Project structure

```
src/merge.ts         merge function
src/main.ts          runnable example
test/merge.test.ts   unit tests
```
# merge-sort-test
