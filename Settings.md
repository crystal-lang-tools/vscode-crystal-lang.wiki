This extension provides some useful settings:


* [problems](#problems)
* [maxNumberOfProblems](#maxnumberofproblems)
* [mainFile](#mainfile)
* [processesLimit](#processeslimit)
* [implementations](#implementations)
* [completion](#completion)
* [hover](#hover)
* [server](#server)
* [logLevel](#loglevel)
* [compiler](#compiler)
* [bashOnWindows](#bashonwindows)

### problems

`crystal-lang.problems` allow setting different error levels.

- **syntax**: check syntax and token.
- **build**: check requires, objects and methods.
- **none**: disable problem finder.

By default value is `syntax`.

```json
{
  "crystal-lang.problems": "build"
}
```

Problems are checked `onOpen` and `onSave`.

### maxNumberOfProblems

This allows to limit the amount of problems that appears in problems view.

By default value is 100.

```json
{
  "crystal-lang.maxNumberOfProblems": 20
}
```

### mainFile

`crystal-lang.mainFile` says to the compiler which file should analyze.

> You should use workspaceRoot to get absolute filepath.

The default value is `empty`.

```json
{
  "crystal-lang.mainFile": "${workspaceRoot}/src/main.cr"
}
```

### processesLimit

> Reload VSCode to apply this setting.

This extension block the amount of crystal processes executing in parallel to reduce resources usage.

Commonly crystal takes milliseconds to do something like formatting, but in some projects other features like implementations or completion can take a moment. To prevent using too many resources you can fix the amount of processes.

By default value is `3`.

```json
{
  "crystal-lang.processesLimit": 5
}
```

### implementations

You can use this feature to peek or go to implementation of a method.

This extension show implementations and definitions as same thing.

By default value is `false`.

:warning: _Unstable feature_

```json
{
  "crystal-lang.implementations": true
}
```

### completion

This provides instance method completion using crystal tool context.

You have to press `CTRL + SPACE` or `CMD + SPACE` to call method suggestion.

![String methods](https://i.imgur.com/ZQZm9eU.png)

Basic code completion for top level, common symbols and snippets works without crystal compiler.

![File methods](https://i.imgur.com/THctqVu.png)

By default value is `false`.

:warning: _Unstable feature_

```json
{
  "crystal-lang.completion": true
}
```

### hover

Show symbols information on hover.

This feature uses `crystal tool context` to get types.

By default value is `false`.

:warning: _Unstable feature_

```json
{
  "crystal-lang.hover": true
}
```

### server

It's **Experimental** feature using Scry and Language Server Protocol.

> Reload your editor after enable this feature

[![Scry](https://i.imgur.com/ticTfT8.png)](https://github.com/kofno/scry)

The following features are implemented:

- Formatting
- Live Diagnostics
- GoTo Definition
- Peek Definition

> Scry server isn't distributed with this extension. You need to install it from [scry repo](https://github.com/kofno/scry)

By default value is `empty`.

:warning: _Unstable feature_

```json
{
  "crystal-lang.server": "/absolute/path/bin/scry"
}
```

### logLevel

Controls the amount of data logged by Scry server.

You can see logs in `scry.out` files located on the OS temp directory.

:warning: _Unstable feature_

```json
{
  "crystal-lang.logLevel": "debug | info | warn | error | fatal"
}
```

### compiler

Allow to set a custom absolute path for Crystal compiler executable.

```json
{
  "crystal-lang.compiler": "/usr/bin/crystal"
}
```

### bashOnWindows

Allow to enable Windows Subsystem Linux support.

You need to install `crystal.bat` shortcut using [crystal-windows-installer](https://github.com/faustinoaq/crystal-windows-installer)

Node.js backend doesn't detect `c:\> crystal` but `c:\> crystal.bat`

By default value is `false` and `empty`.

:warning: _Unstable feature_

```json
{
  "crystal-lang.bashOnWindows": true,
  "crystal-lang.compiler": "crystal.bat"
}
```

![win-vscode](https://i.imgur.com/RY7l1Nf.png)
