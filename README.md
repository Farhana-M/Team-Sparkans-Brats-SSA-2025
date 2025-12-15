MICCAI 2025 Brain Tumour Segmentation Challenge: Team SPARKANS

This repository contains the full inference and ensembling pipeline used by Team SPARKANS for the MICCAI 2025 Brain Tumour Segmentation Challenge.

Our final submission is based on an ensemble of nnU-Net and MedNeXt models, with custom architectural and inference modifications.


---

Repository Overview

This repository contains newly developed code as well as slightly modified versions of the original nnUnetv2 and MedNeXt repositories.

├── networks/                 # Custom-modified nnU-Net and MedNeXt network definitions.
├── models/                   # Trained model weights and checkpoints.
├── prepare_*.py               # Preprocessing and inference preparation scripts.
├── convert_mednext_npz.py     # Converts MedNeXt outputs for ensembling.


---

Model Architecture

This final BraTS2025 submission is an Ensemble Strategy from nnUnet and MedNeXt trained predictions. Models include custom augmentation strategies and transfer learning.

The final prediction is obtained by ensembling outputs from two independent segmentation frameworks:

nnU-Net v2 (custom-modified)

MedNeXt (custom-modified)


Both models were trained independently and produce voxel-wise multi-class probability maps. These probability maps are combined during post-processing to generate the final segmentation.

Custom Network Modifications

All changes are located in the networks/ directory. These include:

Changes to augmentation strategies.
  
A class weighted enseble option for nnunet.

---
Trained Models

All trained checkpoints are stored in the models/ directory. Models were trained on BraTS SSA and a subset of adult glioma cases.

---
Inference Pipeline

Preparation Scripts (prepare_*.py)

The prepare scripts are responsible for preparing data and configuration files prior to inference. This is needed for mapping modalities to the correct order for inference.

These scripts must be run before inference to ensure consistency between models.


MedNeXt Conversion (convert_mednext_npz.py)

MedNeXt produces predictions in its native format after inference. The script:

convert_mednext_npz.py

Loads MedNeXt prediction outputs

Converts them into nnU-Net–compatible .npz probability maps

Aligns class ordering and spatial metadata


This conversion step is required before ensembling MedNeXt outputs with nnU-Net predictions.


---

Ensembling

Ensembling is performed by:

1. Loading nnU-Net probability maps


2. Loading converted MedNeXt probability maps


3. Averaging (or weighted averaging) class-wise probabilities


4. Applying argmax and post-processing



The final output is a BraTS-compliant segmentation mask.

The "sparkans.sh" file contains the commands that can be run to obtain final ensembled outputs.


---

Notes

This repository is research code provided for transparency and reproducibility.

Paths, environment variables, and dataset locations may need to be adapted to your system.

For challenge submission, ensure output files follow the MICCAI BraTS naming and formatting requirements.



---

Team SPARKANS

MICCAI 2025 Brain Tumour Segmentation Challenge
