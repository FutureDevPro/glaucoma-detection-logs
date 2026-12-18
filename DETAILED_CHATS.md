# GlaucomaEye — Detailed Chat & Work Logs

Chronological engineering log for `glaucoma-detection`, cross-linked with [Master Summary](./SUMMARY.md) and [Gemini Explanations](./GEMINI_EXPLANATIONS.md).
Covers all 48 Antigravity sessions from project setup (`2026-11-18`) through `2026-12-18`, verified against `ConversationService`, git history, `configs/`, `results/`, and `report/`.

---
## 2026-12-18 15:14: V2 Model Accuracy Audit and Improvement Plan
- **Master Summary:** [2026-12-18](./SUMMARY.md#2026-12-18)
- **Goal:** Identify all problems hurting the V2 model's prediction accuracy and provide concrete improvements to make predictions accurate and generalizable.
- **Actions Taken:**
  - Audited V2 configs (`configs/final_abc_tripartite_model.json`, `configs/disc_seg_option2.json`), CV & test/cross-eval results (`results/web_reports/`, `models/checkpoints/final_abc_tripartite_cv5_ensemble.json`, `results/cv_5fold/`), and V2 preprocessing audit (`results/preprocessing_pipeline_v2/summary_audit.csv`).
  - Audited training, localization, augmentation, and inference pipelines (`src/models/hybrid.py`, `src/models/disc_localizer.py`, `src/training/train.py`, `src/training/train_cv.py`, `src/datasets/transforms_v2.py`, `src/inference/predict.py`, `src/evaluation/metrics.py`, `src/web/app.py`, `tools/pipeline_preprocess_and_crop_v2.py`, `tools/unet_disc_segmentation/`).
  - Verified image resolution/radius distributions across `data/raw/` and `All Datasets/` (`G1020`, `LAG`, `ORIGA`, `RIM-ONE`).
- **Files Changed:** `dev-logs/SUMMARY.md`, `dev-logs/DETAILED_CHATS.md`
- **Decisions:** Prioritized fixes: (P0) multi-center training using `All Datasets/*/Training` and eliminating ACRIMA resolution/padding shortcuts, (P1) retraining SegFormer-B0 on full `seg_manifest.csv` with two-pass refinement, (P2) reducing 111.4M-param overfitting & restoring distinct global vs. local FOVs, and (P3) fixing inference interpolation (`INTER_AREA`/`INTER_CUBIC` vs `BILINEAR`), V1 enhancement leakage, threshold calibration, and Grad-CAM/biomarker scaling.
- **Gemini Explanations in this chat:**
  - [15:15 - V2 Model Accuracy Problems and Improvements](./GEMINI_EXPLANATIONS.md#2026-12-18-1515-v2-model-accuracy-problems-and-improvements)
  - [15:16 - Full V2 Architecture Deep Dive](./GEMINI_EXPLANATIONS.md#2026-12-18-1516-full-v2-architecture-deep-dive)

---
## 2026-12-18 15:08: Backfill One-Month Antigravity Chat History
- **Master Summary:** [2026-12-18](./SUMMARY.md#2026-12-18)
- **Goal:** Populate `dev-logs/DETAILED_CHATS.md` and `dev-logs/SUMMARY.md` with accurate descriptions of all past Antigravity chats over the last month (`2026-11-18` to `2026-12-18`).
- **Actions Taken:**
  - Queried `ConversationService/ListConversations` and retrieved all 48 conversations belonging to the `glaucoma-detection` project (`projectId: 096639dd-2ca0-4b5c-b243-6ef99e2a7568`).
  - Cross-referenced each conversation's timestamps and summary against repository git commits (`c4f6641`, `c4a59bc`, `a2bd87a`), `results/` run folders, `configs/`, `data/splits/`, `report/`, and `Web Interface pdfs/`.
  - Backfilled 46 historical session entries (`2026-11-18` through `2026-12-17`) alongside today's sessions in `DETAILED_CHATS.md` and `SUMMARY.md`.
- **Files Changed:** `dev-logs/SUMMARY.md`, `dev-logs/DETAILED_CHATS.md`
- **Decisions:** Organize logs newest-date-first with exact GitHub-compatible anchors (`## YYYY-MM-DD HH:MM: <Title>`) and preserve all existing `/explain-log` links.
- **Gemini Explanations in this chat:**
  - *(Linked under the `14:50` session entry for this same conversation)*

---
## 2026-12-18 14:50: Dev-Logs and Explain-Log Setup
- **Master Summary:** [2026-12-18](./SUMMARY.md#2026-12-18)
- **Goal:** Set up a global clean-Hinglish `/explain-log` skill, an automatic workspace logger rule, and a nested private `dev-logs/` git repository ready for GitHub Mobile.
- **Actions Taken:**
  - Ran `/grill-me` interview to finalize global skill placement, `.gitignore` isolation, nested `FutureDevPro/glaucoma-detection-logs` repo structure, and local auto-commit without auto-push.
  - Created global skill at `~/.gemini/config/skills/explain-log/SKILL.md` with clean Hinglish tone rules, step-by-step deep-dive structure, and 3-way Markdown cross-linking.
  - Created workspace rule at `.agents/rules/project-logger.md` (`trigger: always_on`) to auto-update `dev-logs/SUMMARY.md` and `dev-logs/DETAILED_CHATS.md` after substantive tasks.
  - Updated parent `.gitignore` to ignore `.agents/` and `dev-logs/`.
  - Initialized nested git repository in `dev-logs/` (`main` branch) with remote `origin` set to `https://github.com/FutureDevPro/glaucoma-detection-logs.git`.
- **Files Changed:** `.gitignore`, `.agents/rules/project-logger.md`, `~/.gemini/config/skills/explain-log/SKILL.md`, `dev-logs/SUMMARY.md`, `dev-logs/DETAILED_CHATS.md`, `dev-logs/GEMINI_EXPLANATIONS.md`
- **Decisions:** Keep `dev-logs/` isolated from `origin`/`contrib`; auto-commit locally inside `dev-logs/` and run `git push` only on explicit request.
- **Gemini Explanations in this chat:**
  - [15:00 - Dev-Logs and Explain-Log Setup Plan](./GEMINI_EXPLANATIONS.md#2026-12-18-1500-dev-logs-and-explain-log-setup-plan)

---
## 2026-12-17 22:11: Segmentation Commit and Web Reports Milestone
- **Master Summary:** [2026-12-17](./SUMMARY.md#2026-12-17)
- **Goal:** Consolidate V2 optic-disc segmentation, enhancement v2, 5-fold cross-validation, cross-dataset evaluation, and web dashboard upgrades into git commit `a2bd87a`.
- **Actions Taken:**
  - Committed 58 changed files (`22,729` insertions) in `a2bd87a` (`segmentation`).
  - Included `tools/unet_disc_segmentation/*_v2.py`, `configs/disc_seg_option2.json`, `configs/final_abc_tripartite_model.json`, `src/datasets/transforms_v2.py`, `src/utils/enhancement_v2.py`, `src/evaluation/evaluate_cross_datasets.py`, `data/splits/cv_5fold_v2/`, web UI updates (`src/web/`), and pytest tests (`tests/test_disc_seg_option2.py`, `tests/test_enhancement_and_transforms_v2.py`, `tests/test_web_app.py`).
  - Generated exported web reports under `results/web_reports/`.
- **Files Changed:** 58 tracked files in commit `a2bd87a`
- **Decisions:** Standardized V2 pipeline around SegFormer-B0 localization (`1.6R` global / `1.1R` local) and `PairTrainTransformV2` synced augmentations.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-10 18:39: Cross Evaluation Dashboard Implementation
- **Master Summary:** [2026-12-10](./SUMMARY.md#2026-12-10)
- **Goal:** Add a Cross Evaluation page to the web dashboard that evaluates external datasets (`G1020`, `LAG`, `ORIGA`, `RIM-ONE`) on the selected model and renders per-dataset confusion matrices and scatterplots.
- **Actions Taken:**
  - Aligned design requirements via `/grill-me` for evaluating unseen external test sets (`G1020`, `LAG`, `ORIGA`, `RIM-ONE`).
  - Built cross-dataset evaluation backend (`src/evaluation/evaluate_cross_datasets.py`) and integrated dashboard views/endpoints in `src/web/app.py`, `src/web/templates/index.html`, `src/web/static/app.js`, and `src/web/static/style.css`.
- **Files Changed:** `src/evaluation/evaluate_cross_datasets.py`, `src/web/app.py`, `src/web/templates/index.html`, `src/web/static/app.js`, `src/web/static/style.css`
- **Decisions:** Mirror the existing Image Information scatterplot + confusion matrix layout on the new Cross Evaluation dashboard tab.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-10 13:09: AUROC and Loss Graphs Analysis
- **Master Summary:** [2026-12-10](./SUMMARY.md#2026-12-10)
- **Goal:** Interpret training and validation AUROC and loss curves from the V2 model runs.
- **Actions Taken:**
  - Analyzed convergence, early-stopping behavior, and train-vs-val generalization gap across the plotted AUROC and loss curves.
- **Files Changed:** None (analysis session)
- **Decisions:** Confirmed checkpoint selection and overfitting indicators from the learning curves.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-10 12:08: V2 Architecture Detailed Description
- **Master Summary:** [2026-12-10](./SUMMARY.md#2026-12-10)
- **Goal:** Document the complete V2 GlaucomaEye architecture in detail.
- **Actions Taken:**
  - Explained the full V2 pipeline from raw fundus image preprocessing and SegFormer-B0 localization (`1.6R` global / `1.1R` local) through Tripartite ABC Cross-Attention fusion and XAI.
  - Compiled `report/v2_architecture_deep_dive.pdf`.
- **Files Changed:** `report/v2_architecture_deep_dive.pdf`
- **Decisions:** Preserved full V2 specification as a standalone PDF technical reference.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-10 12:06: Confusion Matrix Performance Comparison
- **Master Summary:** [2026-12-10](./SUMMARY.md#2026-12-10)
- **Goal:** Compare confusion matrix performance between the V2 model and the previous best V1 model.
- **Actions Taken:**
  - Evaluated TP/FP/TN/FN counts, sensitivity, specificity, and dataset-wise breakdown comparing V2 against V1 (`final_abc_tripartite_best.pt`).
- **Files Changed:** None (evaluation & comparison)
- **Decisions:** Quantified V2 improvements on false positives/negatives across ACRIMA and Drishti.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-09 18:14: Drishti Model Overfitting Analysis
- **Master Summary:** [2026-12-09](./SUMMARY.md#2026-12-09)
- **Goal:** Diagnose why `final_abc_tripartite_best.pt` showed overfitting / elevated FN and FP on Drishti-GS1 and fix training balance.
- **Actions Taken:**
  - Analyzed class and dataset imbalance between ACRIMA (564 dev) and Drishti (50 dev), plus aggressive augmentation/LR settings.
  - Updated `configs/final_abc_tripartite_model.json` with `balanced_sampler: true`, `drishti_target_ratio: 0.18`, `adamw` (`lr: 0.0003`, `backbone_lr: 0.00003`), `label_smoothing: 0.03`, `selection_metric: macro_dataset_auc`, `min_best_epoch: 10`, and `head_dropout: 0.5`.
  - Ran 5-fold smoke CV (`results/smoke_cv`) and full 5-fold CV V2 training (`results/cv_5fold`, `data/splits/cv_5fold_v2/`, logged in `results/experiments_index.csv` rows 92–111).
- **Files Changed:** `configs/final_abc_tripartite_model.json`, `data/splits/cv_5fold_v2/*`, `data/splits/manifest_abc_v2.csv`, `results/experiments_index.csv`
- **Decisions:** Use `macro_dataset_auc` for model selection and balanced Drishti sampling (`0.18` target ratio) instead of raw pooled accuracy/AUROC.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-09 12:14: Improving Confusion Matrix via Image Transformation
- **Master Summary:** [2026-12-09](./SUMMARY.md#2026-12-09)
- **Goal:** Redesign image transformations and enhancement preprocessing via `/grill-me` to improve confusion matrix metrics.
- **Actions Taken:**
  - Built `src/datasets/transforms_v2.py` (`PairTrainTransformV2` with synced horizontal flip, reflect affine, and mild color jitter) and `src/utils/enhancement_v2.py` (`tools/preprocess_enhancement_v2.py`, `tools/pipeline_preprocess_and_crop_v2.py`).
  - Inspected teacher/student SegFormer-B0 crops across `1.1R`, `1.2R`, `1.8R`, `3R` (`results/teacher_segformer_b0_drishti101`, `results/teacher_acrima_pseudo_labels`, `results/student_segformer_b0_*`, `results/inspection_v2`, `results/preprocessing_pipeline_v2`).
  - Added `tests/test_enhancement_and_transforms_v2.py` and `tests/test_disc_seg_option2.py`.
- **Files Changed:** `src/datasets/transforms_v2.py`, `src/utils/enhancement_v2.py`, `tools/preprocess_enhancement_v2.py`, `tools/pipeline_preprocess_and_crop_v2.py`, `tests/test_enhancement_and_transforms_v2.py`, `tests/test_disc_seg_option2.py`
- **Decisions:** Adopted `1.6R` global scale and `1.1R` local scale with synced dual-branch geometric transforms and gentler V2 enhancement.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-08 20:54: SegFormer B0 Crop Generation
- **Master Summary:** [2026-12-08](./SUMMARY.md#2026-12-08)
- **Goal:** Generate `1.5R` (and `2R`) optic-disc crops on 10 Drishti and 10 ACRIMA images using the trained `segformer_b0` model and save outputs under `results/`.
- **Actions Taken:**
  - Configured `configs/disc_seg_option2.json` (`segformer_b0` / `nvidia/mit-b0` at `512x512`, `seg_manifest.csv`).
  - Trained/verified Option 2 SegFormer-B0 (`results/option2_segformer_b0`) and generated sample crops in `results/segformer_b0_1.5R_crops` and `results/segformer_b0_2R_crops`.
- **Files Changed:** `configs/disc_seg_option2.json`, `data/splits/seg_manifest.csv`, `results/option2_segformer_b0/*`, `results/segformer_b0_1.5R_crops/*`, `results/segformer_b0_2R_crops/*`
- **Decisions:** Validate SegFormer-B0 crop centering visually before integrating into the V2 classification pipeline.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-08 19:30: Reviewing Image Preprocessing Enhancement Script
- **Master Summary:** [2026-12-08](./SUMMARY.md#2026-12-08)
- **Goal:** Audit `tools/preprocess_enhancement.py` to identify steps that degrade fine retinal details during training.
- **Actions Taken:**
  - Reviewed enhancement operations (CLAHE, sharpening, contrast adjustments) in `tools/preprocess_enhancement.py` and identified over-sharpening/artifact risks.
- **Files Changed:** None (code review; led to `enhancement_v2.py` on Dec 9)
- **Decisions:** Replace aggressive enhancement with gentler V2 preprocessing that preserves optic-cup/rim texture.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-01 21:08: Single Stage U-Net and SegFormer Plan
- **Master Summary:** [2026-12-01](./SUMMARY.md#2026-12-01)
- **Goal:** Plan and implement Option 2 — a single-stage, scale-invariant pretrained U-Net / SegFormer optic-disc segmentation pipeline (`tools/unet_disc_segmentation/*_v2.py`).
- **Actions Taken:**
  - Planned and built the V2 segmentation modules (`prepare_seg_manifest.py`, `dataset_v2.py`, `model_v2.py`, `loss_v2.py`, `train_v2.py`, `infer_v2.py`) across Dec 1–9.
  - Added multi-scale zoom augmentation (`1.8x–6.0x`), center jitter (`0.40`), and full-fundus mixing (`full_fundus_prob: 0.25`) so a single model generalizes across ACRIMA and Drishti scales.
- **Files Changed:** `tools/unet_disc_segmentation/prepare_seg_manifest.py`, `dataset_v2.py`, `model_v2.py`, `loss_v2.py`, `train_v2.py`, `infer_v2.py`
- **Decisions:** Replace brittle multi-step heuristic/teacher-student cropping with a unified SegFormer-B0 (`mit_b0`) segmentation localizer.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-01 20:41: Deep Learning Model Architecture Explanation
- **Master Summary:** [2026-12-01](./SUMMARY.md#2026-12-01)
- **Goal:** Understand the Option 2 Single-Stage Scale-Invariant Pretrained U-Net / SegFormer multi-dataset architecture.
- **Actions Taken:**
  - Broke down encoder-decoder design, pretrained backbone benefits (`mit-b0` / ImageNet), and scale-invariant training strategy across heterogeneous fundus FOVs.
- **Files Changed:** None (architecture explanation)
- **Decisions:** Selected `segformer_b0` (`nvidia/mit-b0`) as the Option 2 segmentation backbone.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-12-01 20:23: Fundus Image Center Detection
- **Master Summary:** [2026-12-01](./SUMMARY.md#2026-12-01)
- **Goal:** Evaluate classical computer vision techniques to detect the optic-disc center in fundus images (`2026-11-29 21:06` to `2026-12-01 20:23`).
- **Actions Taken:**
  - Investigated classical CV brightness/vessel-convergence/morphological disc localization methods and ran `tools/inspect_classical_disc.py` (`results/classical_cv_disc_inspection`).
- **Files Changed:** `tools/inspect_classical_disc.py`, `results/classical_cv_disc_inspection/*`
- **Decisions:** Classical CV alone struggled on varying illumination/FOVs, motivating the learned Option 2 SegFormer-B0 localizer.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-29 20:29: Diagnostic Dashboard Multi-Scale Heuristic Cropping Issue
- **Master Summary:** [2026-11-29](./SUMMARY.md#2026-11-29)
- **Goal:** Fix the Diagnostic Dashboard showing `"Heuristic Tool: Waiting..."` on Multi-Scale Heuristic Cropping & Combined Score, and finalize the web upgrade commit (`c4a59bc`).
- **Actions Taken:**
  - Debugged frontend/API status polling and payload wiring in `src/web/static/app.js` and `src/web/app.py`.
  - Committed `c4a59bc` (`web upgrade`), adding `Gradcam.png`, `data/splits/cv_5fold/`, and upgraded dashboard views.
- **Files Changed:** `src/web/app.py`, `src/web/static/app.js`, commit `c4a59bc`
- **Decisions:** Ensured heuristic multi-scale status updates resolve cleanly during live dashboard inference.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-29 19:36: U-Net Student Model Web Page Updates
- **Master Summary:** [2026-11-29](./SUMMARY.md#2026-11-29)
- **Goal:** Verify whether switching prediction to the U-Net Student model updates all metrics, Grad-CAM, and biomarker panels on the web UI.
- **Actions Taken:**
  - Traced `src/web/app.py` and `src/web/static/app.js` rendering pipelines to confirm which panels update dynamically per model selection.
- **Files Changed:** None (verification)
- **Decisions:** Confirmed downstream XAI panels re-render per selected model/localizer output.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-29 18:18: Multi-Scale Image Cropping Prediction
- **Master Summary:** [2026-11-29](./SUMMARY.md#2026-11-29)
- **Goal:** Add multi-scale prediction combining Global, `4R`, and `2R` heuristic crops into a combined prediction score.
- **Actions Taken:**
  - Planned and integrated multi-scale heuristic cropping (`results/heuristic_4r_crop`, `results/heuristic_5r_crop`) and combined score aggregation in inference/web flow.
  - Logged baseline tripartite hybrid run (`final_abc_tripartite_hybrid_20261129-203343`, Val AUROC `0.996226`) in `results/baseline/`.
- **Files Changed:** `src/inference/predict.py`, `src/web/app.py`, `results/heuristic_4r_crop/*`, `results/heuristic_5r_crop/*`
- **Decisions:** Combine Global + multi-scale heuristic crops to reduce sensitivity to single-scale localization drift.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-27 19:51: Evaluating Heuristic Cropping Idea
- **Master Summary:** [2026-11-27](./SUMMARY.md#2026-11-27)
- **Goal:** Evaluate an alternative heuristic optic-disc cropping idea for robustness and accuracy.
- **Actions Taken:**
  - Reviewed pros, edge cases (bright exudates/border artifacts), and padding requirements of the proposed heuristic logic.
- **Files Changed:** None (design review)
- **Decisions:** Flagged edge-padding and false-bright-region risks before implementation.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-27 19:06: Match Dashboard Background in XAI Pipeline Image
- **Master Summary:** [2026-11-27](./SUMMARY.md#2026-11-27)
- **Goal:** Restyle `report/xai_architecture_pipeline.png` background to match the web dashboard's visual theme.
- **Actions Taken:**
  - Updated diagram styling (`tools/generate_xai_diagram.py`) and regenerated `report/xai_architecture_pipeline.png`.
- **Files Changed:** `tools/generate_xai_diagram.py`, `report/xai_architecture_pipeline.png`
- **Decisions:** Unified diagram palette with the dark UI theme used on the dashboard.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-27 13:22: Image Cropping for Biomarkers
- **Master Summary:** [2026-11-27](./SUMMARY.md#2026-11-27)
- **Goal:** Determine whether Panel 4 (Biomarkers: vCDR, hCDR, ISNT) requires cropped optic-disc images or can use global fundus images.
- **Actions Taken:**
  - Analyzed `src/explainability/biomarkers.py` segmentation & rim-measurement resolution sensitivity.
- **Files Changed:** None (technical Q&A)
- **Decisions:** Keep disc cropping for Biomarkers so cup/disc pixel resolution is high enough for accurate vCDR and ISNT quadrant ratios.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-27 12:34: Fundus Image Preprocessing Pipeline Steps
- **Master Summary:** [2026-11-27](./SUMMARY.md#2026-11-27)
- **Goal:** Summarize the exact sequence of preprocessing operations inside `tools/preprocess_enhancement.py`.
- **Actions Taken:**
  - Documented the ordered enhancement steps and inspected sample output (`results/enhanced_inspection_003`).
- **Files Changed:** `results/enhanced_inspection_003/*`
- **Decisions:** Baseline reference for later V2 enhancement revisions.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-27 12:02: Dashboard Model Selection and Grad-CAM Integration
- **Master Summary:** [2026-11-27](./SUMMARY.md#2026-11-27)
- **Goal:** Plan and integrate dashboard model selector, Grad-CAM updates, and UI documentation snapshots (`Web Interface pdfs/`).
- **Actions Taken:**
  - Added/updated web dashboard model selection controls and Grad-CAM integration across `src/web/`.
  - Exported reference PDFs of the UI pages: `Web Interface pdfs/Dashboard.pdf`, `Model Information.pdf`, `GradCAM.pdf`, `Model Architecture.pdf`.
- **Files Changed:** `src/web/*`, `Web Interface pdfs/*.pdf`
- **Decisions:** Allow interactive switching between checkpoints and inspect Grad-CAM directly in the UI.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-27 11:39: Improving Model Performance with Softmap Masks
- **Master Summary:** [2026-11-27](./SUMMARY.md#2026-11-27)
- **Goal:** Check how Drishti `/data/raw/softmap` masks and `/data/raw/training_validation_center` coordinates can improve Drishti classification accuracy.
- **Actions Taken:**
  - Evaluated using ground-truth softmap/center metadata for localization supervision vs inference-time leakage constraints.
- **Files Changed:** None (strategy analysis)
- **Decisions:** Restrict ground-truth centers/softmaps to training/localization supervision so test inference remains fully automated.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-27 10:45: Web Dashboard Threshold Selection Feature
- **Master Summary:** [2026-11-27](./SUMMARY.md#2026-11-27)
- **Goal:** Add an interactive classification threshold control to the web dashboard.
- **Actions Taken:**
  - Planned and wired configurable probability threshold selection into the Flask API and frontend controls (`src/web/`).
- **Files Changed:** `src/web/app.py`, `src/web/templates/index.html`, `src/web/static/app.js`
- **Decisions:** Support custom operating-point thresholds alongside the default threshold.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-26 12:42: Merge and Split Dataset
- **Master Summary:** [2026-11-26](./SUMMARY.md#2026-11-26)
- **Goal:** Merge train and validation pools and re-split properly (including 5-fold CV) to improve metrics and generalization.
- **Actions Taken:**
  - Rebuilt `data/splits/manifest.csv`, `data/splits/split_audit_90_10.json`, `data/splits/disc_localizations.json`, and `data/splits/cv_5fold/`.
  - Executed 5-fold CV runs on RTX 3050 GPU (logged in `results/experiments_index.csv` rows 81–90, Val AUROC up to `0.9995`).
- **Files Changed:** `data/splits/manifest.csv`, `data/splits/split_audit_90_10.json`, `data/splits/disc_localizations.json`, `data/splits/cv_5fold/*`, `results/experiments_index.csv`
- **Decisions:** Keep the Gate 5 quarantined test set (`192` images) locked while rotating validation across 5 folds on the authorized pool (`614` images).
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-26 12:33: Glaucoma Model Training Results Comparison
- **Master Summary:** [2026-11-26](./SUMMARY.md#2026-11-26)
- **Goal:** Explain performance differences observed between two training runs.
- **Actions Taken:**
  - Compared split sizes, seed variance, and hyperparameter/localization differences across the two runs.
- **Files Changed:** None (analysis)
- **Decisions:** Identified split/localization consistency as the driver of variance, leading directly to the dataset merge/re-split session.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-26 11:46: Apply Grad-CAM on Test Images
- **Master Summary:** [2026-11-26](./SUMMARY.md#2026-11-26)
- **Goal:** Run Grad-CAM across all enhanced native-resolution test images from ACRIMA and Drishti and save outputs to `results/`.
- **Actions Taken:**
  - Generated batch Grad-CAM visualizations saved under `results/gradcam_global_224/` (and `Gradcam.png`).
- **Files Changed:** `results/gradcam_global_224/*`
- **Decisions:** Visually audited model saliency across unseen test cases.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-26 11:32: Optimal Model Threshold Value
- **Master Summary:** [2026-11-26](./SUMMARY.md#2026-11-26)
- **Goal:** Find the optimal probability decision threshold for the newly trained checkpoint.
- **Actions Taken:**
  - Evaluated ROC/Youden's J / F1-maximizing thresholds on validation predictions.
- **Files Changed:** None (threshold analysis)
- **Decisions:** Established optimal operating threshold for downstream evaluation and dashboard defaults.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-25 22:57: Best Epoch Selection Criteria
- **Master Summary:** [2026-11-25](./SUMMARY.md#2026-11-25)
- **Goal:** Clarify what criterion `src/training/train.py` uses in terminal logs to mark an epoch as `best`.
- **Actions Taken:**
  - Inspected `train.py` checkpoint saving logic (validation AUROC / loss criteria and tie-breaking).
- **Files Changed:** None (code explanation)
- **Decisions:** Verified validation metric tracking during training loops.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-25 19:43: Heuristic Disc Finder Architecture Plan
- **Master Summary:** [2026-11-25](./SUMMARY.md#2026-11-25)
- **Goal:** Replace U-Net with `HeuristicDiscFinder` at `5.0R` scale for ACRIMA and validate padding/fallback behavior.
- **Actions Taken:**
  - Planned and tested `5.0R` heuristic disc cropping (`tools/inspect_acrima_heuristic_5r.py`, `results/acrima_validation_heuristic_scale4`, `results/acrima_validation_heuristic_scale5`, `results/acrima_heuristic_5r_fallback`, `results/acrima_heuristic_5r_padded`).
  - Updated `Gradcam.png` and preprocessing runner `scripts/run_preprocessing_pipeline.bat`.
- **Files Changed:** `tools/inspect_acrima_heuristic_5r.py`, `scripts/run_preprocessing_pipeline.bat`, `results/acrima_*_5r_*/*`
- **Decisions:** Used `5.0R` scale with fallback padding to avoid cropping off peripapillary context on ACRIMA.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-24 19:45: Explainable AI Rules and Technologies
- **Master Summary:** [2026-11-24](./SUMMARY.md#2026-11-24)
- **Goal:** Summarize all XAI rules and technologies used in GlaucomaEye in brief tabular form and update the PDF specification.
- **Actions Taken:**
  - Compiled concise comparison tables covering Grad-CAM, quadrant attention density, vCDR/hCDR, and anatomical ISNT rule compliance.
  - Updated `report/explainable_ai_architecture.pdf` and ran `results/heuristic_disc_inspection` / `results/acrima_heuristic_crops_scale4`.
- **Files Changed:** `report/explainable_ai_architecture.pdf`, `results/heuristic_disc_inspection/*`
- **Decisions:** Standardized clinical + neural XAI reporting vocabulary for the paper/report.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-23 20:13: Gitignore for Small Files
- **Master Summary:** [2026-11-23](./SUMMARY.md#2026-11-23)
- **Goal:** Create a `.gitignore` so only lightweight code, configs, tests, and split manifests are pushed to GitHub (`< 2 MB`).
- **Actions Taken:**
  - Authored `.gitignore` excluding raw/processed datasets, multi-GB `.pt`/`.pth` checkpoints, caches, and logs while keeping `data/splits/` tracked.
  - Created initial git commit `c4f6641` (`Initial commit: clean codebase with lightweight tracking`).
- **Files Changed:** `.gitignore`, initial commit `c4f6641`
- **Decisions:** Keep large weights and image datasets out of git while tracking split CSVs and configs.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-23 19:38: Monthly Activity Summary Datewise
- **Master Summary:** [2026-11-23](./SUMMARY.md#2026-11-23)
- **Goal:** Summarize one month of research and engineering work in a date-wise timeline.
- **Actions Taken:**
  - Reviewed `results/experiments_index.csv` (September–November experiments) and workspace history to produce a date-wise progress overview.
- **Files Changed:** None (summary report)
- **Decisions:** Captured earlier Mac/MPS baseline & ablation milestones (`2026-09-21` to `2026-11-03`) alongside Windows RTX 3050 integration.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-23 17:43: Image Preprocessing and Model Pipeline
- **Master Summary:** [2026-11-23](./SUMMARY.md#2026-11-23)
- **Goal:** Build an end-to-end preprocessing, dual-scale cropping, and training pipeline starting from `data/raw/` ACRIMA and Drishti train/val folders.
- **Actions Taken:**
  - Created `tools/pipeline_preprocess_and_crop.py` and Windows batch runners (`scripts/run_preprocessing_pipeline.bat`, `run_acrima_acceptance_inspection.bat`, `run_drishti_dual_scale_inspection.bat`, `run_enhancement_inspection.bat`, `run_method_a_inspection.bat`, `run_method_b_inspection.bat`).
  - Generated inspection galleries (`results/acrima_acceptance_inspection`, `results/drishti_dual_scale_inspection`, `results/preprocessing_pipeline`).
- **Files Changed:** `tools/pipeline_preprocess_and_crop.py`, `scripts/*.bat`, `results/preprocessing_pipeline/*`
- **Decisions:** Paired Drishti Teacher U-Net (`2R`/`1R`) with ACRIMA student acceptance auditing and fallback heuristics.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-23 12:58: Terminal Command for Image Access
- **Master Summary:** [2026-11-23](./SUMMARY.md#2026-11-23)
- **Goal:** Get terminal commands to inspect `drishtiGS_072.png` at `1R` and `2R` scales instead of only `1.5R`.
- **Actions Taken:**
  - Provided CLI commands and inspected `1R`/`2R` outputs (`results/unet_disc_inspection_1R`, `results/unet_disc_inspection_2R`, `results/enhanced_inspection_73`, `results/unet_073*`).
- **Files Changed:** `results/unet_disc_inspection_1R/*`, `results/unet_disc_inspection_2R/*`, `results/unet_073*/*`
- **Decisions:** Compare `1R` vs `2R` disc context and enhanced vs unenhanced U-Net segmentation quality.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-23 12:19: Directory Structure Explanation
- **Master Summary:** [2026-11-23](./SUMMARY.md#2026-11-23)
- **Goal:** Explain every file and folder in the `glaucoma-detection` directory.
- **Actions Taken:**
  - Mapped out `configs/`, `data/`, `models/`, `report/`, `results/`, `scripts/`, `src/`, `tests/`, and `tools/` roles.
- **Files Changed:** None (documentation Q&A)
- **Decisions:** Served as the basis for the directory navigation section in `README.md`.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-20 19:15: Explainable AI Architecture Details
- **Master Summary:** [2026-11-20](./SUMMARY.md#2026-11-20)
- **Goal:** Document the Explainable AI (XAI) component of GlaucomaEye in detailed PDF and HTML formats.
- **Actions Taken:**
  - Built and exported `report/explainable_ai_architecture.html` (via `tools/build_html_report.py` / `tools/build_pdf_report.py`).
- **Files Changed:** `report/explainable_ai_architecture.html`
- **Decisions:** Keep an interactive standalone HTML specification alongside PDF reports.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-20 18:22: Retinal Image Sharpening Techniques
- **Master Summary:** [2026-11-20](./SUMMARY.md#2026-11-20)
- **Goal:** Identify image sharpening and contrast techniques so retinal veins, optic cup, and optic disc are sharper for Transformers and U-Net models.
- **Actions Taken:**
  - Evaluated CLAHE, unsharp masking, and vessel/disc enhancement filters (`tools/preprocess_enhancement.py`, `results/enhanced_inspection`).
- **Files Changed:** `tools/preprocess_enhancement.py`, `results/enhanced_inspection/*`
- **Decisions:** Integrated contrast enhancement inspection into preprocessing tools (later refined in V2 on Dec 8–9).
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-20 10:47: Optic Disc Detection and Cropping
- **Master Summary:** [2026-11-20](./SUMMARY.md#2026-11-20)
- **Goal:** Explore and benchmark methods to automatically detect and crop the optic disc from fundus images.
- **Actions Taken:**
  - Built/ran Method A (U-Net segmentation under `tools/unet_disc_segmentation/`), Method B (YOLOv8 disc detector under `tools/yolo_disc_detector/`), and heuristic cropping (`results/yolo_disc_inspection*`, `results/unet_disc_inspection*`, `results/test_acrima_unet`, `results/acrima_heuristic_crops`, `results/acrima_strategy2_inspection`).
- **Files Changed:** `tools/unet_disc_segmentation/*`, `tools/yolo_disc_detector/*`, `results/*_inspection/*`
- **Decisions:** Compared YOLO bounding boxes vs U-Net masks vs heuristic localization across Drishti and ACRIMA.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-20 10:44: Modify Web Dashboard Workflow
- **Master Summary:** [2026-11-20](./SUMMARY.md#2026-11-20)
- **Goal:** Test modifying the web dashboard inference workflow to use Global Retinal Fundus images instead of the `1.5R` Local Optic-Disc Crop.
- **Actions Taken:**
  - Evaluated dashboard inference inputs and crop-handling flow in `src/web/app.py` and `src/inference/predict.py`.
- **Files Changed:** `src/web/app.py`
- **Decisions:** Explored global-only inference behavior while retaining dual-branch compatibility.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-19 20:44: API Endpoints and Functionalities
- **Master Summary:** [2026-11-19](./SUMMARY.md#2026-11-19)
- **Goal:** Document all Flask API endpoints and their functionalities, and generate an architecture PDF.
- **Actions Taken:**
  - Cataloged all web API routes in `src/web/app.py` and generated `report/previous_architecture_report.pdf`.
- **Files Changed:** `report/previous_architecture_report.pdf`
- **Decisions:** Archived baseline architecture PDF prior to later web/XAI upgrades.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-19 20:41: Directory Endpoints and Functionalities
- **Master Summary:** [2026-11-19](./SUMMARY.md#2026-11-19)
- **Goal:** List all runnable endpoints and scripts in the current project directory with their functionalities.
- **Actions Taken:**
  - Mapped CLI entry points (`launch_app.py`, `src/inference/predict.py`, `src/evaluation/evaluate_final_model.py`, `src/training/train.py`).
- **Files Changed:** None (codebase survey)
- **Decisions:** Provided a quick-reference command inventory.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-19 19:52: Local XAI Web Application
- **Master Summary:** [2026-11-19](./SUMMARY.md#2026-11-19)
- **Goal:** Build a local browser-based XAI web application allowing image uploads and rendering a 4-panel visualization + comprehensive XAI report.
- **Actions Taken:**
  - Implemented Flask app (`src/web/app.py`, `src/web/visual_utils.py`, `src/web/templates/index.html`, `src/web/static/app.js`, `src/web/static/style.css`) and launcher (`launch_app.py`).
  - Trained/verified RTX 3050 GPU checkpoint (`final_abc_cross_attention_20261119-210946.pt`, Val AUROC `0.993386`).
- **Files Changed:** `src/web/*`, `launch_app.py`
- **Decisions:** Built 4-panel diagnostic figure (Global Fundus, Local Crop, Grad-CAM, ISNT Biomarker Contours) with downloadable reports.
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-18 13:10: Project Overview and Workflow Explanation
- **Master Summary:** [2026-11-18](./SUMMARY.md#2026-11-18)
- **Goal:** Understand the full GlaucomaEye project overview, workflow, and all endpoints.
- **Actions Taken:**
  - Walked through data pipeline, Tripartite ABC Hybrid model (`src/models/hybrid.py`, `fusion.py`), training, evaluation, and XAI endpoints.
- **Files Changed:** None (onboarding Q&A)
- **Decisions:** Established baseline understanding after porting the codebase from Mac MPS (`glaucoma-research`) to Windows CUDA (`glaucoma-detection`).
- **Gemini Explanations in this chat:**
  - *(None)*

---
## 2026-11-18 12:45: Glaucoma Explainable AI Integration
- **Master Summary:** [2026-11-18](./SUMMARY.md#2026-11-18)
- **Goal:** Initial inspection of model backbones (`src/models/backbones.py:L60-115`) and `configs/final_model.json` for XAI integration.
- **Actions Taken:**
  - Analyzed ResNet-18 and ViT-B/16 feature extraction layers in `src/models/backbones.py` for Grad-CAM and fusion compatibility.
- **Files Changed:** None (code analysis)
- **Decisions:** Confirmed ResNet-18 target layers for multi-branch Grad-CAM attribution.
- **Gemini Explanations in this chat:**
  - *(None)*
