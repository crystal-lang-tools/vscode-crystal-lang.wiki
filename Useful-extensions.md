Some VS Code extensions useful for Crystal development:

## Native Debug

[Native Debug](https://marketplace.visualstudio.com/items?itemName=webfreak.debug) provides debugging for compiled languages like  Crystal.

> Remember to compile using `--debug` flag

![debugging](https://i.imgur.com/GsGT1h0.png)

## Endwise

[Endwise](https://marketplace.visualstudio.com/items?itemName=kaiwood.endwise) adds `end`s automatically to blocks as you type.

![](https://github.com/kaiwood/vscode-endwise/blob/c846a9e0210a32c8d919aade048039aeb01a123a/images/endwise.gif)

## Auto Comment Blocks

[Auto Comment Blocks](https://marketplace.visualstudio.com/items?itemName=kevinkyang.auto-comment-blocks) provides auto comments block using `Shift+Enter`.

```json
{
  "auto-comment-blocks.hashStyleBlocks": [
    "crystal"
  ]
}
```

![auto-comments](https://i.imgur.com/mqWnXsq.gif "Auto comments")

## Code Runner

[Code Runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner) runs selected code snippets per click or keyboard shortcut.

![CodeRunner](https://i.imgur.com/8dZd1Uy.gif)

VS Code on Windows may actually need the following settings:
- _"terminal.integrated.shell.windows": "C:\\\Windows\\\System32\\\bash.exe"_ -> _similar to your bash.exe_
- _"code-runner.runInTerminal": true_

(due to this you do not need to run it with "_crystal.bat_" instead of "_crystal_" for this tool)

You can modify your Crystal-Command (_standard run_, _run --release_, ...) in settings (_"code-runner.executorMapByFileExtension"_ and/or _"code-runner.executorMap"_)

**Note: be aware of _type inference rules_ in your snippet, its morely useful for viewing correct output / text-generation of simple methods for example!**