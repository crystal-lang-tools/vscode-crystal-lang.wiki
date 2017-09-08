`crystal-lang` provides some useful settings you can change in `settings.json`:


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

`crystal-lang.problems` allow setting different error levels. By default, the problem finder just check syntax errors. The options are:

![problem finder](https://i.imgur.com/ukl1jyg.gif)

- **syntax**: check syntax and tokens (default).
- **build**: check requires, objects and methods without code gen (resource heavy).
- **none**: disable problem finder.

```json
{
  "crystal-lang.problems": "syntax | build | none"
}
```

Problems are checked on open and on save.

### maxNumberOfProblems

`crystal-lang.maxNumberOfProblems` allow to limit the amount of problems that appears in problems view.

The default value is 100.

### mainFile

`crystal-lang.mainFile` says to the compiler which file should analyze.

It is useful with `"crystal-lang.problems" = "build"` in projects where a main file do `require "./app/*"`

Also is used by features like **implementations** and show **type on hover** to specify the tool scope.

> You should use workspaceRoot to get absolute filepath.

```json
{
  "crystal-lang.mainFile": "${workspaceRoot}/src/main.cr"
}
```

### processesLimit

> Reload VSCode to apply this setting.

This extension block the amout of crystal processes executing in parallel to reduce resources usage.

Commonly crystal takes milliseconds to do something like formatting, but in some projects other features like implementations or completion can take a moment. To prevent using too many resources you can set the amount of processes with:

```json
{
  "crystal-lang.processesLimit": 3
}
```

> By default, is 3. In my computer each crystal process uses almost 50 MB and less than 1 second.

### implementations

You can use this feature to peek or go to implementation of a method.

This extension show implementations and definitions as same thing.

![implementations](https://i.imgur.com/FDrEP7E.gif)

### completion

This setting ensure to enable instance method completion using crystal tool context.

Suggestion of methods and subtypes while typing is not supported. You need to type `.` (dot) or `::` (colons) and then press `CTRL + SPACE` or `CMD + SPACE` to call method suggestion.

![instance method completion](https://i.imgur.com/3Peiizd.gif)

![String methods](https://i.imgur.com/ZQZm9eU.png)

Basic code completion for Top Level, Symbols and Snippets works even without crystal compiler.

![subtypes completion](https://i.imgur.com/qC9UBzC.gif)

![File methods](https://i.imgur.com/THctqVu.png)

You can totally disable completions in `settings.json`:

```json
{
  "crystal-lang.completion": false
}
```

### hover

Show symbols information on hover.

This feature uses `crystal tool context` to get types.

![hover](https://i.imgur.com/wvZyoMf.gif)

### server

It's **Experimental** feature using Scry and Language Server Protocol.

> Reload your editor after enable this feature.

[![Scry](https://i.imgur.com/ticTfT8.png)](https://github.com/kofno/scry)

The following features are implemented:

- Formatting
- Live Diagnostics
- GoTo Definition
- Peek Definition

> Scry server isn't distributed with this extension. You need to install it from [scry repo](https://github.com/kofno/scry) and configure on `settings.json`

```json
{
  "crystal-lang.server": "/absolute/path/bin/scry"
}
```

### logLevel

Controls the amount of data logged by Scry server.

> You can see logs in `scry.out` file.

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

If you are using [crystal on bash on Windows](https://github.com/faustinoaq/crystal-windows-installer):

```json
{
  "crystal-lang.compiler": "crystal.bat"
}
```

### bashOnWindows

Allow to enable Windows Subsystem Linux support.

You need to install `crystal.bat` shortcut using [crystal-windows-installer](https://github.com/faustinoaq/crystal-windows-installer)

Node.js backend doesn't detect `c:\> crystal` but `c:\> crystal.bat`

So, you need to configure:

```json
{
  "crystal-lang.bashOnWindows": true,
  "crystal-lang.compiler": "crystal.bat"
}
```

![win-vscode](https://i.imgur.com/RY7l1Nf.png)
