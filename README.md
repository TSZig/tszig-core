# tszig-core

Core transpilation engine for TSZig - lexer, parser, AST, type checker, and code generator.

## Overview

`tszig-core` is the heart of the TSZig transpiler. It provides the complete pipeline for converting TypeScript-like syntax into memory-safe Zig code.

## Components

| Module | Description |
|--------|-------------|
| `lexer.zig` | Tokenization - converts source text into tokens |
| `parser.zig` | Parsing - builds Abstract Syntax Tree from tokens |
| `ast.zig` | AST node definitions |
| `token.zig` | Token type definitions |
| `type_checker.zig` | Type validation and inference |
| `codegen.zig` | Zig code generation |
| `error.zig` | Error handling and reporting |

## Installation

### As a Zig Dependency

Add to your `build.zig.zon`:

```zon
.{
    .dependencies = .{
        .tszig_core = .{
            .url = "https://github.com/TSZig/tszig-core/archive/refs/tags/v0.1.0.tar.gz",
            .hash = "...",
        },
    },
}
```

### Building from Source

```bash
git clone https://github.com/TSZig/tszig-core
cd tszig-core
zig build
zig build test
```

## Usage

```zig
const tszig = @import("tszig-core");

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    const source =
        \\function add(a: number, b: number): number {
        \\    return a + b;
        \\}
    ;

    // Transpile TypeScript to Zig
    const zig_code = try tszig.transpile(allocator, source);
    defer allocator.free(zig_code);

    std.debug.print("{s}\n", .{zig_code});
}
```

## API Reference

### `transpile(allocator, source) -> []const u8`

Transpiles TypeScript source code to Zig code.

### `parse(allocator, source) -> *ast.Node`

Parses TypeScript source into an AST.

### `check(allocator, ast) -> void`

Type-checks an AST.

### `generate(allocator, ast) -> []const u8`

Generates Zig code from an AST.

## Supported Features

### ES6+ Features
- ✅ Arrow functions
- ✅ Template literals
- ✅ Default parameters
- ✅ For...of loops
- ✅ Rest parameters
- ✅ Spread operator (partial)
- 🔶 Destructuring (in progress)
- ⏳ Classes

### TypeScript Features
- ✅ Type annotations
- ✅ Interfaces
- ✅ ES6 imports
- ⏳ Enums
- ⏳ Generics

### TSZig Extensions
- ✅ `@defer` annotation for automatic resource cleanup
- ✅ `printf()` C-style formatting
- ✅ `console.log()` support

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

See [CONTRIBUTING.md](https://github.com/TSZig/.github/blob/main/CONTRIBUTING.md) for guidelines.
