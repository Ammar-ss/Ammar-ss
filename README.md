<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Ammar Bhilwarawala. Medical image segmentation, mostly fetal ultrasound.">
</picture>

Hi! I'm a final-year computer science undergraduate at KIIT, Bhubaneswar with a CGPA of 9.05/10, and in
2026 I was a research intern in Prof. Xiaomeng Li's group at HKUST. Most of what I build segments
the fetal head in ultrasound.

The part of research I enjoy most is checking whether a result survives a fair test: a held-out
split, distances in millimetres instead of pixels, a second training run, a dataset the model has
never seen. Most of the work below is built around that.

## Papers

<table>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/FETALFusion"><img src="assets/fetalfusion.png" width="340" alt="FETALFusion architecture"></a></td>
<td valign="top">
<b>FETALFusion: Resolution-Aware State-Space Modeling for Multi-Domain Fetal Head Segmentation</b><br>
<sub>with Mainak Bandyopadhyay · IPTA 2026</sub>
<p>One network for transabdominal and transperineal ultrasound, with no domain label needed at test time. Every encoder stage runs a CNN branch and a Mamba branch side by side, and the costly four-directional scans are kept for the two highest resolutions. The paper compares ten methods on 471 held-out images and reads the ablation against the spread between two training runs.</p>
<a href="https://arxiv.org/abs/2610.17951">arXiv</a> · <a href="https://github.com/Ammar-ss/FETALFusion">code</a>
</td>
</tr>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/Attention-ResUNet"><img src="assets/attention-resunet.png" width="340" alt="Attention-ResUNet architecture"></a></td>
<td valign="top">
<b>Attention-ResUNet for Automated Fetal Head Segmentation</b><br>
<sub>with Mainak Bandyopadhyay · ANTIC 2025</sub>
<p>A U-Net with residual blocks throughout and an attention gate on every skip connection, so the decoder can turn down speckle and tissue outside the head. Trained and tested on HC-18.</p>
<a href="https://arxiv.org/abs/2604.18148">arXiv</a> · <a href="https://github.com/Ammar-ss/Attention-ResUNet">code</a>
</td>
</tr>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/TCH-Net"><img src="assets/bridge.png" width="340" alt="BRIDGE benchmark overview"></a></td>
<td valign="top">
<b>BRIDGE: An Audited Cross-Dataset Benchmark for IoT Intrusion Detection</b><br>
<sub>with six co-authors at KIIT · under review at the Journal of Network and Systems Management</sub>
<p>Four public datasets from three different feature extractors, joined under one 46-feature vocabulary, with duplicate records (18 to 48% of each dataset) removed before any split. The headline is uncomfortable and useful: trained on three datasets and tested on the fourth, no model, neural or tree-based, clearly beats labelling every window an attack.</p>
<a href="https://github.com/Ammar-ss/TCH-Net">code</a> · <a href="https://arxiv.org/abs/2604.11324">first version on arXiv</a>
</td>
</tr>
</table>

## Projects

<table>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/MedMNIST_replicated"><img src="assets/medmnist.png" width="340" alt="MedMNIST rerun against the paper"></a></td>
<td valign="top">
<b>MedMNIST v2 baselines, rerun</b>
<p>The paper's ResNet-50 baselines on all 18 datasets, 5 seeds each: 90 runs with the authors' own training scripts, almost all of them on free Kaggle T4s. 15 of the 18 datasets come within one AUC point of the published numbers or beat them, and the three that fall short all have small test sets.</p>
<a href="https://github.com/Ammar-ss/MedMNIST_replicated">code and results</a>
</td>
</tr>
</table>

Also:

- **GPR-DE**, a Gaussian-process surrogate with differential evolution for the seismic control of a
  benchmark cable-stayed bridge. Second author; under review at the Journal of Vibration
  Engineering & Technologies.
- **AdaptiMed**, guideline-grounded adaptive diagnosis built on MedAgent-Pro (technical report).
- In progress: **FETALFusion-V2** on intrapartum ultrasound, and **CAGED**, which replaces heuristic
  early-exit gates in diagnostic agents with Dirichlet posteriors.
- National finalist, Smart India Hackathon 2025.

## Now

Applying to research master's and PhD programs in medical image analysis for 2027. If you work on
segmentation, ultrasound or evaluation and want to talk, I'd love to hear from you.

Day to day: Python and PyTorch, U-Net and Mamba models, LaTeX, Linux, Docker, and a lot of free
Kaggle GPU hours.

[ammarbhilwarawala@gmail.com](mailto:ammarbhilwarawala@gmail.com) · [LinkedIn](https://linkedin.com/in/ammar-bww) · [Hugging Face](https://huggingface.co/Ammar-ss) · [Kaggle](https://kaggle.com/ammarbhilwarawala) · [CV](https://drive.google.com/file/d/1-nYz_Jh647ffEowdqI215mtPx-tyfHsk/view?usp=drive_link)

<sub>The banner is drawn, not scanned: a head contour and its four extreme points, the landmark prior FETALFusion is trained with.</sub>
