# Assignment 4 — Modern Data Science Workflows

**Name:** Parham Moshashaei
**Student ID:** 402111389

This notebook implements all six parts of **Assignment 4** for the *Advanced
Data Science* course.  The focus is on modern data-science workflows that go
beyond classical ML:

- End-to-end ML pipelines (pandas + scikit-learn)
- Handling imbalanced data
- Variational Autoencoders (VAE / β-VAE)
- Generative Adversarial Networks (GAN)
- Denoising Diffusion Probabilistic Models (DDPM)
- Explainable AI (Grad-CAM, SHAP, superpixel, ELI5)

## Datasets (re-used from previous homeworks)

| Dataset | Source | Used in |
|---------|--------|---------|
| **World Bank inflation** (`API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_287.csv`) | HW1, HW2, HW3 | Parts 1, 2 and Bonus |
| **Fashion-MNIST** (28×28 grayscale, 10 classes) | HW3 | Parts 3, 5, 6 |
| **MNIST** (28×28 grayscale, 10 digits) | downloaded in-notebook | Part 4 |

## Notebook structure

| Part | Topic | Highlights |
|------|-------|-----------|
| 1 | **ML Pipelines** | `pandas.pipe` cleaning → `ColumnTransformer` preprocessing → 4 imputers (mean/median/KNN/iterative) → end-to-end RF pipeline (saved to disk) |
| 2 | **Imbalanced Data** | Undersampling, oversampling, SMOTE, cost-sensitive learning — all compared on F1, balanced accuracy, recall |
| 3 | **VAE** | Convolutional VAE on Fashion-MNIST, β-VAE experiment (β ∈ {0.1, 1, 4}), latent interpolation & random sampling |
| 4 | **GAN** | Generator + Discriminator on MNIST, non-saturating loss, sample grid across epochs, mode-collapse discussion |
| 5 | **DDPM** | Tiny U-Net, linear vs cosine noise schedule, sampling visualisation, comparison table with GANs |
| 6 | **XAI** | Grad-CAM (correct + misclassified), SHAP, custom LIME-style superpixel explainer, ELI5 permutation importance, deep analysis of 3 misclassifications |
| Bonus | **End-to-End** | Train a SMOTE-aware classifier + a tabular VAE to augment the minority class |

## How to run

1. Make sure the following Python packages are installed (all available via `pip`):
   ```
   numpy pandas matplotlib seaborn scikit-learn imbalanced-learn
   torch torchvision shap eli5 joblib
   ```
2. Place the World Bank CSV in the same folder as the notebook.
3. Launch Jupyter and open `HW4_402111389.ipynb`:
   ```
   jupyter notebook HW4_402111389.ipynb
   ```
4. Run all cells top-to-bottom — every random seed is fixed, so the results
   are reproducible.

## File layout

```
HW4_402111389/
├── HW4_402111389.ipynb        # the main notebook
├── API_FP.CPI.TOTL.ZG_DS2_en_csv_v2_287.csv   # World Bank data
├── data/                      # Fashion-MNIST and MNIST (auto-downloaded)
│   ├── FashionMNIST/
│   └── MNIST/
├── artifacts/                 # saved models and pipelines (created at runtime)
│   ├── final_pipeline.joblib  # end-to-end scikit-learn pipeline
│   ├── cnn_fmnist.pt          # CNN weights
│   ├── vae_beta*.pt           # β-VAE weights
│   ├── gan_generator.pt
│   ├── gan_discriminator.pt
│   └── ddpm_{linear,cosine}.pt
└── README.md                  # this file
```

## Key lessons

- *Pipelines* make ML reproducible and let us swap components easily.
- *Imbalance handling* is essential when classes are skewed; SMOTE and
  cost-sensitive learning are complementary tools.
- *Generative models* vary in stability: GANs can collapse, VAEs are
  blurry but consistent, DDPMs are stable and diverse but slow.
- *XAI* is a must for any model deployed in a critical setting.  Grad-CAM
  is great for vision models, SHAP and custom superpixel explainers are
  model-agnostic, and ELI5 provides a global view via permutation
  importance.

## License

Educational use only.
