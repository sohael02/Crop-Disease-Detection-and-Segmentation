\# Crop Disease Detection and Segmentation



An AI-based crop disease detection and lesion segmentation system using deep learning.



\## Project Pipeline



1\. \*\*Stage 1 – Health Detection:\*\* EfficientNet-B0 classifies leaves as healthy or diseased.

2\. \*\*Stage 2 – Disease Classification:\*\* EfficientNet-B0 identifies one of 18 disease classes.

3\. \*\*Stage 3 – Lesion Segmentation:\*\* U-Net with a DINO-ViT Small encoder generates lesion masks.



Healthy leaves exit after Stage 1. Diseased leaves proceed through classification and segmentation.



\## Segmentation Model Performance



| Metric | DeepLabV3 + ResNet50 | U-Net + DINO-ViT |

|---|---:|---:|

| Dice Score | 73.82% | 83.72% |

| IoU | 62.48% | 73.88% |

| Precision | 84.81% | 86.22% |

| Recall | 70.88% | 84.85% |

| Inference Time | 25.62 ms | 12.51 ms |



U-Net + DINO-ViT was selected as the final segmentation model based on this test comparison.



\## Dataset



\- Classification: 25,220 images across 22 folders (4 healthy and 18 diseased classes).

\- Segmentation: 588 original image-mask pairs and 2,940 augmented pairs.

\- Segmentation input size: 512 × 512 pixels.



Datasets are not included in this repository.



\## Repository Structure



```text

Crop-Disease-Detection-and-Segmentation/

├── models/

├── notebooks/

├── src/

├── results/

├── docs/

├── sample\_images/

├── README.md

├── requirements.txt

└── .gitignore

```



\## Installation



```bash

git clone https://github.com/YOUR-USERNAME/Crop-Disease-Detection-and-Segmentation.git

cd Crop-Disease-Detection-and-Segmentation

pip install -r requirements.txt

```



\## Model Weights



Model download links will be added here.



\- Stage 1: EfficientNet-B0 health detection

\- Stage 2: EfficientNet-B0 disease classification

\- Stage 3: U-Net + DINO-ViT segmentation



The large segmentation checkpoint will be hosted separately.



\## Technologies



Python, TensorFlow, Keras, PyTorch, EfficientNet-B0, U-Net, DINO-ViT, OpenCV and Streamlit.



\## Limitations



\- Performance depends on image quality and dataset characteristics.

\- External image tests are preliminary and are not independent external validation.

\- Results should be interpreted in the context of the stated dataset and test split.



\## Author



sohael



