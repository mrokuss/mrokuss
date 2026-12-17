## Hi there 👋

I'm Max, a Google PhD Fellow and PhD Scholar at the German Cancer Research Center (DKFZ), working at the intersection of deep learning and medical imaging. My research centers on combining segmentation, temporality and language. I am developing promptable, interactive tools for vision-language grounding, longitudinal analysis, tracking, and multimodal understanding. I aim to make these technologies intuitive, reliable, and accessible for both research and clinical use.

### 🧠 My Projects

- [https://github.com/MIC-DKFZ/nnInteractive](https://github.com/MIC-DKFZ/nnInteractive): A comprehensive 3D interactive segmentation method supporting diverse prompts like points, scribbles, boxes, and a novel lasso prompt integrated into widely used image viewers like Napari, MITK and 3D Slicer.

- [https://github.com/MIC-DKFZ/LesionAgent](https://github.com/MIC-DKFZ/LesionAgent): A training-free LLM agent that reads longitudinal CT scans end to end, from the images to the clinical assessment, using 3D foundation models as tools and a deterministic guideline engine for every measurement.

- [https://github.com/MIC-DKFZ/VoxTell](https://github.com/MIC-DKFZ/VoxTell) (CVPR26): A 3D vision–language model that maps free-form text prompts, from single words to clinical sentences, directly to volumetric masks across CT, PET, and MRI, smimilar in spirit to SAM3.

- [https://github.com/prov-lesionparse/LesionParse](https://github.com/prov-lesionparse/LesionParse) [![Microsoft Research](https://img.shields.io/badge/Microsoft_Research-0078D4?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyMyAyMyI+PHBhdGggZmlsbD0iI2YyNTAyMiIgZD0iTTEgMWgxMHYxMEgxeiIvPjxwYXRoIGZpbGw9IiM3ZmJhMDAiIGQ9Ik0xMiAxaDEwdjEwSDEyeiIvPjxwYXRoIGZpbGw9IiMwMGE0ZWYiIGQ9Ik0xIDEyaDEwdjEwSDF6Ii8+PHBhdGggZmlsbD0iI2ZmYjkwMCIgZD0iTTEyIDEyaDEwdjEwSDEyeiIvPjwvc3ZnPg==)](https://aka.ms/rwe): A 3D vision-language model for lesion segmentation in CT that learns from both voxel masks and 315K routine radiology reports, setting a new state of the art on seven held-out cohorts.

- [https://github.com/MIC-DKFZ/nnssl](https://github.com/MIC-DKFZ/nnssl): nnFoundation, CNN- and transformer-based 3D radiology foundation models pretrained on 2.1M CT, MRI, and PET volumes, ready to use in nnU-Net and nnDetection.

- [https://github.com/MIC-DKFZ/LesionLocator](https://github.com/MIC-DKFZ/LesionLocator) (CVPR25): A framework for zero-shot universal tumor segmentation and tracking in 3D whole-body imaging combining a large-scale lesion dataset, promptable segmentation, and deep-learning-based image registration.

- [https://github.com/MIC-DKFZ/LongiSeg](https://github.com/MIC-DKFZ/LongiSeg) (MICCAI24 & MICCAI26 Oral, 🏆 Young Scientist Award): A framework for longitudinal medical image segmentation & promptable lesion tracking leveraging temporal information across timepoints and human-in-the-loop support.

- [https://github.com/MIC-DKFZ/Skeleton-Recall](https://github.com/MIC-DKFZ/Skeleton-Recall) (ECCV24): A loss function designed to enhance connectivity conservation in thin tubular structure segmentation without incurring massive computational overheads.

- [https://github.com/MIC-DKFZ/BreastDivider](https://github.com/MIC-DKFZ/BreastDivider) (MICCAI25 WOMEN): The first large-scale dataset and model for left/right breast segmentation in MRI, featuring over 17,000 3D scans with partial lesion annotations.


I'm also a maintainer and contributor to the well-known [nnU-Net](https://github.com/MIC-DKFZ/nnUNet) [![GitHub stars](https://img.shields.io/github/stars/MIC-DKFZ/nnUNet.svg?logo=github&label=Stars)](https://github.com/MIC-DKFZ/nnUNet) framework - one of the cornerstones of modern medical image segmentation.

Aside from my main projects I regularly participate in a variety of challenges in the CVPR, MICCAI and other communities:

- 🥇 **[Foundation Models for Interactive 3D Biomedical Image Segmentation](https://www.codabench.org/competitions/5263/) @ CVPR 2025** – First place using nnInteractive
- 🥇 **1st place [autoPET/CT IV](https://autopet-iv.grand-challenge.org/tasks/#task-2-lesion-segmentation-in-longitudinal-ct) @ MICCAI 2025** – Longitudinal CT lesion tracking 
- 🥇 **1st place [PANTHER](https://panther.grand-challenge.org/) @ MICCAI 2025** - Pancreatic Tumor Segmentation in Diagnostic & Linac MRIs
- 🥇 **1st place [ODELIA](https://odelia2025.grand-challenge.org/) @ MICCAI 2025** - Breast Cancer Classification in MRI
- 🥇 **1st place [autoPET III](https://autopet-iii.grand-challenge.org/) @ MICCAI 2024** – PET/CT lesion segmentation across multiple tracers and centers  
- 🥇 **1st place [TopCoW](https://topcow23.grand-challenge.org/) @ MICCAI 2023** – Multiclass brain vasculature segmentation  
- 🥇 **1st place [ToothFairy](https://toothfairy2.grand-challenge.org/) @ MICCAI 2024** – Part of the winning team in CBCT segmentation for surgical planning  
- 🥉 **3rd place [AortaSeg](https://aortaseg24.grand-challenge.org/) @ MICCAI 2024** – High-resolution aortic multiclass segmentation  
- 💰 **[Kaggle Vesuvius Challenge 2023](https://www.kaggle.com/competitions/vesuvius-challenge-ink-detection)** – 7th out of 1514, $6,500 prize for ancient ink detection

### More stuff about me

- 🏆 **Young Scientist Award @ MICCAI 2026** for [Exploiting Longitudinal Context in Clinician-Verified Interactive Lesion Tracking](https://arxiv.org/abs/2605.23118)
- 🎤 Invited Speaker at _[Best of ECCV](https://www.youtube.com/watch?v=3pPOJuO9bxs)_ and _[Voxel51 Visual AI in Healthcare](https://www.youtube.com/watch?v=Bh8tqpHFQF0)_ Events
- 🪟 Interned at [Microsoft Research USA](https://aka.ms/rwe), where I developed [LesionParse](https://github.com/prov-lesionparse/LesionParse)
- 🏅 AI Hero Award – Helmholtz Hackathon on Sustainable AI
- 🧠 Co-lead of [The Human Radiome Project](https://human-radiome-project.de) (Helmholtz Foundation Model Initiative)
- 📅 Organizer at [heidelberg.ai](https://heidelberg.ai) an initiative hosting AI talks and networking events

Feel free to reach out if you're interested in collaboration or just want to chat!
