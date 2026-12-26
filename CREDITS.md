# Credits

The recordings, models and programs behind the built-in voices and speech to text. Licences were checked on 2026-12-24 and 25 at the linked pages.

The voice and speech files are not part of this repository or of the mod's jar. **Whoever shares them should include this file.**

## What the voice files may be used for

**Non-commercial use only.** Some of the recordings do not allow more. That covers the built-in voices and every `.mcvoice` file with trained
networks, because it contains the same networks. Do not sell them, and do not put them behind a payment.

**Before sharing the `angry_*` files or a trained `.mcvoice` file publicly:** they learned from EmoV-DB, whose own terms name research, teaching,
scientific publication and personal experimentation. They do not say that a model trained on it may be passed on. Ask its authors first, or train these files again without it.

## Recordings

| Recordings | Licence | Learned from it |
|---|---|---|
| [LibriTTS-R](https://www.openslr.org/141/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | all voice files, `letters.onnx`; the built-in voices are blends of its readers |
| [Expresso](https://speechbot.github.io/expresso/) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | `feel_*`, `angry_*`, `convert_*` |
| [EARS](https://github.com/facebookresearch/ears_dataset) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | `feel_*`, `angry_*`, `laugh_*`, `convert_*`, `vocoder_cpu` |
| [RAVDESS](https://zenodo.org/record/1188976) | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) | `angry_*`, `vocoder_cpu` |
| [EmoV-DB](https://github.com/numediart/EmoV-DB) | [its own terms](https://github.com/numediart/EmoV-DB/blob/master/LICENSE.md), non-commercial | `angry_*` |
| [FLEURS](https://huggingface.co/datasets/google/fleurs), 36 of its languages | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | `convert_*` |
| [VocalSet](https://zenodo.org/records/1193957) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | `convert_*` |
| [vocadito](https://zenodo.org/records/5578807) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | `convert_*` |
| 24 short test recordings by the mod's author | the author's own | `feel_*`, `angry_*`, `convert_*` |

`convert_*` started from the `feel_*` networks. `angry_*` also speaks the happy and laughing moods. `vocoder_cpu` learned from speech made with the `feel_*` and `angry_*` networks too, and
the `_cpu` decoders learned from the full ones.

Changes: the recordings were cut, resampled and measured, some were sped up, moved onto notes or mixed with other sounds, and networks were trained on them. No recording is included in the files.
The people who made and spoke these recordings do not endorse this mod.

### Papers

- **LibriTTS-R:** Y. Koizumi, H. Zen, S. Karita, Y. Ding, K. Yatabe, N. Morioka, M. Bacchiani, Y. Zhang, W. Han, A. Bapna. *LibriTTS-R: A Restored Multi-Speaker Text-to-Speech Corpus.* 2023.
- **Expresso:** T. A. Nguyen et al. *Expresso: A Benchmark and Analysis of Discrete Expressive Speech Resynthesis.* Interspeech 2023.
- **EARS:** J. Richter, Y.-C. Wu, S. Krenn, S. Welker, B. Lay, S. Watanabe, A. Richard, T. Gerkmann. *EARS: An Anechoic Fullband Speech Dataset Benchmarked for Speech Enhancement and Dereverberation.* Interspeech 2024. [arXiv:2406.06185](https://arxiv.org/abs/2406.06185)
- **RAVDESS:** S. R. Livingstone, F. A. Russo. *The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS).* PLoS ONE 13(5): e0196391, 2018. [doi:10.1371/journal.pone.0196391](https://doi.org/10.1371/journal.pone.0196391)
- **EmoV-DB:** A. Adigwe, N. Tits, K. El Haddad, S. Ostadabbas, T. Dutoit. *The Emotional Voices Database: Towards Controlling the Emotion Dimension in Voice Generation Systems.* 2018. [arXiv:1806.09514](https://arxiv.org/abs/1806.09514)
- **FLEURS:** A. Conneau, M. Ma, S. Khanuja, Y. Zhang, V. Axelrod, S. Dalmia, J. Riesa, C. Rivera, A. Bapna. *FLEURS: Few-shot Learning Evaluation of Universal Representations of Speech.* 2022. [arXiv:2205.12446](https://arxiv.org/abs/2205.12446)
- **VocalSet:** J. Wilkins, P. Seetharaman, A. Wahl, B. Pardo. *VocalSet: A Singing Voice Dataset.* 2018. [doi:10.5281/zenodo.1193957](https://doi.org/10.5281/zenodo.1193957)
- **vocadito:** R. Bittner, K. Pasalo, J. J. Bosch, G. Meseguer Brocal, D. Rubinstein. *vocadito: A dataset of solo vocals with f0, note, and lyric Annotations.* 2021. [doi:10.5281/zenodo.5578807](https://doi.org/10.5281/zenodo.5578807)
- **Demucs:** S. Rouard, F. Massa, A. Défossez. *Hybrid Transformers for Music Source Separation.* ICASSP 2023. [arXiv:2211.08553](https://arxiv.org/abs/2211.08553)

## Models and programs

| What | Used for | Licence |
|---|---|---|
| [BigVGAN v2](https://github.com/NVIDIA/BigVGAN) | `vocoder.onnx`; also taught `vocoder_cpu` | MIT, Copyright (c) 2024 NVIDIA CORPORATION |
| [Whisper](https://github.com/openai/whisper) small, from [Systran's copy](https://huggingface.co/Systran/faster-whisper-small) | its encoder is the ear in `convert_listen.onnx`: hears how a song is sung. Whisper large-v3-turbo taught the part behind it | MIT, Copyright (c) 2022 OpenAI |
| [Moonshine](https://github.com/moonshine-ai/moonshine) streaming models | speech to text | MIT, Copyright (c) 2025 Useful Sensors, Inc. (dba Moonshine AI) |
| [Demucs](https://github.com/facebookresearch/demucs) (HT-Demucs FT, the network for vocals), as [ONNX file by StemSplit](https://huggingface.co/StemSplitio/htdemucs-ft-vocals-onnx) | `demucs_vocals.onnx`: takes the voice out of a song, so that citizens can sing along | MIT, Copyright (c) Meta Platforms, Inc. and affiliates |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime) | runs the networks; its Java classes are in the mod's jar | MIT, Copyright (c) Microsoft Corporation |

Moonshine's older non-streaming models for languages other than English are not MIT but non-commercial. The mod does not use them.

NVIDIA's CUDA and cuDNN files are not covered here. Get them from NVIDIA, under NVIDIA's terms.

### MIT licence

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
