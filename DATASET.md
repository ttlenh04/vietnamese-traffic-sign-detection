# Vietnamese traffic sign dataset

The manuscript describes collecting traffic footage in Ho Chi Minh City, Hanoi, and Can Tho, then extracting frames and labeling them in Roboflow. It reports 2,634 images, 23 sign classes, and a 70% training, 20% validation, and 10% testing split. It also describes training-set augmentation. [Paper on Springer](https://doi.org/10.1007/978-3-031-80943-9_66)

## Dataset versions and provenance

| Reference | Format | Evidence |
| --- | --- | --- |
| Study dataset | COCO annotations described in the manuscript | 2,634 images and 23 classes. The precise export used for the reported metrics has not been verified. |
| Original YOLOv8x train and evaluation commands | YOLOv8 | Both commands pointed to `Vietnam_traffic_sign.v6i.yolov8/data.yaml`. The original notebook contained a separate Roboflow v10 download cell. Its train log lists 1,945 training images and 442 validation images. Its separate evaluation log lists 224 test images. |
| Original Faster R-CNN notebook | COCO | References `detection_traffic_sign1.v1i.coco.zip`. Its saved training-dataset length is 1,919 after filtering out image records without annotations. The COCO category names shown in the notebook are numeric strings, so the mapping of that export to the paper labels requires the original dataset metadata. |
| Roboflow v8 export inspected for this repository | COCO | `Vietnam trafifc sign.v8i.coco.zip`, exported on 2023-12-05. It contains 2,604 images resized to 640 × 640, with no augmentation applied at export. Its effective set of 23 labels matches the manuscript after normalizing naming differences. |

The v8 export identifies the same Roboflow project slug, `vietnam-trafifc-sign`, used by the original YOLOv8x notebook. The identical v8 and YOLOv8x log totals of 224 test images and 282 annotations do not establish image-level identity. The v8 export has 30 fewer images than the manuscript reports and a different split ratio.

### Verified v8 split

| Split | Images | Share | Bounding-box annotations |
| --- | ---: | ---: | ---: |
| Train | 1,938 | 74.4% | 2,981 |
| Validation | 442 | 17.0% | 572 |
| Test | 224 | 8.6% | 282 |
| **Total** | **2,604** | **100%** | **3,835** |

### v8 class names

These are export labels grouped by the corresponding categories in the manuscript. The export also declares a parent category named `traffic-sign` (ID 0), which has no bounding-box annotations.

| Group | Labels as exported |
| --- | --- |
| Prohibited | No entry, No left turn sign, No right turn sign, No stopping, Speed less than 40km-h, Speed less than 50km-h, Speed less than 60km-h, No parking, Weight limit, No U-turn, No entry for containers |
| Warning | Yield intersection, Yield to right, Yield to left, Slow down, Traffic light, Dangerous turn right, Dangerous turn left, Perdestrian crossing |
| Regulatory | Pass by on right, Roundabout, Stop |
| Guide | Bus station |

## Access and reuse

The v8 COCO metadata lists the license as `Unknown`. The original data owner or maintainers can confirm availability and redistribution terms. The files in this repository therefore include dataset documentation only. The [Roboflow link from the v8 metadata](https://app.roboflow.com/datasets/vietnam-trafifc-sign/8) may require an account or project access.

To use your own authorized export, set the notebook paths to one of these layouts.

- **YOLOv8x** expects a YOLO-format `data.yaml` with valid split directories, matching label files, and the class list. Set its `path` to the absolute dataset root. For the pinned Ultralytics version, the evaluation cell writes a temporary configuration whose `val` entry points to the test split.
- **Faster R-CNN** expects a COCO directory with `train/_annotations.coco.json` and the image files referenced by that JSON. The standard split directories are `train/`, `valid/`, and `test/`. Check category IDs and the class mapping when substituting a different export.

For citations to the study, use the [published paper citation](CITATION.bib). If an authorized dataset release supplies its own citation, include that citation alongside the paper and record the version used.
