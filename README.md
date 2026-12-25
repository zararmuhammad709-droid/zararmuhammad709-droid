# Muhammad Zarar

**Computer vision researcher in training · Machine Learning Intern · BS Artificial Intelligence**

I study what happens when a model is confidently wrong — and how to make it notice.

- 🎓 BS Artificial Intelligence, COMSATS University Islamabad (2024–2028)
- 💼 Machine Learning Intern at ITSimplera Solutions (since November 2026)
- 🔭 Researching long-term occlusion recovery for efficient visual tracking, supervised by Dr Usman Yaseen
- 📍 Islamabad, Pakistan
- 🔗 [LinkedIn](https://www.linkedin.com/in/muhammad-zarar-ai)

---

## Research focus

**Long-term occlusion recovery in Siamese visual tracking.**

Extending SiamABC (WACV 2025) so a tracker can detect that it has lost its target, search for it again, and verify the recovery instead of drifting silently. A key finding so far: the tracker's classification score saturates near **0.997 even when the target is fully occluded**, so confidence alone cannot be trusted as a lost-target signal. Six recovery variants evaluated on LaSOT so far; the latest beats its same-run baseline (**mean IoU 0.598 vs 0.573**). Manuscript in preparation.

## Featured work

| Project | What it does | Result |
|---|---|---|
| [RetinaScan AI](https://github.com/zararmuhammad709-droid/retinascan-ai) | End-to-end diabetic retinopathy screening: EfficientNet-B0 grading (0–4), image-quality gate and Grad-CAM explanations, served by FastAPI to a Flutter app | **85.1% held-out accuracy, QWK 0.9096** on APTOS 2019 (n = 550); referral sensitivity 96.4%, specificity 90.8% |
| [PixSearch — Visual Search Engine](https://github.com/zararmuhammad709-droid/pixsearch) ([live demo](https://pixsearch-zarar.streamlit.app)) | Content-based image retrieval comparing hand-crafted classical features (colour, shape, texture) against EfficientNet-B0 embeddings, searched by cosine similarity | **Deep Precision@1 97.7%, mAP 0.904** vs classical mAP 0.499, leave-one-out on Corel-1K (1,000 images) |
| [Credit Card Customer Segmentation](https://github.com/zararmuhammad709-droid/credit-card-customer-segmentation) | Unsupervised segmentation of 8,950 card holders with K-Means and hierarchical clustering | 4 actionable customer segments with business recommendations |
| [AgriPak — Low-Yield Risk Prediction](https://github.com/zararmuhammad709-droid/agripak-low-yield-risk) | Early identification of low-yield crop risk from 50,000 agricultural records | 91.87% baseline accuracy |
| [Steel Energy PCA Dashboard](https://github.com/zararmuhammad709-droid/steel-energy-pca-dashboard) | Dimensionality reduction and exploration of industrial energy-consumption data | PCA structure visualised in an interactive dashboard |

**Also built:** CampusMart, a multi-vendor campus marketplace with atomic stock reservation verified under concurrent load.

## Toolbox

**Languages:** Python · C++ · SQL · JavaScript/TypeScript
**ML & vision:** PyTorch · Scikit-learn · OpenCV · Pandas · NumPy · Matplotlib · Seaborn
**Systems:** Linux · Git & GitHub · FastAPI · Streamlit · Node.js · PostgreSQL · Flutter

## How I work

- Numbers before claims: every project reports the metric, the baseline, and the failure cases.
- A small improvement I can defend beats a large one I cannot.
- Negative results are results — four of my six tracking variants scored below baseline, and each one narrowed the design space.

---

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/muhammad-zarar-ai) or at zararmuhammad709@gmail.com

