---

title: "PLAID: Patch Gaussian Latent Discriminant Modeling for Few-Shot Biometric Image Verification"
collection: publications
selection_score: 70
selected_badge: arXiv
selected_signals: [Few-Shot Verification, Training-Free, 16 Backbones, Code Available]
publication_filters: [lead-author, recognition-applied]
permalink: /publication/plaid_few_shot_biometric_verification
excerpt: '**Wanglong Lu**, Jikai Wang, Jingjing Zheng, Minglun Gong, Sima Rezaeipourfarsangi, Vinícius Veloso de Melo, Farzaneh Shoeleh, Terrence Tricco, Hanli Zhao, Xianta Jiang'
date: 2026-12-05
author_role: First author
venue: 'arXiv preprint'
paperurl: 'https://arxiv.org/abs/2612.08487'
pdfurl: 'https://arxiv.org/pdf/2612.08487'
code: 'https://github.com/LonglongaaaGo/PLAID'
teaser: 'publications/plaid_framework.png'
description: 'A training-free few-shot verification method that models genuine and forgery patch features with Gaussians for signature and fingerprint images.'

---

![PLAID framework](https://longlongaaago.github.io/images/publications/plaid_framework.png)

<b>Brief description:</b>
<div style="text-align: justify">Few-shot biometric image verification is a challenging task that requires robust feature representations and discriminative modeling to generalize effectively from limited labeled samples. We propose PLAID, a novel Patch Gaussian Latent Discriminant Modeling method, that integrates pre-trained deep feature embeddings with Gaussian-driven discriminative subspace learning. By leveraging patch-level latent features extracted from pre-trained neural networks (e.g., CNN, Transformer, Mamba), PLAID captures fine-grained spatial patterns and models class-specific distributions under a Gaussian assumption. Our method employs advanced subspace alignment techniques to maximize class separability while preserving intra-class correlations. Extensive experiments validate the effectiveness of PLAID, achieving the highest AUROC among all compared methods on all 8 few-shot biometric verification benchmarks with a ViT-base backbone (e.g., 0.997 on CEDAR and 0.993 on Digital Persona), and extending its applicability to 16 widely used neural networks.</div>

<b>Highlights:</b>
<ul>
  <li>Training-free: a new identity only needs a few genuine and forgery images, and no network is retrained.</li>
  <li>Evaluated on 5 handwritten signature and 3 fingerprint datasets.</li>
  <li>Works with 16 pre-trained CNN, Transformer, and Mamba backbones.</li>
</ul>

[[arxiv]](https://arxiv.org/abs/2612.08487)
[[pdf]](https://arxiv.org/pdf/2612.08487)
[[github]](https://github.com/LonglongaaaGo/PLAID)

Recommended citation:

```
@article{lu2026plaid,
  title   = {PLAID: Patch Gaussian Latent Discriminant Modeling for Few-Shot Biometric Image Verification},
  author  = {Lu, Wanglong and Wang, Jikai and Zheng, Jingjing and Gong, Minglun and Rezaeipourfarsangi, Sima and de Melo, Vin{\'i}cius Veloso and Shoeleh, Farzaneh and Tricco, Terrence and Zhao, Hanli and Jiang, Xianta},
  journal = {arXiv preprint arXiv:2612.08487},
  year    = {2026}
}
```
