# Cybermat Rules DSL - VS Code Extension

Syntax highlighting for Cybermat Card Rules (`.cmr`) files.

## Features

- Syntax highlighting for the Cybermat Rules DSL
- Bracket matching and auto-closing
- Code folding for `defcard`, `on`, `do`, etc.
- Comment support (`#`)

## Installation

### From Source (Development)

1. Copy or symlink the `vscode-cmr` folder to your VS Code extensions directory:

   ```bash
   # macOS/Linux
   ln -s $(pwd)/vscode-cmr ~/.vscode/extensions/cybermat-rules-dsl

   # Or copy
   cp -r vscode-cmr ~/.vscode/extensions/cybermat-rules-dsl
   ```

2. Reload VS Code

### Package as VSIX

```bash
cd vscode-cmr
npm install -g @vscode/vsce
vsce package
```

Then install the `.vsix` file via VS Code's "Install from VSIX..." command.

## Syntax Highlighting

The extension provides highlighting for:

- **Keywords**: `defcard`, `defmodule`, `do`, `end`, `on`, `during`, `while`, `if`, `else`, `when`
- **Module attributes**: `@id`, `@game`, `@doc`
- **Triggers**: `:activate`, `:flip`, `:summon`, `:destroy`, etc.
- **Actions**: `draw`, `discard`, `destroy`, `banish`, `target`, `all`, etc.
- **Modifiers**: `spell_speed`, `once_per_turn`, `cost`
- **Card types**: `:monster`, `:spell`, `:trap`, `:effect_monster`, etc.
- **Locations**: `:field`, `:hand`, `:graveyard`, `:deck`, etc.
- **Operators**: `|>` (pipe), `..` (range), `->` (arrow), comparisons
- **Atoms**: `:symbol_name`
- **Strings**: `"double quoted"`
- **Numbers**: `123`
- **Comments**: `# line comment`

## Example

```elixir
defcard "Pot of Greed" do
  @id 55144522
  @doc "Draw 2 cards."

  on :activate do
    draw(2)
  end
end
```

## License

MIT
