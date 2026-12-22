<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# walkdir

**Walk a directory tree**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Lists everything below a directory, at every depth, and copies whole trees.

## Features

- Each entry gives its path, type and depth
- Copying a whole tree of files and directories
- Symbolic links are not followed, so a loop of links cannot trap the walk
- Copying a tree into itself is refused

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add walkdir
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `walkdir.walk` | `تجوال_المجلدات.اجتياز` | Walking and copying |

## Notes

- The list is complete before it is returned; the walk is not incremental.
- Copying stops with an error when it meets a symbolic link.

## License

[MIT](../../LICENSE)
