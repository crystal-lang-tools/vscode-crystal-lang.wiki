There is a list of common issues in this extension:

- On Windows the document must use `LF` instead of `CRLF` to detect symbols.

- Linter and formatter are implemented using Node.js `child_process`, so performance could be affected.

- `macros` can produce some unwanted behaviors.

- ECR syntax doesn't have emmet support. You can use vscode `text.html` instead or enable emmet for `.ecr` in your `settings.json`:

```json
{
  "emmet.syntaxProfiles": {
    "ecr": "html"
  }
}
```

- In some big projects like [crystal compiler](https://github.com/crystal-lang) itself, the setting `"crystal-lang.problems" = "build"` could be very unresponsive, use `"crystal-lang.problems" = "syntax"` instead.

- Scry server is experimental, some bug can appear.

## Error messages

Sometimes in some projects, this extension can fail, in that case you can check error and info messages.

Errors and info messages are shown in developer tools:

- `ERROR: spawn`: when crystal program not exist in path or `mainFile` is wrong.
- `ERROR: JSON parse`: when crystal output is different of JSON.
- `INFO: crystal is taking a moment to check`: processes limit has been reached.

A warning message is shown when crystal compiler isn't found.

![warning](https://i.imgur.com/X81qgp9.png)

A error message is shown when try to execute a non existent crystal compiler.

![error](https://i.imgur.com/RHWqlOz.png)

To hide error messages use:

```json
{
  "crystal-lang.problems": "none"
}
```

The following images show crystal status bar messages:

> Configured compiler is shown in status bar messages.

![crystal build](https://i.imgur.com/9nRIO5o.png)

![crystal tool context](https://i.imgur.com/xCUt9GJ.png)

![crystal tool implementations](https://i.imgur.com/7qImusH.png)
