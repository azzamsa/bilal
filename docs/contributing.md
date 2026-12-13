## Contribution Guide

### Running The Demo

The demo is shown using [doitlive](https://github.com/sloria/doitlive).
Set the window dimension to `x: 638 y: 230 w: 780 h: 557`, then run:

```shell
doitlive play docs/demo.sh
```

### Commit Message Format

This repo is using [Angular's commit message format][commit-message]

### Release Checklist

- Commit all changes. `cargo-release` refuses to run on a dirty working tree.
- Run `mise run release:check <level>`, such as `mise run release:check minor`.
- If everything is okay, run `mise run release <level>`.
- Push the commits and tags.

[commit-message]: https://github.com/angular/angular/blob/2095a08781167e91a60a4cec65c694688b319cd0/CONTRIBUTING.md#-commit-message-format
