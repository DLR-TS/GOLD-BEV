<h1 align="center">GOLD-BEV</h1>

<p align="center">
  <strong>GrOund and aeriaL Data for Dense Semantic BEV Mapping of Dynamic Scenes</strong><br>
  <a href="https://wacv.thecvf.com/Conferences/2027"><strong>WACV 2027</strong></a>
</p>

<p align="center">
  <a href="https://www.dlr.de/en/eoc/about-us/remote-sensing-technology-institute/photogrammetry-and-image-analysis/public-datasets/gold-bev-ground-and-aerial-data-for-dense-semantic-bev-mapping-of-dynamic-scenes"><strong>Download&nbsp;dataset</strong></a> &nbsp;·&nbsp;
  <a href="https://arxiv.org/abs/2604.19411"><strong>Preprint</strong></a> &nbsp;·&nbsp;
  <a href="https://youtu.be/nKUzvoubZ-M"><strong>4-minute&nbsp;talk</strong></a> &nbsp;·&nbsp;
  <a href="assets/GOLD-BEV_WACV2027_Poster.pdf"><strong>Poster&nbsp;(PDF)</strong></a> &nbsp;·&nbsp;
  <a href="#model-weights"><strong>Model&nbsp;availability</strong></a> &nbsp;·&nbsp;
  <a href="#citation"><strong>Cite</strong></a>
</p>

GOLD-BEV pairs onboard camera and LiDAR data with **synchronized helicopter images**. The aerial view provides training targets for **dense semantic mapping** and **overhead RGB reconstruction** for autonomous driving.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/videos/synchronized-still.webp">
  <img src="assets/videos/synchronized.webp" width="100%" alt="Yellow arrows follow a white car passing on the left in the front camera, the synchronized helicopter image and the purple vehicle pseudo-label.">
</picture>

**Follow the white car.** As it passes on the left, the yellow arrows mark the same vehicle in the camera image, the helicopter photo and the semantic labels.

[Original MP4 · 10 s](assets/videos/synchronized.mp4) · [Watch with narration at 1:24](https://youtu.be/nKUzvoubZ-M?t=84) · [Why timing matters](#why-timing-matters)

## One intersection, two predictions

At inference, our diffusion model uses **only the onboard camera and LiDAR**. It predicts both the overhead RGB image and the semantic bird’s-eye-view (BEV) map. The right column shows the training targets.

| Onboard inputs | Predictions | Training targets |
| :---: | :---: | :---: |
| <img src="assets/turn/camera.jpg" alt="Front camera view of a vehicle turning right at an intersection" width="260"><br>Front camera | <img src="assets/turn/rgb-prediction.jpg" alt="Reconstructed overhead RGB view of the turn and nearby traffic" width="260"><br>RGB reconstruction | <img src="assets/turn/aerial.jpg" alt="Synchronized helicopter photo cropped around the recording vehicle" width="260"><br>Helicopter image |
| <img src="assets/turn/lidar.jpg" alt="LiDAR returns projected onto the ground plane" width="260"><br>LiDAR in BEV | <img src="assets/turn/semantic-prediction.jpg" alt="Predicted semantic map with vehicles in purple along the bend" width="260"><br>Semantic map | <img src="assets/turn/pseudo-labels.jpg" alt="Reference semantic pseudo-labels for the same intersection" width="260"><br>Pseudo-labels |

The car is centered in a **600 × 600 pixel** grid with its heading pointing up. Each pixel covers about **7 × 7 cm**, giving a **42 × 42 m** view. The purple shapes mark vehicles.

[Watch the reconstruction examples at 2:06](https://youtu.be/nKUzvoubZ-M?t=126)

<details>
<summary>More examples of road scenes and semantic predictions</summary>

### Synchronized samples

Each row shows the onboard observations, the corresponding aerial view and the semantic labels.

![GOLD-BEV samples with camera images, LiDAR, aerial crops and semantic labels](assets/data_sample.png)

### Semantic mapping

![Examples of predicted BEV maps for highway and urban scenes](assets/prediction_figure.png)

</details>

## BEVFusion on a recorded drive

We trained [BEVFusion](https://doi.org/10.1109/ICRA48891.2023.10160968) on GOLD-BEV and replayed a drive using the car’s camera and LiDAR. The right panel shows the model’s prediction at each step.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/videos/bevfusion-still.webp">
  <img src="assets/videos/bevfusion.webp" width="100%" alt="A recorded drive past parked cars. The front camera and LiDAR are the two sensor inputs. The map on the right shows BEVFusion predictions, with vehicles in purple.">
</picture>

[Original MP4 · 10 s](assets/videos/bevfusion.mp4) · [Watch with narration at 3:15](https://youtu.be/nKUzvoubZ-M?t=195)

## Get the data

We recorded about **60 km** of urban, suburban and highway driving around Braunschweig, Germany. Each sample pairs an aerial image with a front camera image, scans from two LiDAR sensors, odometry and GNSS/INS measurements.

1. Open the **[DLR download page](https://www.dlr.de/en/eoc/about-us/remote-sensing-technology-institute/photogrammetry-and-image-analysis/public-datasets/gold-bev-ground-and-aerial-data-for-dense-semantic-bev-mapping-of-dynamic-scenes)** ([Deutsch](https://www.dlr.de/de/eoc/ueber-uns/institut-fuer-methodik-der-fernerkundung/photogrammetrie-und-bildanalyse/offentliche-datensatze/gold-bev-ground-and-aerial-data-for-dense-semantic-bev-mapping-of-dynamic-scenes)) and start with **Metadata** for the file structure.
2. Download **Dataset Part 0** through **Dataset Part 18** for the full sensor data. The vehicle-centered aerial crops serve as RGB reconstruction targets.
3. Choose the annotations for your task.

| DLR download | How to use it |
| --- | --- |
| **Pseudo Labels** | Train a dense semantic map predictor. The labels combine aerial segmentation with high-confidence LiDAR predictions for vulnerable road users. |
| **Manual Annotation** | Evaluate dense segmentation on 100 manually labeled test frames. |
| **LiDAR Annotation** | Evaluate on the 45-frame LiDAR holdout. Score only cells with manually labeled LiDAR observations. |

The five classes are **road**, **sidewalk**, **building**, **vehicle** and **vulnerable road user (VRU)**.

<details>
<summary>How the helicopter and car record the same scene</summary>

![Synchronized aerial and vehicle observations and their alignment in a car-centered grid](assets/teaser_gold.png)

</details>

## Model weights

The [dataset and annotations](#get-the-data) are available. **Trained checkpoints are not yet public.** DLR’s internal export control review is underway. We can’t yet confirm which checkpoints we can share or when.

Follow [issue #1](https://github.com/DLR-TS/GOLD-BEV/issues/1) for updates on weights, configurations and inference code.

## WACV 2027 benchmark

We split the route geographically so the test set covers different roads. The [DLR catalog](https://www.dlr.de/en/eoc/about-us/remote-sensing-technology-institute/photogrammetry-and-image-analysis/public-datasets/gold-bev-ground-and-aerial-data-for-dense-semantic-bev-mapping-of-dynamic-scenes) lists **8,199 samples**. The WACV benchmark uses **8,134** after synchronization and quality filtering.

| Training | Validation | Test | Total |
| ---: | ---: | ---: | ---: |
| 6,431 | 810 | 893 | **8,134** |

### Dense semantic mapping

We evaluated these camera and LiDAR models on **100 manually labeled test frames** using mean intersection over union (mIoU). All four use dense pseudo-labels for training, without additional sparse LiDAR supervision.

| Model | mIoU | Static mIoU | Vehicle IoU | VRU IoU |
| :--- | ---: | ---: | ---: | ---: |
| SegFormer | 49.0% | 64.3% | 48.7% | 3.1% |
| Diffusion | 49.6% | 68.0% | 43.9% | 0.0% |
| LSS–LiDAR (gated) | 52.3% | 69.8% | 48.7% | 3.4% |
| **BEVFusion** | **54.1%** | **71.2%** | **51.0%** | **5.7%** |

The full 893-frame test set has pseudo-labels for measuring agreement with the labeling models.

### Why timing matters

The road stays in place while vehicles move. To measure how label timing affects segmentation, we trained SegFormer twice on the **same 6,243 camera–LiDAR pairs** from GOLD-BEV.

- **Synchronized labels.** We used the helicopter image captured at the time of each onboard observation.
- **Time-shifted labels.** We cropped the same location at the same heading from a different helicopter image. The median time offset was **about 9 seconds**.

We evaluated both models on the **same 100 manually labeled, synchronized BEV maps**. The drop in vehicle IoU was much larger than the change in static mIoU.

| Metric | Synchronized labels | Time-shifted labels | Drop |
| :--- | ---: | ---: | ---: |
| **Vehicle IoU** | **48.9%** | **12.5%** | **36.4 percentage points** |
| Static mIoU | 63.7% | 60.3% | 3.4 percentage points |

This experiment used a smaller training subset than the [main benchmark](#wacv-2027-benchmark) and omitted VRU supervision.

## Citation

**Joshua Niemeijer, Alaa Eddine Ben Zekri, Reza Bahmanyar, Philipp M. Schmälzle, Houda Chaabouni-Chouayakh and Franz Kurz**<br>
German Aerospace Center (DLR) · Digital Research Center of Sfax

The [benchmark above](#wacv-2027-benchmark) reports the WACV 2027 results. To cite GOLD-BEV, use the [original preprint](https://arxiv.org/abs/2604.19411) listed by DLR.

```bibtex
@misc{niemeijer2026goldbev,
  title         = {{GOLD-BEV: GrOund and aeriaL Data for Dense Semantic BEV Mapping of Dynamic Scenes}},
  author        = {Niemeijer, Joshua and Ben Zekri, Alaa Eddine and
                   Bahmanyar, Reza and Schmälzle, Philipp M. and
                   Chaabouni-Chouayakh, Houda and Kurz, Franz},
  year          = {2026},
  eprint        = {2604.19411},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  doi           = {10.48550/arXiv.2604.19411}
}
```

## License

The GOLD-BEV dataset is available under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). See [LICENSE](LICENSE) for the full terms.
