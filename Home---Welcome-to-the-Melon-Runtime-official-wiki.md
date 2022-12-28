<br>
<div align="center">

# 🍈 Melon Runtime [![npm downloads](https://badgen.net/npm/dm/melon-runtime)](https://www.npmjs.com/package/melon-runtime) [![license](https://badgen.net/github/license/MelonRuntime/Melon)](#)

</div>

> Welcome to the official Melon Runtime wiki, here you can find updated information about the runtime like **installation**, **basic usage**, **project development** and **best pratices**. New suggestions can be made in the issues channel of that repository. Every information in that wiki reflects the last viable implementation.

## 🗂 Installation

> ✨ **Information**
>
> Currently, the latest Melon package works on top of **npm**, meaning that Melon can be easily executed in any environment with a simple `npm install` since node.js is also installed (or another compatible implementation of npm).

> 💿 **Requirements**
>
> In the list below, there are the required installations to run Melon locally
> - [ASP.NET 6+](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
> - [Node.js](https://nodejs.org/en/)

> 🚀 **Installing**
>
> Melon can easily be installed with the command below:
> ```
> npm install melon-runtime -g
> ```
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
