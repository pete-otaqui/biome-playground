# Biome test

This project is a demonstration of biome v2.2.3.

You may note that `index.ts` is in need of formatting!

With biome v2.2.3 or v2.2.4, the auto-formatting in VS Code does not work.  Downgrading v2.2.2 makes the formatting work fine.  Note, upgrading in this simple project means updating the dependency version in `package.json` and upgrading the schema version in `biome.json` to match.

Regardless of the version of biome, invoking formatting from the CLI, i.e. `yarn biome format --write index.ts`, continues to work fine. 

This issue has been verified on the following platforms:

**Linux**

- VS Code v1.104.0
- `biomejs.biome` VS Code Extension 3.2.0
- `@biomejs/biome@2.2.2`: WORKS
- `@biomejs/biome@2.2.3`: FAILS
- `@biomejs/biome@2.2.4`: FAILS 

**macOS**

- VS Code v1.103.2 (Universal)
- `biomejs.biome` VS Code Extension 3.2.0
- `@biomejs/biome@2.2.2`: WORKS
- `@biomejs/biome@2.2.3`: FAILS
- `@biomejs/biome@2.2.4`: FAILS

## LSP Server debugging

All of the above setups demonstrate the same behaviour with verbose logging to the LSP server - the attempt to format is initiated, but no codeActions are suggested.

For example, here is a v2.2.2 working trace:

```
2025-09-16 07:45:56.593 [info] [Trace - 07:45:56] Sending request 'textDocument/formatting - (14)'.
2025-09-16 07:45:56.593 [info] Params: {
    "textDocument": {
        "uri": "file:///home/pete/Projects/scratch/biome-playground/index.ts"
    },
    "options": {
        "tabSize": 4,
        "insertSpaces": true
    }
}


2025-09-16 07:45:56.596 [info] [Trace - 07:45:56] Received response 'textDocument/formatting - (14)' in 3ms.
2025-09-16 07:45:56.597 [info] Result: [
    {
        "newText": "",
        "range": {
            "end": {
                "character": 0,
                "line": 3
            },
... continues
```

And here is a non-working v2.2.3 one:

```
2025-09-16 07:59:48.409 [info] [Trace - 07:59:48] Sending request 'textDocument/formatting - (6)'.
2025-09-16 07:59:48.410 [info] Params: {
    "textDocument": {
        "uri": "file:///home/pete/Projects/scratch/biome-playground/index.ts"
    },
    "options": {
        "tabSize": 4,
        "insertSpaces": true
    }
}


2025-09-16 07:59:48.412 [info] [Trace - 07:59:48] Received response 'textDocument/formatting - (6)' in 3ms.
2025-09-16 07:59:48.412 [info] No result returned.


```

As you can see - "no results returned", however as I said - doing the same operation via the CLI _does_ suggest/perform the appropriate formatting actions.