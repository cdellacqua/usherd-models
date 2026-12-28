## depth-anything-v2-small

`depth-anything-v2-small.ncnn.param` and `depth-anything-v2-small.ncnn.bin` are a converted
copy of [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) Small, by its
authors.

- **Original**: `model.safetensors` from
  [depth-anything/Depth-Anything-V2-Small-hf](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf/tree/5426e4f0f36572d16453bbda7a8389317b1bef99),
  at commit `5426e4f0f36572d16453bbda7a8389317b1bef99`, SHA-256
  `3152477ce0d8d6978d76b995120de97cb5b928701fd0f817769f59e249a16b70`.
- **Licence**: the original is under the
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), and so is this copy. The
  full text is in the file `depth-anything-v2-small.LICENSE` of the release. There is no
  warranty.
- **Changes** (December 2026): only the format, from safetensors to
  [ncnn](https://github.com/Tencent/ncnn)'s, for pictures of 322x182, with the weights in half
  precision, and with the normalization of the colors in the model: it takes RGB from 0 to 1.
  It was not trained any further.
- **Source**: the script that makes these files is in
  [cdellacqua/usherd-models](https://github.com/cdellacqua/usherd-models), at the tag of the
  release.

This is not a release by the authors of Depth Anything, who neither endorse it nor have any
part in it.
