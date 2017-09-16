## Code Outline

Recent version of VSCode (1.13.1) allow to extensions creators show symbols in tree view. You can use the awesome [Code Outline](https://marketplace.visualstudio.com/items?itemName=patrys.vscode-code-outline) extension to see code tree of crystal document.

![code outline](https://i.imgur.com/guRDY0T.png)

## Debugging

[Native Debug](https://marketplace.visualstudio.com/items?itemName=webfreak.debug) is an excellent extension that allow you to debug crystal and other languages that compile to binary.

> Be sure of compile your crystal code with `--debug` flag

![Native Debug extension](https://i.imgur.com/mrJzrxI.png)


## Icon theme

[Simple icons](https://marketplace.visualstudio.com/items?itemName=LaurentTreguier.vscode-simple-icons) theme has beautiful icons for Crystal and common languages.

![simple icons](https://i.imgur.com/oC3rzox.png)

## Auto Comment

[Auto Comment Blocks](https://marketplace.visualstudio.com/items?itemName=kevinkyang.auto-comment-blocks#review-details) is an excellent extension for autocompleting comments using `Shift+Enter`, all you need is install it and configure Crystal in  `settings.json`

```json
{
  "auto-comment-blocks.hashStyleBlocks": [
    "crystal"
  ]
}
```

![comments](https://i.imgur.com/mqWnXsq.gif)