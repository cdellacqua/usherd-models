## yolov8s-oiv7

`yolov8s-oiv7.ncnn.param` and `yolov8s-oiv7.ncnn.bin` are a converted copy of a model by
[Ultralytics](https://github.com/ultralytics/ultralytics): YOLOv8s, trained on Open Images V7.

- **Original**: [`yolov8s-oiv7.pt`](https://github.com/ultralytics/assets/releases/download/v8.4.0/yolov8s-oiv7.pt)
  from release [v8.4.0](https://github.com/ultralytics/assets/releases/tag/v8.4.0) of
  `ultralytics/assets`, SHA-256
  `4663086e1b8edbc4202a9ec589b03195ed149ef8aa8beeb4b503e0e35ff1731a`.
- **Licence**: the original is Ultralytics' and under the
  [GNU AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), and so is this copy. The full
  text is in the file `yolov8s-oiv7.LICENSE` of the release. There is no warranty.
- **Changes** (December 2026): only the format, from PyTorch's to
  [ncnn](https://github.com/Tencent/ncnn)'s, for pictures of 640x384, with the weights in half
  precision. It was not trained any further.
- **Source**: the script that makes these files from the original, with the versions of
  everything that it uses, is in
  [cdellacqua/usherd-models](https://github.com/cdellacqua/usherd-models), at the tag of the
  release.

This is not a release by Ultralytics, who neither endorse it nor have any part in it.
