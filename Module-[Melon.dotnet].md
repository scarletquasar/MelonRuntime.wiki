`dotnet` module reference for Melon.

## 🔩 getFactories(namespace): any[]

Returns a list of factories equivalent to the respective namespace.

**Parameters**

- namespace `string`: The target namespace

**Usage**

```ts
const { getFactories } = Melon.dotnet;
const system = getFactories("System");
const random = system.random.new();

console.log(random.next());
```

## 🔩 getStaticMethod\<TReturn>(fetchExpression): (...args) => TReturn

Returns a static .NET method using an expression with the template: `[Namespace:Type:Method]`. Can be used to call any static method that is currently loaded by the internal program, including ALL built-in ones (from the framework) and/or related to [CLI.NET](https://github.com/victoriaquasar/Cli.NET).

**Parameters**

- fetchExpression `string`: `[Namespace:Type:Method]` to select a .NET static method

**Usage**

```ts
const { getStaticMethod } = Melon.dotnet;
const writeLine = getStaticMethod<void>("System:Console:WriteLine");

writeLine("Hello World!"); //Hello World!
```

## 🔩 getStaticProperty\<TProperty> (fetchExpression): TProperty

Returns a static .NET property using an expression with the template: `[Namespace:Type:Property]`. Can be used to call any static property that is currently loaded by the internal program.

**Parameters**

- fetchExpression `string`: `[Namespace:Type:Property]` to select a .NET static property

**Usage**

```ts
const { getStaticProperty } = Melon.dotnet;
const title = getStaticProperty<string>("System:Console:Title");
```

## 🔩 loadAssembly(path): string

**Parameters**

- assemblyPath `string`: the assembly path

Loads an external assembly by passing the target path as argument and returns the assembly name (string). Note: can only load valid .NET assemblies (.dll files).

**Usage**

```ts
const { loadAssembly } = Melon.dotnet;
const assemblyName = loadAssembly("./MyAssembly.dll");
```

## 🔩 loadAssemblyAsync(path): Promise\<string\>

**Parameters**

- assemblyPath `string`: the assembly path

Loads an external assembly asynchronously by passing the target path as argument and returns the assembly name (string). Note: can only load valid .NET assemblies (.dll files).

**Usage**

```ts
const { loadAssemblyAsync } = Melon.dotnet;
const assemblyName = await loadAssemblyAsync("./MyAssembly.dll");
```

## 🔩 removeAssembly(name): void

**Parameters**

- assemblyName `string`: the assembly name

Removes an loaded assembly by name.

**Usage**

```ts
const { removeAssembly } = Melon.dotnet;
removeAssembly("MyAssembly");
```

## 🔩 getLoadedAssemblies(): string

Returns the loadeda assemblies in the program.

**Usage**

```ts
const { getLoadedAssemblies } = Melon.dotnet;
const loadedAssemblies = getLoadedAssemblies();
```

## 🔩 createList(array): Dotnet[List<object>]

Returns a dotnet list made of the current target array.

**Parameters**

- array `any[]`: The target array

**Usage**

```ts
const { createList } = Melon.dotnet;
const myList = createList([1, 2, 3]);
myList.add(4);

console.log(myList); //[1, 2, 3, 4]
```

## 📚 threading

### 📦 Task(action)

Task is a class that represents an internal .NET async Task.

**Parameters**

- action `Function`: the function to be executed in the task

**Usage**

```ts
//Async Version
const { Task } = Melon.dotnet.threading;
const myTask = new Task(() => 1);

const result = await myTask.resolve();
```
```ts
//Sync Version
const { Task } = Melon.dotnet.threading;
const myTask = new Task(() => 1);
myTask.start();

const result = myTask.result;
```

**Class**

- isCanceled `boolean`: Checks if the task is cancelled
- isCompleted `boolean` Checks if the task is completed
- isCompletedSuccessfully `boolean`: Checks if the task is completed successfully
- isFaulted `booolean`: Checks if the task is faulted
- result `any T`: Waits and gets the task result
- start `Function[void, void]`: Starts the task execution
- wait `Function[void, void]`: Waits for the task execution
- async resolve `Function[void, Promise<any T>]`: Returns an async promise to resolve the task
- unsafeGetInteropTask `Function[void, any]`: Returns the direct Task interop

### 📦 Thread(action)

Thread is a class that represents an internal .NET thread.

**Parameters**

- action `Function`: the function to be executed in the task

**Usage**

```ts
const { Thread } = Melon.dotnet.threading;
const { fs } = Melon;

const workerThread = new Thread(() => {
  fs.writeText("./hello.txt", "Hello world");
  const content = fs.readText("./hello.txt");

  console.log(content);
});

workerThread.start();

//"Hello world"
```

**Class**

- start `Function[void, void]`: Starts the thread execution
- unsafeStart `Function[void, void]`: Starts the thread execution with [extra](https://learn.microsoft.com/en-us/dotnet/api/system.threading.thread.unsafestart?view=net-6.0) - unsafe - functions
- join `Function[void, void]`: Waits for the thread execution
- abort `Function[void void]`: Aborts the thread execution
- suspend `Function[void void]`: Suspends the thread execution
- resume `Function[void void]`: Resume the thread execution
- yield `Function[void void]`: Yields the thread execution
- memoryBarrier `Function[void void]`: Executes a Thread [memory barrier](https://learn.microsoft.com/en-us/dotnet/api/system.threading.thread.memorybarrier?view=net-6.0) (memory synchronization)
- beginCriticalRegion `Function[void void]`: Begins a thread critical region
- endCriticalRegion `Function[void void]`: Ends a thread critical region
- unsafeGetInteropThread `Function[void, any]`: Returns the direct Thread interop

## 📦 Realm(name?)

A Realm is a container used to create and manipulate .NET instances directly.

**Parameters**

- name? `string?`: an optional name to the realm. 

**Usage**

```ts
const { Realm } = Melon.dotnet;

const realm = new Realm();
realm.setInstance("randomInstance", "System:Random");
const randomInstance = realm.get("randomInstance");

console.log(randomInstance.next());

//1144300903
```


