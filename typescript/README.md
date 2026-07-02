# LeetCode 6: Zigzag Conversion

## Problem Title

**6. Zigzag Conversion**

## Difficulty

**Medium**

## Language Used

**TypeScript**

---

## Problem Summary

The problem asks us to convert a given string into a zigzag pattern using a specified number of rows, then read the characters row by row to produce the final string.

For example, given:

```ts
s = "PAYPALISHIRING"
numRows = 3
```

The zigzag pattern looks like this:

```txt
P   A   H   N
A P L S I I G
Y   I   R
```

Reading row by row gives:

```txt
PAHNAPLSIIGYIR
```

---

## TypeScript Solution

```ts
function convert(s: string, numRows: number): string {
  if (numRows === 1 || numRows >= s.length) {
    return s;
  }

  const rows: string[] = new Array(numRows).fill("");

  let currentRow = 0;
  let goingDown = false;

  for (const char of s) {
    rows[currentRow] += char;

    if (currentRow === 0 || currentRow === numRows - 1) {
      goingDown = !goingDown;
    }

    currentRow += goingDown ? 1 : -1;
  }

  return rows.join("");
}
```

---

## Explanation

The solution uses an array of strings to represent each row in the zigzag pattern.

```ts
const rows: string[] = new Array(numRows).fill("");
```

If `numRows` is `3`, then the array starts like this:

```ts
["", "", ""]
```

Each character from the input string is placed into the correct row. We move downward through the rows until we reach the last row. Then we move upward until we reach the first row. This movement continues until all characters have been placed.

The variable `currentRow` keeps track of which row the current character should go into.

```ts
let currentRow = 0;
```

The variable `goingDown` controls the direction of movement.

```ts
let goingDown = false;
```

Whenever we reach the first row or the last row, we reverse direction:

```ts
if (currentRow === 0 || currentRow === numRows - 1) {
  goingDown = !goingDown;
}
```

Then we move either down or up:

```ts
currentRow += goingDown ? 1 : -1;
```

After all characters have been placed into their correct rows, we join the rows together:

```ts
return rows.join("");
```

---

## Dry Run

Input:

```ts
s = "PAYPALISHIRING"
numRows = 3
```

The row movement looks like this:

```txt
Row index: 0 → 1 → 2 → 1 → 0 → 1 → 2 → 1 ...
```

Characters are placed as follows:

```txt
P goes to row 0
A goes to row 1
Y goes to row 2
P goes to row 1
A goes to row 0
L goes to row 1
I goes to row 2
S goes to row 1
H goes to row 0
I goes to row 1
R goes to row 2
I goes to row 1
N goes to row 0
G goes to row 1
```

Final rows:

```ts
[
  "PAHN",
  "APLSIIG",
  "YIR"
]
```

Final output:

```txt
PAHNAPLSIIGYIR
```

---

## Edge Cases

### 1. When there is only one row

```ts
s = "A"
numRows = 1
```

There is no zigzag movement, so the original string is returned.

Output:

```txt
A
```

### 2. When the number of rows is greater than or equal to the string length

```ts
s = "ABC"
numRows = 5
```

The string cannot form a real zigzag, so the original string is returned.

Output:

```txt
ABC
```

---

## Time and Space Complexity

### Time Complexity

```txt
O(n)
```

Where `n` is the length of the input string.

We visit each character once.

### Space Complexity

```txt
O(n)
```

We store the characters inside the `rows` array before joining them into the final result.

---

## How to Run Locally

Install dependencies:

```bash
npm install
```

Run the TypeScript file:

```bash
npx ts-node leetcode/typescript/0006-zigzag-conversion.ts
```

Expected output:

```txt
PAHNAPLSIIGYIR
PINALSIGYAHRPI
A
```

---

## Key Lesson

This problem teaches how to simulate movement through rows using:

* An array to store row values
* A pointer to track the current row
* A direction flag to move up or down
* A final join operation to build the answer

The main idea is not to draw the zigzag visually, but to correctly track where each character belongs.
