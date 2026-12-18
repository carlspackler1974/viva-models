# Viva models

Speech recognition models downloaded by Viva, a teleprompter, for its voice follow feature.
They are published as release assets.

## viva-nvidia-fastconformer-en-80ms-int8 (release `models-1`)

A converted version of NVIDIA's
[stt_en_fastconformer_hybrid_large_streaming_multi](https://huggingface.co/nvidia/stt_en_fastconformer_hybrid_large_streaming_multi)
(revision `ae98143333690bd7ced4bc8ec16769bcb8918374`), by NVIDIA, licensed under the
[Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/)
(full text in `LICENSE`).

Changes made: the transducer branch was exported to ONNX for
[sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), with the look-ahead fixed at 80 ms
(`att_context_size [70, 1]`), and the weights were quantised to 8 bits. The CTC branch was left
out. `export-onnx-transducer.py` is the script used, adapted from sherpa-onnx's
`scripts/nemo/fast-conformer-hybrid-transducer-ctc/export-onnx-transducer.py` (Apache-2.0).

SHA-256 of the archive: `8879472ae4a00c6449d06894894fd48208bba56bb5aeb64736a52cbabc1ca2b9`

NVIDIA does not endorse Viva or this conversion. The model is provided as is, without warranty.
