# piano-studio-models

Downloads for the program "piano studio". This repository holds no code. The files are in the releases.

## Release model-v1

| File | Size | SHA-256 | What it is |
|---|---|---|---|
| `piano_transcription.onnx` | 154,206,818 bytes | `ff51695fa9b6d9edcc7b6f987271fca5cd4e7099371cd7dab2238e54f0c6e481` | The piano transcription model (audio to notes), fp32 |
| `onnxruntime.dll` | 19,288,376 bytes | `e45f61e50d8650885452be538a00bb14a715e46a1bc3691000ce947e89ed0306` | ONNX Runtime 1.31.1, the CPU build of Microsoft (Windows x64) |

The program downloads these files when you transcribe audio for the first time. It checks the SHA-256 of each file.

## Credit and licence of the model

- Model: Qiuqiang Kong, Bochen Li, Xuchen Song, Yuan Wan, Yuxuan Wang, "High-resolution Piano Transcription with
  Pedals by Regressing Onset and Offset Times", IEEE/ACM Transactions on Audio, Speech, and Language Processing, 2021.
- Weights: `note_F1=0.9677_pedal_F1=0.9186.pth`, by Qiuqiang Kong, licence CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/), DOI 10.5281/zenodo.4034264 (https://zenodo.org/record/4034264).
- Change: **converted to ONNX** (torch.onnx.export, opset 17). The log-mel front end is in the graph. The weights are
  not changed and not quantised.
- The file `piano_transcription.onnx` is under CC BY 4.0, as the weights are.

## Licence of ONNX Runtime

`onnxruntime.dll` is ONNX Runtime 1.31.1 by Microsoft, MIT licence. Its licence and its third-party notices are in
`onnxruntime/LICENSE` and `onnxruntime/ThirdPartyNotices.txt` of this repository. The file is not changed.

## Release piano-v1

| File | Size | SHA-256 | What it is |
|---|---|---|---|
| `accurate-salamander-v6.2.zip` | 795,261,624 bytes | `14b6e4265130b4175287d302a2f824961462ccee688085896c35fab2588766b8` | The default piano sound: Accurate-Salamander Grand Piano V6.2, 48 kHz, 24 bit, FLAC, SFZ (a stored zip) |

The program downloads this file at its first start. It checks the SHA-256 and unpacks the zip into its sound folder.

## Credit and licence of the piano sound

- Piano samples: Accurate-Salamander Grand Piano by Chisato Yamauchi
  (https://www.ir.isas.jaxa.jp/~cyamauch/AccurateSalamander/), a remaster of Salamander Grand Piano by Alexander Holm.
- Licence: CC BY 3.0 (https://creativecommons.org/licenses/by/3.0/), the same as the original.
- The changes to the original samples are listed in `README.txt` in the zip (by the Accurate-Salamander project). We do not
  change the files. The zip adds `CREDIT.txt`.
