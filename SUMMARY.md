# GlaucomaEye — Master Dev Summary

Quick mobile-friendly index of project progress, detailed chat logs, and Hinglish deep-dive explanations across the full `glaucoma-detection` timeline (`2026-11-18` to `2026-12-18`).

---

## 2026-12-18
- **15:14** — [V2 Model Accuracy Audit and Improvement Plan](./DETAILED_CHATS.md#2026-12-18-1514-v2-model-accuracy-audit-and-improvement-plan): Diagnosed V2 accuracy bottlenecks (cross-dataset collapse, ACRIMA resolution/padding shortcut, Drishti-only SegFormer-B0 localizer, 111.4M-param overfitting, and inference mismatches) with prioritized fixes. | [Gemini: V2 Model Accuracy Problems and Improvements](./GEMINI_EXPLANATIONS.md#2026-12-18-1515-v2-model-accuracy-problems-and-improvements) | [Gemini: Full V2 Architecture Deep Dive](./GEMINI_EXPLANATIONS.md#2026-12-18-1516-full-v2-architecture-deep-dive)
- **15:08** — [Backfill One-Month Antigravity Chat History](./DETAILED_CHATS.md#2026-12-18-1508-backfill-one-month-antigravity-chat-history): Recovered all 48 Antigravity conversations (`2026-11-18` to `2026-12-18`) and cross-referenced git commits, `results/`, `configs/`, and `report/` artifacts into `DETAILED_CHATS.md` and `SUMMARY.md`.
- **14:50** — [Dev-Logs and Explain-Log Setup](./DETAILED_CHATS.md#2026-12-18-1450-dev-logs-and-explain-log-setup): Configured global `/explain-log` skill, workspace `project-logger.md` rule, `.gitignore`, and nested `dev-logs/` repository pointing to `FutureDevPro/glaucoma-detection-logs`. | [Gemini: Dev-Logs Setup Plan](./GEMINI_EXPLANATIONS.md#2026-12-18-1500-dev-logs-and-explain-log-setup-plan)

## 2026-12-17
- **22:11** — [Segmentation Commit and Web Reports Milestone](./DETAILED_CHATS.md#2026-12-17-2211-segmentation-commit-and-web-reports-milestone): Committed V2 U-Net/SegFormer segmentation, transforms/enhancement v2, 5-fold CV manifests, cross-dataset evaluation, and web dashboard updates (`a2bd87a`).

## 2026-12-10
- **18:39** — [Cross Evaluation Dashboard Implementation](./DETAILED_CHATS.md#2026-12-10-1839-cross-evaluation-dashboard-implementation): Designed and built cross-dataset evaluation (`G1020`, `LAG`, `ORIGA`, `RIM-ONE`) with confusion matrices and scatterplots on the web dashboard.
- **13:09** — [AUROC and Loss Graphs Analysis](./DETAILED_CHATS.md#2026-12-10-1309-auroc-and-loss-graphs-analysis): Interpreted training/validation AUROC and loss curves from V2 runs.
- **12:08** — [V2 Architecture Detailed Description](./DETAILED_CHATS.md#2026-12-10-1208-v2-architecture-detailed-description): Documented V2 architecture pipeline in detail and generated `report/v2_architecture_deep_dive.pdf`.
- **12:06** — [Confusion Matrix Performance Comparison](./DETAILED_CHATS.md#2026-12-10-1206-confusion-matrix-performance-comparison): Compared confusion matrix metrics between V2 and V1 best models.

## 2026-12-09
- **18:14** — [Drishti Model Overfitting Analysis](./DETAILED_CHATS.md#2026-12-09-1814-drishti-model-overfitting-analysis): Investigated Drishti FN/FP overfitting and tuned `final_abc_tripartite_model.json` (`macro_dataset_auc`, `drishti_target_ratio`, 5-fold CV V2).
- **12:14** — [Improving Confusion Matrix via Image Transformation](./DETAILED_CHATS.md#2026-12-09-1214-improving-confusion-matrix-via-image-transformation): Upgraded to `transforms_v2.py` and `enhancement_v2.py`, and evaluated teacher/student SegFormer-B0 crops across `1.1R`–`3R`.

## 2026-12-08
- **20:54** — [SegFormer B0 Crop Generation](./DETAILED_CHATS.md#2026-12-08-2054-segformer-b0-crop-generation): Configured `disc_seg_option2.json` (`segformer_b0`) and generated 1.5R/2R optic-disc crops on Drishti and ACRIMA.
- **19:30** — [Reviewing Image Preprocessing Enhancement Script](./DETAILED_CHATS.md#2026-12-08-1930-reviewing-image-preprocessing-enhancement-script): Audited `tools/preprocess_enhancement.py` to stop detail-damaging enhancement steps during training.

## 2026-12-01
- **21:08** — [Single Stage U-Net and SegFormer Plan](./DETAILED_CHATS.md#2026-12-01-2108-single-stage-u-net-and-segformer-plan): Planned and built the V2 single-stage scale-invariant segmentation and preprocessing pipeline.
- **20:41** — [Deep Learning Model Architecture Explanation](./DETAILED_CHATS.md#2026-12-01-2041-deep-learning-model-architecture-explanation): Explored Option 2 scale-invariant pretrained U-Net / SegFormer multi-dataset architecture.
- **20:23** — [Fundus Image Center Detection](./DETAILED_CHATS.md#2026-12-01-2023-fundus-image-center-detection): Evaluated classical CV optic-disc center detection methods (`tools/inspect_classical_disc.py`).

## 2026-11-29
- **20:29** — [Diagnostic Dashboard Multi-Scale Heuristic Cropping Issue](./DETAILED_CHATS.md#2026-11-29-2029-diagnostic-dashboard-multi-scale-heuristic-cropping-issue): Fixed stuck "Heuristic Tool: Waiting..." status on the diagnostic dashboard and committed `web upgrade` (`c4a59bc`).
- **19:36** — [U-Net Student Model Web Page Updates](./DETAILED_CHATS.md#2026-11-29-1936-u-net-student-model-web-page-updates): Verified how web UI reports and visuals update when switching predictions to the U-Net Student model.
- **18:18** — [Multi-Scale Image Cropping Prediction](./DETAILED_CHATS.md#2026-11-29-1818-multi-scale-image-cropping-prediction): Added multi-scale heuristic prediction combining Global, 4R, and 2R scores (`heuristic_4r_crop`, `heuristic_5r_crop`).

## 2026-11-27
- **19:51** — [Evaluating Heuristic Cropping Idea](./DETAILED_CHATS.md#2026-11-27-1951-evaluating-heuristic-cropping-idea): Reviewed alternative heuristic cropping strategy trade-offs.
- **19:06** — [Match Dashboard Background in XAI Pipeline Image](./DETAILED_CHATS.md#2026-11-27-1906-match-dashboard-background-in-xai-pipeline-image): Styled `report/xai_architecture_pipeline.png` background to match the dark web dashboard theme.
- **13:22** — [Image Cropping for Biomarkers](./DETAILED_CHATS.md#2026-11-27-1322-image-cropping-for-biomarkers): Analyzed disc-crop vs global fundus inputs for vCDR and ISNT biomarker extraction.
- **12:34** — [Fundus Image Preprocessing Pipeline Steps](./DETAILED_CHATS.md#2026-11-27-1234-fundus-image-preprocessing-pipeline-steps): Documented the sequential enhancement operations inside `preprocess_enhancement.py`.
- **12:02** — [Dashboard Model Selection and Grad-CAM Integration](./DETAILED_CHATS.md#2026-11-27-1202-dashboard-model-selection-and-grad-cam-integration): Planned dashboard model switching, Grad-CAM updates, and exported `Web Interface pdfs/`.
- **11:39** — [Improving Model Performance with Softmap Masks](./DETAILED_CHATS.md#2026-11-27-1139-improving-model-performance-with-softmap-masks): Investigated leveraging Drishti softmap masks and center coordinates to reduce Drishti errors.
- **10:45** — [Web Dashboard Threshold Selection Feature](./DETAILED_CHATS.md#2026-11-27-1045-web-dashboard-threshold-selection-feature): Added interactive decision-threshold selection to the web dashboard.

## 2026-11-26
- **12:42** — [Merge and Split Dataset](./DETAILED_CHATS.md#2026-11-26-1242-merge-and-split-dataset): Rebuilt unified `manifest.csv`, `split_audit_90_10.json`, `disc_localizations.json`, and 5-fold CV splits (`cv_5fold`).
- **12:33** — [Glaucoma Model Training Results Comparison](./DETAILED_CHATS.md#2026-11-26-1233-glaucoma-model-training-results-comparison): Compared training metrics between two experiment runs.
- **11:46** — [Apply Grad-CAM on Test Images](./DETAILED_CHATS.md#2026-11-26-1146-apply-grad-cam-on-test-images): Ran Grad-CAM across enhanced native-resolution ACRIMA and Drishti test images (`gradcam_global_224`).
- **11:32** — [Optimal Model Threshold Value](./DETAILED_CHATS.md#2026-11-26-1132-optimal-model-threshold-value): Determined optimal classification threshold for the trained model.

## 2026-11-25
- **22:57** — [Best Epoch Selection Criteria](./DETAILED_CHATS.md#2026-11-25-2257-best-epoch-selection-criteria): Explained checkpoint selection metrics logged during training.
- **19:43** — [Heuristic Disc Finder Architecture Plan](./DETAILED_CHATS.md#2026-11-25-1943-heuristic-disc-finder-architecture-plan): Evaluated Heuristic Disc Finder at `5.0R` scale with fallback and padding audits (`acrima_heuristic_5r_*`).

## 2026-11-24
- **19:45** — [Explainable AI Rules and Technologies](./DETAILED_CHATS.md#2026-11-24-1945-explainable-ai-rules-and-technologies): Summarized XAI rules/technologies in tabular form and updated `report/explainable_ai_architecture.pdf`.

## 2026-11-23
- **20:13** — [Gitignore for Small Files](./DETAILED_CHATS.md#2026-11-23-2013-gitignore-for-small-files): Created lightweight `.gitignore` excluding multi-GB weights/datasets and pushed initial commit `c4f6641`.
- **19:38** — [Monthly Activity Summary Datewise](./DETAILED_CHATS.md#2026-11-23-1938-monthly-activity-summary-datewise): Generated a date-wise summary of prior month research work.
- **17:43** — [Image Preprocessing and Model Pipeline](./DETAILED_CHATS.md#2026-11-23-1743-image-preprocessing-and-model-pipeline): Built full preprocessing, dual-scale Drishti/ACRIMA cropping, and inspection runners (`preprocessing_pipeline`).
- **12:58** — [Terminal Command for Image Access](./DETAILED_CHATS.md#2026-11-23-1258-terminal-command-for-image-access): Inspected `drishtiGS_072.png` at `1R` and `2R` scales alongside `unet_073*` contrast comparisons.
- **12:19** — [Directory Structure Explanation](./DETAILED_CHATS.md#2026-11-23-1219-directory-structure-explanation): Mapped out all files and folders in `glaucoma-detection`.

## 2026-11-20
- **19:15** — [Explainable AI Architecture Details](./DETAILED_CHATS.md#2026-11-20-1915-explainable-ai-architecture-details): Compiled detailed XAI architecture documentation (`report/explainable_ai_architecture.html`).
- **18:22** — [Retinal Image Sharpening Techniques](./DETAILED_CHATS.md#2026-11-20-1822-retinal-image-sharpening-techniques): Evaluated vessel, cup, and disc sharpening/CLAHE techniques (`enhanced_inspection`).
- **10:47** — [Optic Disc Detection and Cropping](./DETAILED_CHATS.md#2026-11-20-1047-optic-disc-detection-and-cropping): Benchmarked YOLO, U-Net, and heuristic optic-disc cropping pipelines (`yolo_disc_inspection*`, `unet_disc_inspection*`).
- **10:44** — [Modify Web Dashboard Workflow](./DETAILED_CHATS.md#2026-11-20-1044-modify-web-dashboard-workflow): Tested removing 1.5R local optic-disc crop in favor of global retinal fundus inference on the web dashboard.

## 2026-11-19
- **20:44** — [API Endpoints and Functionalities](./DETAILED_CHATS.md#2026-11-19-2044-api-endpoints-and-functionalities): Documented all Flask API routes and generated `report/previous_architecture_report.pdf`.
- **20:41** — [Directory Endpoints and Functionalities](./DETAILED_CHATS.md#2026-11-19-2041-directory-endpoints-and-functionalities): Cataloged runnable CLI scripts and endpoints in the workspace.
- **19:52** — [Local XAI Web Application](./DETAILED_CHATS.md#2026-11-19-1952-local-xai-web-application): Built the local Flask XAI web app for fundus upload, 4-panel visualization, and clinical report generation.

## 2026-11-18
- **13:10** — [Project Overview and Workflow Explanation](./DETAILED_CHATS.md#2026-11-18-1310-project-overview-and-workflow-explanation): Reviewed end-to-end project workflow, modules, and inference endpoints.
- **12:45** — [Glaucoma Explainable AI Integration](./DETAILED_CHATS.md#2026-11-18-1245-glaucoma-explainable-ai-integration): Initial codebase onboarding on `src/models/backbones.py` and `configs/final_model.json`.
