Some known issues:

- End of line sequence `CRLF` do not allow to detect symbols, use `LF` instead.

- Macros can produce some unexpected behaviors, like showing errors in wrong place.

- [Slang](https://github.com/jeromegn/slang) and [Embed Crystal](https://crystal-lang.org/api/latest/ECR.html) have very basic support for highlighting and snippets.

- Detecting build errors on large projects requires huge amount of resources.

- Experimental [Scry](https://github.com/crystal-lang-tools/scry) server is on development, so it crash sometimes.

## Error messages

> Some messages would be shown in developer tools

A warning message appears when VSCode opens a `.cr` file and crystal compiler is not found.

![warning](https://i.imgur.com/qS5Vu4b.png)

A error message appears when VSCode tries to execute a non existent crystal compiler.

![error](https://i.imgur.com/xdieJj5.png)
