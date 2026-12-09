---

title: "CMRC: Consistent Multi-Level Representation Calibration for Cross-Domain Zero-Shot Anomaly Detection"
collection: publications
author_role: Corresponding author (fifth author)
publication_filters: [recognition-applied]
permalink: /publication/cmrc_zero_shot_anomaly_detection
excerpt: 'Hangxu Fang, Gui Wang, Jinjian Wu, Liyan An, **Wanglong Lu**∗, Hanli Zhao∗'
date: 2026-12-01
publication_year: 2027
online_year: 2026
venue: 'Neurocomputing 715, 135866'
paperurl: 'https://www.sciencedirect.com/science/article/pii/S0925231226032649'
doiurl: 'https://doi.org/10.1016/j.neucom.2026.135866'
teaser: 'publications/cmrc_framework.png'
description: 'A multi-level representation calibration method that makes source-derived thresholds transfer better in cross-domain zero-shot anomaly detection.'

---

![CMRC framework](https://longlongaaago.github.io/images/publications/cmrc_framework.png)

<b>Brief description:</b>
<div style="text-align: justify">Zero-shot anomaly detection requires detecting anomalies in unseen target domains using only source-domain training data. While vision-language models provide a strong foundation, existing methods do not sufficiently address the systematic scale drift of decision signals across the pixel, image, and semantic levels under domain shift, which makes source-derived thresholds less reliable even when threshold-free metrics remain strong. To improve the effectiveness of transferring source-domain thresholds to unseen target domains, we propose Consistent Multi-Level Representation Calibration (CMRC) to enhance the cross-domain stability of multi-level representations. At the pixel level, a spectral representation calibrator suppresses frequency noise from domain shift by treating the patch token spectrum as a calibration target rather than a discriminative cue. At the image level, a dual-tier prototype reference memory provides a transferable normal reference using a shared global prototype bank and per-class residual banks. At the semantic level, a semantic retrieval prompt calibrator adapts class-conditioned prompts through learned offsets and retrieval-based interpolation for unseen categories. Experiments on 15 industrial and medical benchmarks demonstrate strong cross-domain detection performance and improved transferability of source-derived decision thresholds without target-domain recalibration.</div>

<b>Highlights:</b>
<ul>
  <li>Calibrates decision signals at the pixel, image, and semantic levels under domain shift.</li>
  <li>Improves the transfer of source-derived thresholds to unseen domains without target-domain recalibration.</li>
  <li>Evaluated on 15 industrial and medical benchmarks.</li>
</ul>

[[paper]](https://www.sciencedirect.com/science/article/pii/S0925231226032649)
[[doi]](https://doi.org/10.1016/j.neucom.2026.135866)

Recommended citation:

```
@article{fang2027cmrc,
  title   = {CMRC: Consistent multi-level representation calibration for cross-domain zero-shot anomaly detection},
  author  = {Fang, Hangxu and Wang, Gui and Wu, Jinjian and An, Liyan and Lu, Wanglong and Zhao, Hanli},
  journal = {Neurocomputing},
  volume  = {715},
  pages   = {135866},
  year    = {2027},
  doi     = {10.1016/j.neucom.2026.135866}
}
```
