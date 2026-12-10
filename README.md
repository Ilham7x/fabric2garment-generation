# 👗 fabric2garment-generation

**GenAI-Driven Image Generation Pipeline for Sustainable Garment Design and Waste Reduction in Fashion Production**

This repository supports a research project focused on using Generative AI to assist sustainable fashion design. It includes a curated fabric dataset, a ComfyUI-based image generation setup, evaluation notebooks, and the generated outputs used to assess model performance.

---

## 📁 Dataset Overview

The `fabric_images/` folder contains **10 preprocessed fabric images**, which were used as conditioning inputs for the garment generation pipeline. These images were extracted from product thumbnails in the [Fashion Product Images Dataset (Kaggle)](https://www.kaggle.com/datasets/paramaggarwal/fashion-product-images-dataset) and carefully curated for texture clarity.

### Image Preprocessing

All fabric images have been:
- Resized to 512×512 pixels using LANCZOS interpolation for optimal texture fidelity.
- Saved as high-quality PNG files.
- Renamed using a consistent format: `fabric_01.png` to `fabric_10.png`.

These preprocessed images were used in a Stable Diffusion 1.5-based pipeline implemented via ComfyUI, conditioned by both fabric image input and simple text prompts (e.g., “a checkered floral dress from this fabric”).

---

## ⚙️ ComfyUI Implementation

The notebook `ComfyUI Implementation.ipynb` sets up ComfyUI in Google Colab and downloads the model checkpoints. The image-conditioned generation workflow was then run in the ComfyUI interface using:
- Pretrained Stable Diffusion 1.5 models with LoRA adapters (inference only; no models were trained or fine-tuned).
- Fixed parameters for a fair comparison: **CFG = 8**, **Steps = 50**, **Denoise = 0.85**, **Sampler = Euler**, **Seed = 2024**.

---

## 📊 Evaluation Metrics

The notebook `Fabric2Garment_Evaluation.ipynb` computes each metric by comparing the generated garments with their input fabric images:

| Metric | What it measures | Better |
|---|---|---|
| **FID** | Distance between the feature distributions of generated garments and input fabrics | Lower |
| **KID** | Similar to FID, but more stable for small sample sizes | Lower |
| **SSIM** | Structural similarity between each garment and its input fabric | Higher |
| **LPIPS** | Perceptual distance (texture and fine detail) between each garment and its input fabric | Lower |
| **CLIP-S** | Alignment between the generated garment and its text prompt | Higher |

The file `Fabric2Garment_Evaluation-20250519T201500Z-1-001.zip` contains the evaluation data: the input fabric images and the generated garments for all three models (`generated_dreamshaper/`, `generated_realisticvision/`, `generated_majicmix/`).

### Results

Three pretrained Stable Diffusion 1.5 models were compared across the ten fabric–garment pairs:

| Model | FID ↓ | KID ↓ | SSIM ↑ | LPIPS ↓ | CLIP-S ↑ |
|---|---|---|---|---|---|
| DreamShaper v8 | 411.89 | 0.182 | 0.393 | **0.608** | 0.269 |
| Realistic Vision v5.1 | **362.12** | **0.089** | **0.446** | 0.663 | **0.283** |
| MajicMix v5 | 387.61 | 0.173 | 0.337 | 0.643 | 0.266 |

*With only ten image pairs, FID and KID are high-variance and best read as relative comparisons between models.*

### 🔍 Key Finding

Realistic Vision v5.1 achieved the best FID score, while DreamShaper v8 achieved the best perceptual similarity to the input fabric (LPIPS) but the worst FID. The metrics disagreed about which model was best, suggesting that widely used image-quality metrics may not capture the fabric fidelity that matters to designers. Patterns such as stripes and checks were especially difficult for all models to reproduce.

---

## 🎯 Project Objective

This research explores how GenAI models can reduce textile waste by:
- **Generating realistic garment visuals** using digital fabric inputs.
- **Minimizing the need for physical sampling**, which contributes significantly to pre-consumer waste in fashion production.
- Empowering designers with **creative, low-waste prototyping tools**.

---

## 📄 Publication

This work was published in the *Proceedings of the AAAI Symposium Series* (AAAI Summer Symposium Series 2025, SuSS-25: Human-AI Collaboration).

Paper: [Read the paper](https://ojs.aaai.org/index.php/AAAI-SS/article/view/36056/38211) · DOI: [10.1609/aaaiss.v6i1.36056](https://doi.org/10.1609/aaaiss.v6i1.36056)

---

## 📚 Citation

If you reference this repository or dataset in your work, please cite as:

```
Ghori, I., Karim, K., & Alkawadri, D. (2025).
GenAI-Driven Image Generation Pipeline for Sustainable Garment Design and Waste Reduction in Fashion Production.
Proceedings of the AAAI Symposium Series, 6(1).
https://doi.org/10.1609/aaaiss.v6i1.36056
```
