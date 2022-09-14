`std` module reference for Melon.

## shift()

Creates a callback chain that will execute **one or more callbacks** based in a condition that is related to the initial specified value.

**Usage**

```ts
const { shift } = Melon.std;

shift
  .option(1 === 1, () => console.log(1))
  .option(2 === 2, () => console.log(2))
  .option(3 === 3, () => console.log(3))
```

## melon

**Melon.std.melon** is a submodule containing useful properties and methods to manage Melon itself.

### currentVersion

`Melon.Version()` instance of the current Melon version.

**Usage**

```ts
const thisVersion = Melon.std.melon.currentVersion;

console.log(thisVersion.toString()); 
```

## boolean

Contains utilities to manipulate and generate boolean values.

### checkAll()

Check all the conditions using a lambda expression, if they're true, returns true, otherwise, returns false.

**Usage**

```ts
const { checkAll } = Melon.std.boolean;
const condition = checkAll(x => x === true, [true, true, false]);

console.log(condition); //false
```

### checkOne()

Check one condition using a lambda expression, if it's true, returns true, otherwise, returns false.

**Usage**

```ts
const { checkOne } = Melon.std.boolean;
const condition = checkOne(x => x === true, [true, true, false]);

console.log(condition); //true
```