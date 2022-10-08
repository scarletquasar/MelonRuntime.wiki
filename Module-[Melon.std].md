`std` module reference for Melon.

## 🔩 shift(): void

Creates a callback chain that will execute **one or more callbacks** based in a condition that is related to the initial specified value.

**Parameters**

- condition `bool`: boolean or expression that results in a boolean
- callback `Function`: function to be executed if the option is true
- finishOnTrue? `bool?`: boolean telling if the execution will stop after the first true

**Usage**

```ts
const { shift } = Melon.std;

shift
  .option(1 === 1, () => console.log(1))
  .option(2 === 2, () => console.log(2))
  .option(3 === 3, () => console.log(3))
```

## 📚 melon

**Melon.std.melon** is a submodule containing useful properties and methods to manage Melon itself.

### 📃 currentVersion: [Version](https://github.com/MelonRuntime/Melon/wiki/Module-%5BMelon%5D#-versionmajor-minor-patch)

[`Melon.Version()`](https://github.com/MelonRuntime/Melon/wiki/Module-%5BMelon%5D#-versionmajor-minor-patch) instance of the current Melon version.

**Usage**

```ts
const thisVersion = Melon.std.melon.currentVersion;

console.log(thisVersion.toString()); 
```

## 📚 boolean

Contains utilities to manipulate and generate boolean values.

### 🔩 checkAll(method, values): boolean

Check all the conditions using a lambda expression, if they're true, returns true, otherwise, returns false.

**Parameters**

- method `Function`: function that will be executed to get the condition
- values `Array<T>`: elements to be tested with method

**Usage**

```ts
const { checkAll } = Melon.std.boolean;
const condition = checkAll(x => x === true, [true, true, false]);

console.log(condition); //false
```

### 🔩 checkOne(method, values): boolean

Check one condition using a lambda expression, if it's true, returns true, otherwise, returns false.

**Parameters**

- method `Function`: function that will be executed to get the condition
- values `Array<T>`: elements to be tested with method

**Usage**

```ts
const { checkOne } = Melon.std.boolean;
const condition = checkOne(x => x === true, [true, true, false]);

console.log(condition); //true
```

## 📚 json

### 🔩 tryParse\<TOutput\>(string) : TOutput

Tries to parse a JSON string, if it fails, returns an empty object. **Warning:** This is an experimental function.

**Parameters**

- json `string`: JSON string that will be parsed

**Usage**

```ts
const { tryParse } = Melon.std.json;

type MyType = {
  a?: number,
  b?: string
}

const myObject = tryParse<MyType>("{a: 1, b: 'hello!'}");
```

### 🔩 tryStringify(anyObject): string

Tries to stringify a variable, if it fails, returns an empty string. **Warning:** This is an experimental function.

**Parameters**

- object `any`: object that will be stringified

**Usage**

```ts
const { tryStringify } = Melon.std.json;

const myObject = {
  a: 1,
  b: 'hello!'
}

const myString = tryStringify(myObject);
```

## 📚 time

Contains utilities related to time and timers in general.

### 🔩 setInterval(callback, milisseconds): void

Repeatedly calls a function or executes a code snippet, with a fixed time delay (milisseconds) between each call.

**Parameters**

- callback `Function`: function that will be executed each time
- delay `number`: loop timer in milisseconds

**Usage**

```ts
const { setInterval } = Melon.std.time;

setInterval(() => console.log("Hello world!"), 2000)
```

### 🔩 setTimeout(callback, milisseconds): void

Sets a timer (milisseconds) which executes a function or specified piece of code once the timer expires.

**Parameters**

- callback `Function`: function that will be executed
- delay `number`: timer in milisseconds

**Usage**

```ts
const { setTimeout } = Melon.std.time;

setTimeout(() => console.log("Hello world!"), 2000)
```

## 📚 system

### 📃 osInformation

#### 📃 platform: Platform

The current running OS platform.

**Platforms**

```ts
Win32S = 0
Win32Windows = 1
Win32NT = 2
WinCE = 3
Unix = 4
Xbox = 5
MacOSX = 6
Other = 7
```

#### 📃 version: string

The version string of the current operating system.

**Usage**

```ts
Melon.std.system.osInformation.version;
```

#### 📃 servicePack: string

The service pack (only Windows) string of the current operating system.

**Usage**

```ts
Melon.std.system.osInformation.servicePack;
```

## 📚 environment

### 📃 baseDirectory: string

The base application directory path.

**Usage**

```ts
Melon.std.environment.baseDirectory;
```

### 🔩 getEnvironmentVariables(): Record<string, any>

Returns the current environment variables.

**Usage**

```ts
Melon.std.environment.getEnvironmentVariables();
```

### 🔩 setEnvironmentVariable(key, value): void

Set a custom environment variable.

**Parameters**

- key `string`: the environment variable key
- value `any`: the environment variable value

**Usage**

```ts
Melon.std.environment.setEnvironmentVariable("name", 1);
```

### 🔩 clearLocalEnvironmentVariables(): void

Clear all **custom** environment variables.

**Usage**

```ts
Melon.std.environment.clearLocalEnvironmentVariables();
```

## 📚 process

### 📃 argv: string[]

The current passed command line arguments.

**Usage**

```ts
Melon.std.process.argv;
```

### 📃 env

The current passed environment variables.

**Usage**

```ts
Melon.std.process.argv; //Record<string, any>
```

### 🔩 exit(): void

Finish the current Melon instance (process).

**Usage**

```ts
Melon.std.process.exit();
```
