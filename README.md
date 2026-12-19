# ViT-OutdoorLoc: UAV Visual Localization Using Vision Transformers

This repository contains the implementation of **ViT-OutdoorLoc**, a Vision Transformer-based framework for visual localization of Unmanned Aerial Vehicles (UAVs) in outdoor environments. It investigates the use of multi-scale visual features and multimodal information to estimate UAV position and orientation.

## Overview

The framework explores three model configurations:

- **ViT Baseline:** Uses UAV RGB images with a Vision Transformer backbone.
- **Multi-Scale ViT:** Exploits features extracted from multiple transformer blocks to capture visual information at different representation levels.
- **Multi-Scale Multimodal ViT:** Extends the multi-scale approach by incorporating complementary satellite imagery and Digital Elevation Model (DEM) data.

The models are built upon the pretrained **DINOv2 ViT-S/14** backbone.

## Dataset

Experiments are designed for the **UAVLoc-M3** dataset, which provides UAV imagery and geospatial information.

The code has been tested on the AnYangRiver region, and the same implementation can be applied to the Chongmingdao and CuiJiaQiao regions
The multimodal configuration uses three input modalities:

- UAV RGB images
- Satellite imagery
- Digital Elevation Models (DEM)

**Note:** The UAVLoc-M3 dataset is not included in this repository. Users must obtain the dataset separately and configure its local path.

## Methodology

The implementation includes:

- DINOv2 ViT-S/14 pretrained feature extraction.
- Multi-scale feature extraction from selected transformer blocks.
- LoRA-based parameter-efficient adaptation.
- Multimodal data preprocessing and integration.
- Regression-based UAV pose estimation.

The estimated pose includes 3D position and orientation parameters.

## Implementation

The main implementation is provided in a Jupyter Notebook:

`code.ipynb`

The notebook covers:

1. Library imports and environment configuration.
2. Dataset inspection and annotation processing.
3. RGB, satellite and DEM preprocessing.
4. Model construction.
5. Training and validation.
6. Model evaluation and visualization.

## Requirements

The implementation uses Python and the following main libraries:

- PyTorch
- timm
- NumPy
- Pandas
- OpenCV
- Pillow
- Matplotlib
- scikit-learn

## Configuration

The main experimental settings include:

| Parameter | Value |
|---|---:|
| Backbone | DINOv2 ViT-S/14 |
| Embedding dimension | 384 |
| Input image size | 224 × 224 |
| LoRA rank | 8 |
| LoRA alpha | 16 |
| Batch size | 8 |
| Learning rate | 1e-4 |
| Maximum epochs | 15 |
| Weight decay | 0.05 |
| Random seed | 42 |
| Dataset split | 70% / 15% / 15% |

## Execution

1. Clone this repository:

   ```bash
   git clone https://github.com/Maissoun23/Me-moire26.git
   ```

2. Install the required dependencies.

3. Download and prepare the UAVLoc-M3 dataset.

4. Update `dataset_root` in the notebook configuration to point to your dataset directory.

5. Open and execute `code.ipynb` in a GPU-enabled environment such as Kaggle or Google Colab.

## Evaluation

The framework evaluates localization performance using position and orientation errors, including:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Horizontal localization error
- Orientation estimation error
- Training and validation loss
- Ground truth vs predicted values
## Research Context

This implementation supports the research work entitled:

**"ViT-OutdoorLoc: A Multi-Scale and Multi-Modal Vision Transformer Framework for UAV Localization in Outdoor Environments."**

The paper was accepted at **ICARA 2027**.

## Author

**Maissa Wahbi**

Master's Research Student in Microelectronics and Instrumentation  
ISIMM – University of Monastir, Tunisia
