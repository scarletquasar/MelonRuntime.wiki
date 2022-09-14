`std` module reference for Melon.

## shift (Method)

Creates a callback chain that will execute **one or more callbacks** based in a condition that is related to the initial specified value.

**Usage**

```ts
const { shift } = Melon.std;

shift
  .option(1 === 1, () => console.log(1))
  .option(2 === 2, () => console.log(2))
  .option(3 === 3, () => console.log(3))
```