# Install

<!-- agent-hint
covers: how to install the plugin, its hard dependencies, and the extras of the phonemizer backends
source: pyproject.toml
generated: no
see: index.md, configuration.md
-->

[Index](index.md) | Install | [Configuration](configuration.md)

```bash
pip install ovos-scriptconv-g2p-plugin
```

## Dependencies

`scriptconv` and `ovos-plugin-manager` are the only hard dependencies.

Each phonemizer backend is optional. scriptconv imports a backend only when
it runs, and this plugin does **not** install any of the 45 backend packages.
If you configure a backend and its package is not installed, you get an
`ImportError` that names the pip extra to install. Examples:

```bash
pip install scriptconv[espeak]          # espeak backend
pip install scriptconv[o2i]             # orthography2ipa backend
pip install scriptconv[pt-phonemizers]  # tugaphone backend
```

The `pyproject.toml` file of scriptconv lists all extras. There is one extra
for each backend or language family.
