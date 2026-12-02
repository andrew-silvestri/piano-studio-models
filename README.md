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
