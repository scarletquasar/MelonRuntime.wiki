<br>
<div align="center">

![Sem título](https://user-images.githubusercontent.com/70824102/194434759-646fee98-239a-4bd7-ab07-4f2f7c75f03f.png)

Current version: [v2.7.5](https://github.com/MelonRuntime/Melon/releases/tag/v2.7.5)

</div>

## 🗂 Installation

**Requirements**

- ASP.NET 6 or **compatible higher**. Check the [official site](https://dotnet.microsoft.com/en-us/download/dotnet/6.0).
- Node.js 16.17.0 or **compatible higher**. Check the [official site](https://nodejs.org/en/).

**Via NPM**

```ts
npm install melon-runtime -g -f
```

## 💻 Commands

> Use the flag `--ignore-update` to ignore the auto updater
> Use the flag `--help` to get global help or local information about a command

**Executing the REPL**
```ts
npx melon
```

**Creating a new project**
```ts
npx melon new [path?] [type?]
```
> Type can be "javascript" manually, otherwise will be redirected to "typescript"

**Loading a bundle\***
```ts
npx melon load [path]
```

> \* = Bundle is the build output of a Melon project or a standalone JavaScript file. Melon doesn't support module loading.

## 🔰 Project Commands

**Run a project in development mode**
```ts
npm run dev
```

**Build a project to production**
```ts
npm run build
```

**Execute a project build output**
```ts
npm run go
```

## ⚙ Using .env files

> **.env files will be automatically loaded in a Melon project. This is an experimental feature.**

## 🔎 Subtitles

| 📚 Submodule | 📃 Property | 📦  Class | 🧰  Class (internal, not instantiable) |
| ------------ | ------- | ------- | ------- |
