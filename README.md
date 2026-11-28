# ovos-scriptconv-g2p-plugin

An OVOS Plugin Manager (OPM) [Grapheme2Phoneme](https://github.com/OpenVoiceOS/ovos-plugin-manager)
plugin. It is a thin adapter over the phonemizer registry of
[scriptconv](https://github.com/TigreGotico/scriptconv): every phonemizer backend in its registry behind
one API, with the output of each backend converted to IPA. The configuration
selects the backend.

## Install

```bash
pip install ovos-scriptconv-g2p-plugin
```

Each phonemizer backend is an optional scriptconv extra, for example
`pip install scriptconv[espeak]`.

## Quickstart

```python
from ovos_plugin_manager.g2p import OVOSG2PFactory

config = {"g2p": {"module": "ovos-scriptconv-g2p-plugin",
                   "ovos-scriptconv-g2p-plugin": {"phonemizer": "espeak"}}}
g2p = OVOSG2PFactory.create(config)
print(g2p.get_ipa("hello", "en-us"))
```

## Documentation

| Page | Read it for |
| --- | --- |
| [docs/index.md](docs/index.md) | what the plugin does, how it selects a backend, related projects |
| [docs/install.md](docs/install.md) | the dependencies and the backend extras |
| [docs/configuration.md](docs/configuration.md) | the configuration keys and a usage example |
