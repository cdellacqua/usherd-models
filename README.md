# usherd-models

Neural networks, converted to the format that `usherd` needs. `usherd` watches a home's
entrance with a camera on a Raspberry Pi. The conversion takes a PC and gigabytes of tools, so
it's done once, here, and everyone can download the result from the
[releases](https://github.com/cdellacqua/usherd-models/releases).

| Model | What it is | Original | Licence |
| --- | --- | --- | --- |
| [`yolov8s-oiv7`](models/yolov8s-oiv7/NOTICE.md) | Finds 601 kinds of objects, doors among them (class 164), in pictures of 640x384. For [ncnn](https://github.com/Tencent/ncnn), in half precision. | [Ultralytics' YOLOv8s, trained on Open Images V7](https://github.com/ultralytics/assets/releases/tag/v8.4.0) | AGPL-3.0 |
| [`depth-anything-v2-small`](models/depth-anything-v2-small/NOTICE.md) | Tells how near everything in a picture of 322x182 is: more is nearer, in no unit. For ncnn, in half precision. | [Depth Anything V2 Small](https://huggingface.co/depth-anything/Depth-Anything-V2-Small-hf) | Apache-2.0 |
| [`efficientvit-b1-doors`](models/efficientvit-b1-doors/NOTICE.md) | Tells how likely each part of a picture of 512x288 is to be a door. For ncnn, in half precision. | [EfficientViT-B1, trained on ADE20K](https://huggingface.co/han-cai/efficientvit-seg) | Apache-2.0 |

The models are not ours: they are converted copies, changed only in format and precision. Each
one's `NOTICE.md` says where it comes from, under which licence, and what was changed. Their
authors neither endorse this repo nor have any part in it.

## Download

Take the files from a fixed release, and check them:

```sh
release=https://github.com/cdellacqua/usherd-models/releases/download/v0.1.0
curl --fail --location --remote-name-all \
	"$release/yolov8s-oiv7.ncnn.param" "$release/yolov8s-oiv7.ncnn.bin" "$release/SHA256SUMS"
sha256sum --check SHA256SUMS
```

`SHA256SUMS` comes from the same place as the files, so it only finds broken downloads. A
program should carry the checksums that it expects.

If you pass the files on, pass on `yolov8s-oiv7.LICENSE` and `yolov8s-oiv7.NOTICE.md` too:
they are in the same release.

## Rebuild

With podman, some minutes and about 2 GB of downloads:

```sh
models/yolov8s-oiv7/convert dist
```

It downloads the original, checks its SHA-256, converts it with the versions in
`requirements.txt`, and fails unless the result is byte for byte the one in `SHA256SUMS`. That
was only tried on x86-64: another architecture may give slightly different files.

## Add or update a model

Each one has a directory in `models/`, with:

- `convert`: makes the files in the directory that it's given, and checks them. It must pin
  the original by SHA-256, and the versions of the tools that make a difference.
- `SHA256SUMS`: the files that it makes. Their names must be unique among all the models.
- `NOTICE.md`: the source, the licence and the changes. It ends up in the release notes.
- `LICENSE`: the full text of the model's licence.

When a change is meant to make other files, run `convert`, try the new files, and only then put
their checksums in `SHA256SUMS`. Add new models to the table above too.

## Release

Push an annotated tag from `main`. Its message opens the release notes:

```sh
git tag -a v0.1.0 -m "First release: the network that finds doors."
git push origin v0.1.0
```

The [workflow](.github/workflows/release.yml) converts every model again and publishes the
files, with their checksums, licences and notices. If a checksum differs, it publishes nothing.
Don't move a tag that is out: make a new one.

## Licence

[AGPL-3.0](LICENSE), for the scripts here and for the models in the table that say so.
