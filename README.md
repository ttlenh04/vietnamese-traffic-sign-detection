# Vietnamese Traffic Sign Detection for Advanced Driving Assistant: Comparison Between YOLOv8 and Faster RCNN

Research companion for the Vietnamese traffic sign detection study by **T. P. Huan and P. P. C. Lenh** (2025, ICTA 2024). The study compares YOLOv8 and Faster R-CNN for object detection across 23 road sign classes in Vietnam, covering prohibited, warning, regulatory, and guide signs.

[Paper on Springer](https://doi.org/10.1007/978-3-031-80943-9_66) · [Cite the paper](#cite-this-work) · [Notebooks](#notebooks) · [Dataset](DATASET.md)

## Cite this work

If this work informs your research, please cite the published conference paper. GitHub's **Cite this repository** panel also provides APA and BibTeX through [CITATION.cff](CITATION.cff).

Huan, T. P., & Lenh, P. P. C. (2025). Vietnamese Traffic Sign Detection for Advanced Driving Assistant: Comparison Between YOLOv8 and Faster RCNN. In *Advances in Information and Communication Technology*, Lecture Notes in Networks and Systems, vol. 1205, pp. 617–628. Springer, Cham. [DOI: 10.1007/978-3-031-80943-9_66](https://doi.org/10.1007/978-3-031-80943-9_66)

[BibTeX file](CITATION.bib)

```bibtex
@inproceedings{huan2025vietnamese,
  author    = {Huan, T. P. and Lenh, P. P. C.},
  title     = {Vietnamese Traffic Sign Detection for Advanced Driving Assistant:
               Comparison Between {YOLOv8} and Faster {RCNN}},
  booktitle = {Advances in Information and Communication Technology},
  series    = {Lecture Notes in Networks and Systems},
  volume    = {1205},
  pages     = {617--628},
  year      = {2025},
  publisher = {Springer, Cham},
  doi       = {10.1007/978-3-031-80943-9_66},
  url       = {https://doi.org/10.1007/978-3-031-80943-9_66}
}
```

## Notebooks

| Notebook | Model | Evidence in the original saved outputs |
| --- | --- | --- |
| [YOLOv8x](notebooks/yolov8x.ipynb) | Ultralytics YOLOv8x | The recorded 50-epoch training attempt was interrupted at 0/122 batches in the first epoch. A separate checkpoint was evaluated on 224 test images with 282 annotations and returned mAP@50 of 0. |
| [Faster R-CNN](notebooks/faster-rcnn-mobilenetv3.ipynb) | Torchvision Faster R-CNN with MobileNetV3-Large FPN | Training loss was recorded for all 50 epochs, indexed 0–49. The notebook contains training code and a sample visualization, with no mAP evaluation. |

Open the notebooks in Google Colab with a GPU runtime. Add a dataset you have permission to access and replace the paths in the notebook configuration cells. For YOLOv8x, provide a YOLO-format `data.yaml` and supply your own trained checkpoint to run evaluation. For Faster R-CNN, provide the extracted COCO directory containing `train/_annotations.coco.json`, or configure an authorized ZIP to extract. See [dataset versions and layouts](DATASET.md).

The public notebook copies have refreshed dataset path configuration and omit the saved outputs. Their original training logic is retained. The available logs document prior execution and provide insufficient evidence to reproduce the paper's scores.

## Results reported in the paper

| Model | mAP@50 | mAP@50–95 |
| --- | ---: | ---: |
| YOLOv8 | 95.9% | 78.6% |
| Faster R-CNN | 95.3% | 76.2% |

Source for the comparison and citation metadata: [Springer conference paper](https://doi.org/10.1007/978-3-031-80943-9_66).

## Dataset

The manuscript describes 2,634 images. An available Roboflow v8 COCO export contains 2,604 images and shares the paper's 23 sign classes. Its exact relationship to the experimental split remains unverified. The [dataset notes](DATASET.md) document class names, counts, provenance, and access.

[Zenodo archive and dataset DOI](https://doi.org/10.5281/zenodo.24690273) · [Explore the dataset on Kaggle](https://www.kaggle.com/datasets/phamphanconglenh/vietnamese-traffic-sign-detection) · [Download the original COCO ZIP (156 MB)](https://github.com/ttlenh04/vietnamese-traffic-sign-detection/releases/download/dataset-v8-coco/vietnamese-traffic-signs-roboflow-v8-coco.zip)

![Six labeled examples of Vietnamese traffic signs from Roboflow v8 with COCO bounding boxes](images/dataset-preview.png)

The dataset is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). If you use it, please [cite the associated paper](#cite-this-work) and report the dataset version as **Roboflow v8 (COCO, 2,604 images)**.
