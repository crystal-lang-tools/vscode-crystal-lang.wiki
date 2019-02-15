Some VSCode extensions useful for crystal development:

## Code Outline - ⚠️ DEPRECATED

Check out the [outline view](https://code.visualstudio.com/updates/v1_24#_outline-view) in VS Code.

[Code Outline](https://marketplace.visualstudio.com/items?itemName=patrys.vscode-code-outline) shows symbols in tree view.

![symbols](https://i.imgur.com/0TEQ7lq.png)

## Native Debug

[Native Debug](https://marketplace.visualstudio.com/items?itemName=webfreak.debug) provides debugging for compiled languages like  Crystal.

> Remember to compile using `--debug` flag

![debugging](https://i.imgur.com/GsGT1h0.png)

## Simple icons theme

[Simple icons theme](https://marketplace.visualstudio.com/items?itemName=LaurentTreguier.vscode-simple-icons) is a beautiful icon theme for programming tools and languages.

![icons](https://i.imgur.com/Ef9kKax.png)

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