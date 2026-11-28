# ovos-scriptconv-g2p-plugin documentation

<!-- agent-hint
covers: the reading order of the pages in docs/, and what the plugin does
source: ovos_scriptconv_g2p_plugin/__init__.py, pyproject.toml
generated: no
see: ../README.md, install.md, configuration.md
-->

ovos-scriptconv-g2p-plugin is an OVOS Plugin Manager (OPM)
[Grapheme2Phoneme](https://github.com/OpenVoiceOS/ovos-plugin-manager) plugin.

The plugin does not phonemize text itself. It is a thin adapter over the
phonemizer registry of [scriptconv](https://github.com/TigreGotico/scriptconv).
scriptconv puts every phonemizer backend in its registry behind one API. On request, it converts
the output of each backend to IPA. This includes backends that natively emit
ARPABET, X-SAMPA or a different notation, because notation conversion is the
main purpose of scriptconv.

The configuration alone selects the backend. Set `phonemizer` to a registry
name of [`scriptconv.phonemizers.Phonemizer`](https://github.com/TigreGotico/scriptconv)
and the plugin uses that backend. If you do not set it, the per-language
`LANG_DEFAULTS` and fallback chain of scriptconv select a backend for each
word: the explicit default, then
[orthography2ipa](https://github.com/TigreGotico/orthography2ipa), then espeak.
This is the same result as a direct call to `scriptconv.phonemizers.phonemize()`.

## Pages

1. **[install.md](install.md)**: the dependencies and the extras of the
   phonemizer backends.
2. **[configuration.md](configuration.md)**: the configuration keys and a
   usage example.

## Related projects

- [scriptconv](https://github.com/TigreGotico/scriptconv): the phonemizer
  registry and notation converter that this plugin wraps.
- [ovos-plugin-manager](https://github.com/OpenVoiceOS/ovos-plugin-manager):
  defines the `Grapheme2PhonemePlugin` contract that this plugin implements.
- [ovos-plugin-arena](https://github.com/TigreGotico/ovos-plugin-arena):
  benchmarks this plugin against other G2P plugins.
