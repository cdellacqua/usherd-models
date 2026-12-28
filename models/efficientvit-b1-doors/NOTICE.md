## efficientvit-b1-doors

`efficientvit-b1-doors.ncnn.param` and `efficientvit-b1-doors.ncnn.bin` are a converted copy of
[EfficientViT](https://github.com/mit-han-lab/efficientvit)-B1 for semantic segmentation,
trained on ADE20K, by its authors.

- **Original**: `efficientvit_seg_b1_ade20k.pt` from
  [han-cai/efficientvit-seg](https://huggingface.co/han-cai/efficientvit-seg/tree/cf3ccaf9cbaf670a2cb283612773546824ca0aa1),
  at commit `cf3ccaf9cbaf670a2cb283612773546824ca0aa1`, SHA-256
  `59cca6a7ff4d1a6494b7f12072c6a68fee40ef401e971f26af01a2e0f3c8f5e7`; and the code of the model, at
  commit `de7d7733cc0329f391b33f1f459271562ec27bd5` of the authors' repo.
- **Licence**: the original is under the
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), and so is this copy. The
  full text is in the file `efficientvit-b1-doors.LICENSE` of the release. There is no warranty.
- **Changes** (December 2026): the format, from PyTorch's to
  [ncnn](https://github.com/Tencent/ncnn)'s, for pictures of 512x288, with the weights in half
  precision, and with the normalization of the colors in the model: it takes RGB from 0 to 1. Of
  the 150 classes, only how likely "door" and "screen door" are comes out, added up, for each cell
  of 8 by 8 pixels. It was not trained any further.
- **Source**: the script that makes these files is in
  [cdellacqua/usherd-models](https://github.com/cdellacqua/usherd-models), at the tag of the
  release.

This is not a release by the authors of EfficientViT, who neither endorse it nor have any part in
it.
