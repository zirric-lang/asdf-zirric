<div align="center">

# asdf-zirric [![Build](https://code.knabel.dev/api/v1/repos/zirric-lang/asdf-zirric/actions/workflows/build.yml/badge?branch=main)](https://code.knabel.dev/zirric-lang/asdf-zirric/actions?workflow=build.yml) [![Lint](https://code.knabel.dev/api/v1/repos/zirric-lang/asdf-zirric/actions/workflows/lint.yml/badge?branch=main)](https://code.knabel.dev/zirric-lang/asdf-zirric/actions?workflow=lint.yml)

[zirric](https://zirric.knabel.dev) plugin for the [asdf version manager](https://asdf-vm.com).

</div>

# Contents

- [Dependencies](#dependencies)
- [Install](#install)
- [Contributing](#contributing)
- [License](#license)

# Dependencies

**TODO: adapt this section**

- `bash`, `curl`, `tar`, and [POSIX utilities](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html).
- `SOME_ENV_VAR`: set this environment variable in your shell config to load the correct version of tool x.

# Install

Plugin:

```shell
asdf plugin add zirric
# or
asdf plugin add zirric https://code.knabel.dev/zirric-lang/asdf-zirric.git
```

zirric:

```shell
# Show all installable versions
asdf list-all zirric

# Install specific version
asdf install zirric latest

# Set a version globally (on your ~/.tool-versions file)
asdf global zirric latest

# Now zirric commands are available
zirric --help
```

Check [asdf](https://github.com/asdf-vm/asdf) readme for more instructions on how to
install & manage versions.

# Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://code.knabel.dev/zirric-lang/asdf-zirric/activity)!

# License

See [LICENSE](LICENSE) © [Valentin Knabel](https://code.knabel.dev/vknabel)
