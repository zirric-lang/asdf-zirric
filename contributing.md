# Contributing

Testing Locally:

```shell
asdf plugin test <plugin-name> <plugin-url> [--asdf-tool-version <version>] [--asdf-plugin-gitref <git-ref>] [test-command*]

asdf plugin test zirric https://code.knabel.dev/zirric-lang/asdf-zirric.git "zirric --help"
```

Tests are automatically run in CI on push and PR.
