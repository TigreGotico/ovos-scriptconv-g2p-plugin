# Configuration

<!-- agent-hint
covers: the configuration keys of the plugin and a usage example through OVOSG2PFactory
source: ovos_scriptconv_g2p_plugin/__init__.py
generated: no
see: index.md, install.md
-->

[Index](index.md) | [Install](install.md) | Configuration

```json
"g2p": {
    "module": "ovos-scriptconv-g2p-plugin",
    "ovos-scriptconv-g2p-plugin": {
        "phonemizer": "espeak",
        "lang": "en-us"
    }
}
```

| Key | Required | Meaning |
| --- | --- | --- |
| `phonemizer` | no | The registry name of the scriptconv phonemizer, for example `"espeak"`, `"orthography2ipa"` or `"tugaphone"`. If you do not set it, scriptconv selects the default backend for each language. |
| `lang` | no | The default language when the caller does not give one. If you do not set it, the plugin uses `en-us`. |
| any other key except `module` | no | The plugin gives it as a keyword argument to the constructor of the scriptconv phonemizer (`model`, `normalizer`, and others). |

## Usage

```python
from ovos_plugin_manager.g2p import OVOSG2PFactory

config = {"g2p": {"module": "ovos-scriptconv-g2p-plugin",
                   "ovos-scriptconv-g2p-plugin": {"phonemizer": "espeak"}}}
g2p = OVOSG2PFactory.create(config)
print(g2p.get_ipa("hello", "en-us"))
```
