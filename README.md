<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Ammar Bhilwarawala. Medical image segmentation, measurement and evaluation.">
</picture>

Hi! I'm Ammar, a final-year computer science undergraduate at KIIT, Bhubaneswar (CGPA 9.03/10).
I work on medical image analysis, mostly on getting reliable measurements out of images: segment
the structure, measure it, and check that the result holds up on data the model has never seen.

So far that has meant fetal head biometry in my papers and, as a research intern in Prof. Xiaomeng
Li's group at HKUST in 2026, measurement in echocardiography. I care about the evaluation as much
as the model: held-out test sets, errors in millimetres, repeated runs, and tests across datasets.

## Segmentation and measurement

Both repositories run end to end from one command line, come with tests, and document how the code
maps onto the paper.

<table>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/FETALFusion"><img src="assets/fetalfusion.png" width="340" alt="FETALFusion architecture"></a></td>
<td valign="top">
<b>FETALFusion: Resolution-Aware State-Space Modeling for Multi-Domain Fetal Head Segmentation</b><br>
<sub>with Mainak Bandyopadhyay · IPTA 2026</sub>
<p>One model for fetal head images from two acquisition types (transabdominal and transperineal), with no label needed at test time. Each encoder stage pairs a CNN with a Mamba branch, and a landmark head that predicts the head's four extreme points acts as a shape prior. Tested on 471 held-out images against nine other methods; on HC-18, head circumference taken from its masks agrees with the reference at ICC 0.9986 (mean absolute error 2.61 mm).</p>
<a href="https://arxiv.org/abs/2610.17951">arXiv</a> · <a href="https://github.com/Ammar-ss/FETALFusion">code</a>
</td>
</tr>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/Attention-ResUNet"><img src="assets/attention-resunet.png" width="340" alt="Attention-ResUNet architecture"></a></td>
<td valign="top">
<b>Attention-ResUNet for Automated Fetal Head Segmentation</b><br>
<sub>with Mainak Bandyopadhyay · ANTIC 2025</sub>
<p>A U-Net with residual blocks throughout and an attention gate on every skip connection, so the decoder can ignore features outside the head. Trained and tested on HC-18 and compared with five other segmentation models.</p>
<a href="https://arxiv.org/abs/2604.18148">arXiv</a> · <a href="https://github.com/Ammar-ss/Attention-ResUNet">code</a>
</td>
</tr>
</table>

## Benchmarks and reproducibility

<table>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/MedMNIST_replicated"><img src="assets/medmnist.png" width="340" alt="MedMNIST rerun against the paper"></a></td>
<td valign="top">
<b>MedMNIST v2 baselines, rerun</b>
<p>The paper's ResNet-50 baselines on all 18 datasets, 12 in 2D and 6 in 3D, five seeds each: 90 runs with the authors' own training scripts, almost all of them on free Kaggle T4s. 15 of the 18 datasets come within one AUC point of the published numbers or beat them, and the three that fall short all have small test sets.</p>
<a href="https://github.com/Ammar-ss/MedMNIST_replicated">code and results</a>
</td>
</tr>
<tr>
<td width="340" valign="top"><a href="https://github.com/Ammar-ss/TCH-Net"><img src="assets/bridge.png" width="340" alt="BRIDGE benchmark overview"></a></td>
<td valign="top">
<b>BRIDGE: An Audited Cross-Dataset Benchmark for IoT Intrusion Detection</b><br>
<sub>with six co-authors at KIIT · under review at the Journal of Network and Systems Management</sub>
<p>A benchmark outside imaging. Four public datasets from three different feature extractors, joined under one 46-feature vocabulary, with duplicate records (18 to 48% of each dataset) removed before any split. The headline is uncomfortable and useful: trained on three datasets and tested on the fourth, no model, neural or tree-based, clearly beats labelling every window an attack.</p>
<a href="https://github.com/Ammar-ss/TCH-Net">code</a> · <a href="https://arxiv.org/abs/2604.11324">first version on arXiv</a>
</td>
</tr>
</table>

## Also

- **GPR-DE**, a Gaussian-process surrogate with differential evolution for the seismic control of a
  benchmark cable-stayed bridge. Second author; under review at the Journal of Vibration
  Engineering & Technologies.
- **AdaptiMed**, guideline-grounded adaptive diagnosis built on MedAgent-Pro (technical report).
- In progress: **FETALFusion-V2**, segmentation and landmark heatmaps in one network across public
  intrapartum datasets, and **CAGED**, which replaces heuristic early-exit gates in diagnostic
  agents with Dirichlet posteriors.
- National finalist, Smart India Hackathon 2025.

## Next

I'm applying to research master's and PhD programs in medical image analysis for 2027. What I want
to do next: segmentation at larger scale and in 3D, and using anatomical shape to catch the errors
that overlap scores like Dice miss. If your group works on this, I'd love to talk.

Day to day: Python and PyTorch, U-Net and Mamba models, LaTeX, Linux, Docker, and plenty of free
Kaggle GPU hours.

[ammarbhilwarawala@gmail.com](mailto:ammarbhilwarawala@gmail.com) · [LinkedIn](https://linkedin.com/in/ammar-bww) · [Hugging Face](https://huggingface.co/Ammar-ss) · [Kaggle](https://kaggle.com/ammarbhilwarawala) · [CV](https://drive.google.com/file/d/1-nYz_Jh647ffEowdqI215mtPx-tyfHsk/view?usp=drive_link)
