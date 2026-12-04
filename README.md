# voices

Speech models and voices for on-device text-to-speech, packaged for Core ML
(iOS 18 / macOS 15 and later). One pack per language: English (`en`) and French (`fr`).

The files are attached to this repository's [releases](../../releases).

## Layout

Each release holds a manifest per language, `en.json` and `fr.json`, and the pack files
themselves, each named by its SHA-256. A manifest lists every file of a pack with its
path inside the pack, its size and its SHA-256:

```json
{ "built": 1796395000, "files": [{ "path": "tokenizer.json", "size": 123, "sha256": "…" }] }
```

To install a pack, fetch the manifest, fetch each file by its SHA-256, check it, and
store it under its `path`. The result is a model directory for
[xn-ptts](https://github.com/gradium-ai/xn-ptts).

## Credits

**Models.** [Pocket TTS](https://github.com/kyutai-labs/pocket-tts) by Kyutai,
licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The weights here are
the published English and French models
([kyutai/pocket-tts-without-voice-cloning](https://huggingface.co/kyutai/pocket-tts-without-voice-cloning)),
converted to Core ML with the exporter of [xn-ptts](https://github.com/gradium-ai/xn-ptts)
by Gradium. They are otherwise unchanged.

**Voices.** Each voice is a speaker embedding computed with Pocket TTS from a recording
in Kyutai's [tts-voices](https://huggingface.co/kyutai/tts-voices) collection. The
embeddings are derived works; the recordings themselves are not included.

| Voices | Source | Licence |
| --- | --- | --- |
| `en`: anna, azelma, charles, eponine, eve, fantine, george, jane, mary, michael, paul, vera | [VCTK](https://datashare.ed.ac.uk/handle/10283/3443) (CSTR, University of Edinburgh) | CC BY 4.0 |
| `en`: alba | Alba MacKenna, via Kyutai tts-voices | CC BY 4.0 |
| `en`: bill_boerst, caro_davy, javert, marius, peter_yearsley, stuart_bell | Kyutai tts-voices (voice donations, voice-zero) | CC0 |
| `fr`: numbered voices | [CML-TTS](https://huggingface.co/datasets/ylacombe/cml-tts) (from LibriVox recordings) | CC BY 4.0 |
| `fr`: estelle, fabieng | Kyutai tts-voices | CC0 |

## Licence

The packs are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/),
as are the models and voices they are made from. If you use them, credit Kyutai and the
voice sources above.

## Acceptable use

Following the model authors' terms, these files must not be used to impersonate anyone
without their consent, to deceive or mislead, or to produce unlawful or harmful content.
