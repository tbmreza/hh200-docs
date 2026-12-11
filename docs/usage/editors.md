# Editors, LSP & MCP

## Language server

`hh200 lsp` is a language server over stdio (`--tcp PORT` serves it on
`127.0.0.1:PORT` instead, for debugging). It provides:

- diagnostics (parse errors as you type)
- range formatting
- go to definition and find references, from a `{{NAME}}` to the `[Captures]`
  entry that binds it

Any editor with an LSP client can use it for `*.hhs` files. Hover, completion and
rename are implemented in the scanner but not yet exposed over the protocol.

## Editor plugins

The [`editors/`](https://github.com/tbmreza/hh200/tree/main/editors) directory of
the main repository has:

=== "Neovim"

    Syntax highlighting, filetype detection and an LSP client with no
    dependencies (Neovim 0.8+).

    ```sh
    cp -r editors/nvim/* ~/.config/nvim/
    ```

    Or, if you only want the language server:

    ```lua
    vim.api.nvim_create_autocmd('FileType', {
      pattern = 'hh200',
      callback = function()
        vim.lsp.start({ name = 'hh200d', cmd = { 'hh200', 'lsp' } })
      end,
    })
    ```

=== "VS Code"

    A syntax-highlighting extension in `editors/vscode`. Open the folder in VS
    Code and press ++f5++ to try it, or package it with `vsce package`.

=== "Monaco"

    A [Monarch](https://microsoft.github.io/monaco-editor/monarch.html)
    definition, `editors/monarch/hh200.json`, for web editors built on Monaco.

=== "zsh"

    A `zsh-syntax-highlighting` highlighter that colours `hh200` command lines:

    ```zsh
    source /path/to/editors/zsh/hh200-highlighter.zsh
    ZSH_HIGHLIGHT_HIGHLIGHTERS+=(hh200)
    ```

## MCP server

`hh200 --mcp-stdio` is a [Model Context Protocol](https://modelcontextprotocol.io)
server, so an AI assistant can work with hh200 directly. Its tools:

| Tool | What it does |
|---|---|
| `validate_script` | Parse a draft `.hhs` script without running it, and return any errors. |
| `pause`, `resume`, `stop` | Control the run in progress, whether it was started from the CLI or the dashboard. |

It also serves the grammar reference as the resource `hhs-grammar`, so the
assistant can write valid scripts.

Example client configuration:

```json
{
  "mcpServers": {
    "hh200": { "command": "hh200", "args": ["--mcp-stdio"] }
  }
}
```

To poke at it by hand:

```sh
npx @modelcontextprotocol/inspector hh200 --mcp-stdio
```

Tools to start runs and read their results (`run_script`, `get_run`,
`list_runs`) are [planned](../project/roadmap.md#near-term).
