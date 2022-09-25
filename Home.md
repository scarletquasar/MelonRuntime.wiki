Welcome to **Melon** interactive documentation. In this page you will find references to the standard libraries, tutorials, articles and resources to make learning and using the runtime easier. 

This documentation covers the version `2.0.3`. This wiki content is **in progress**.

## Getting Started

Welcome to Melon! Melon is a .NET declarative JavaScript runtime that focuses on fast and reliable software development, always in a robust and scalable way. To get started, you will need to install [ASP.NET 6](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) and [Node.js](https://nodejs.org/en/).

## Installation

After having the basic requirements (in some cases, depending on your operational system, version and provider you may need to restart your device before starting), open your desired terminal and execute the following command:

```bash
> npm install melon-runtime -g -f
```

## Creating a project

Melon, by default, have two ways to create a new project: just navigate to the desired folder (our root), certify you have administrator rights (it may not be needed in the most of cases), open your desired terminal and execute the following command:

```bash
> npx melon new [javascript|typescript]
```

> **Info**
> 
> You may specify only one of the two options: `javascript` or `typescript`, a template project will be created fastly
> after running the command with the specified target development environment.

| Option name | Description |
| ------------ | ----------- |
| `javascript` | Creates a basic, clean JavaScript project to be executed in Melon |
| `typescript` | Creates a basic, pre-configured JavaScript project to be executed in Melon |

After creating the project (running the command with success), the files will appear in your root folder and you will can execute your project in `development` or `production` mode. The table below lists the template built-in commands that you can call to debug, build and run the project:

| Command name | Description |
| ------------ | ----------- |
| `go` | `JavaScript only` Runs the project |
| `dev` | `TypeScript only` Runs the project in development mode |
| `build` | `TypeScript only` Creates a production bundle |
| `run` | `TypeScript only` Runs current bundle (needs `build` before) |

Now, you are ready to make your first Melon application.