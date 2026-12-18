# Gemini Explanations (Clean Hinglish Deep-Dives)

Detailed, jargon-free Hinglish explanations generated via `/explain-log`, cross-linked with [Master Summary](./SUMMARY.md) and [Detailed Chats](./DETAILED_CHATS.md).

---
## 2026-12-18 15:00: Dev-Logs and Explain-Log Setup Plan
- **Related Chat:** [Dev-Logs and Explain-Log Setup](./DETAILED_CHATS.md#2026-12-18-1450-dev-logs-and-explain-log-setup) | [Master Summary](./SUMMARY.md#2026-12-18)
- **Quick Summary:** Humne ek complete 3-file logging aur Hinglish explanation system setup kiya hai jisme aapka `/explain-log` skill globally kaam karta hai, project logs automatically update hote hain, aur `dev-logs/` aapke ek alag private GitHub repo (`FutureDevPro/glaucoma-detection-logs`) mein safely store hota hai.
- **Real-Life Example:** Socho aapka main `glaucoma-detection` folder ek office project file hai jo team ke saath share ho sakti hai, aur `dev-logs/` uske andar rakhi aapki personal pocket diary hai—main file mein us diary ko ignore kar diya gaya hai (`dev-logs/` in `.gitignore`), taaki diary sirf aapke private locker (`glaucoma-detection-logs` repo) mein jaaye.
- **Step-by-Step Deep Dive:**
  1. **Codebase & Git Inspection (Baseline Check):**
     - Sabse pehle humne aapke workspace (`glaucoma-detection`) aur global config (`~/.gemini/config/`) check kiye.
     - Git history mein 3 existing commits mile: `c4f6641` (Initial commit), `c4a59bc` (web upgrade), aur `a2bd87a` (segmentation). Saath hi `README.md` aur `src/` structure padh ke project ka accurate baseline samjha, taaki logs mein koi guess-work na ho.
  2. **Parent `.gitignore` Update (Privacy & Clean Code Repo):**
     - `.gitignore` ke Section 6 (`AI Agent Artifacts, Logs & Transcripts`) mein `.agents/` aur `dev-logs/` add kiye.
     - Iska matlab yeh hai ki main `glaucoma-detection` repo (aur uske `origin` / `contrib` remotes) kabhi bhi aapki personal chat logs ya logger rules ko track ya push nahi karenge.
  3. **Global Skill Creation (`~/.gemini/config/skills/explain-log/SKILL.md`):**
     - Global skill folder mein `SKILL.md` banaya, jisse `/explain-log` sirf is project mein nahi, balki aapke computer ke har project mein automatically available rahega.
     - Ismein strict clean-Hinglish rules (75–80% simple English + casual Hindi connectors, zero heavy Hindi words), step-by-step deep-dive template, aur GitHub-compatible anchor generation rule (`## YYYY-MM-DD HH:MM: <Topic>` -> `#YYYY-MM-DD-HHMM-topic`) set kiya gaya taaki `:` ke baad triple-hyphens (`---`) na bane aur GitHub Mobile par links hamesha clickable rahein.
  4. **Workspace Auto-Logger Rule (`.agents/rules/project-logger.md`):**
     - Project ke andar `.agents/rules/project-logger.md` create kiya with `trigger: always_on`. Antigravity har turn mein is rule ko automatically load karta hai.
     - Rule ke according, har substantive task, code edit, command run, ya technical explanation ke end par agent `dev-logs/SUMMARY.md` aur `dev-logs/DETAILED_CHATS.md` ko clean English mein update karta hai (trivial "hi/ok" turns skip karta hai) aur `git -C dev-logs commit` run karta hai—lekin `git push` sirf tab chalata hai jab aap explicitly bole, taaki har turn par network/permission prompt na aaye.
  5. **Nested `dev-logs/` Private Git Repo & Baseline Seed:**
     - `dev-logs/` ke andar 3 cross-linked Markdown files banayi: `SUMMARY.md` (daily mobile index), `DETAILED_CHATS.md` (session-wise full work log), aur `GEMINI_EXPLANATIONS.md` (Hinglish deep-dives).
     - `SUMMARY.md` aur `DETAILED_CHATS.md` ko aaj ke setup log aur `2026-12-17` ke project baseline summary se seed kiya.
     - Phir `git -C dev-logs init -b main` chala ke `dev-logs/` ko ek independent Git repository banaya, `origin` remote ko `https://github.com/FutureDevPro/glaucoma-detection-logs.git` par point kiya, aur initial commit (`c8a0a1d`) create kiya.
     - Last mein parent repo par `git status -s` check karke verify kiya ki parent repo ko sirf `.gitignore` ka change dikh raha hai—`.agents/` aur `dev-logs/` completely isolated hain.
- **Why It Matters:** Is setup se aapka main ML research codebase (`glaucoma-detection`) clean rehta hai, aapke personal notes aur Hinglish explanations leak hone ka risk zero rehta hai, aur aap GitHub Mobile app par ek tap mein kisi bhi date ke work summary, detailed chat, ya Hinglish explanation par jump kar sakte hain.


---
## 2026-12-18 15:15: V2 Model Accuracy Problems and Improvements
- **Related Chat:** [V2 Model Accuracy Audit and Improvement Plan](./DETAILED_CHATS.md#2026-12-18-1514-v2-model-accuracy-audit-and-improvement-plan) | [Master Summary](./SUMMARY.md#2026-12-18)
- **Quick Summary:** V2 model ACRIMA par `0.9990` AUROC dikhata hai lekin Drishti (`0.8300` AUROC, `61.54%` specificity) aur external datasets (`G1020`, `ORIGA`, `RIM-ONE`, `LAG`) par accurately predict nahi kar paa raha kyunki model ne actual glaucoma pathology ke bajaye resolution/padding shortcuts memorize kar liye hain, localizer sirf 42 images par trained hai, aur 111.4M-parameter architecture 491 images par overfit ho raha hai.
- **Real-Life Example:** Socho ek student ko exam ki preparation ke liye 500 medical X-rays diye gaye—jinmein se saari "sick" X-rays HD camera se li gayi hain aur saari "healthy" X-rays low-resolution phone camera se. Student bimari pehchanne ke bajaye bas photo ki sharpness dekh ke answer ratta maar leta hai! Jab usko ek naye hospital (`RIM-ONE` ya `G1020`) ki sharp normal X-ray milti hai, woh usse bhi "sick" bol deta hai. Exactly yahi V2 model ke saath ACRIMA aur external datasets par ho raha hai.
- **Step-by-Step Deep Dive:**
  1. **Training Data Bahut Kam Hai aur Single-Center Bias Hai (`cv_5fold_v2`):**
     - `data/splits/cv_5fold_v2/cv_5fold_summary.json` ke hisaab se har fold mein model sirf `491` training images (`451` ACRIMA + `40` Drishti) par train hota hai aur `123` validation images par check hota hai.
     - Wide-field retinal images (poora retina dikhane wali photos) poore training pool mein sirf **40 unique Drishti images** hain, jabki `All Datasets/` folder mein already **5,530** extra training images (`G1020/Training`: 816, `LAG/Training`: 3,883, `ORIGA/Training`: 520, `RIM-ONE/Training`: 311) padi hui hain jo V2 training mein use hi nahi hui.
     - Result: Model sirf ACRIMA aur Drishti ke camera colors aur framing seekhta hai, isliye `G1020` par AUROC `0.5364` (almost coin toss) aur `ORIGA` par `0.6282` par gir jaata hai.
  2. **ACRIMA Resolution, Sharpness aur Black-Padding Shortcut (`summary_audit.csv`):**
     - ACRIMA dataset mein already optic disc ke aas-paas tight crops hain (`area_fraction ~ 0.24`), lekin **glaucoma images high-resolution hain** (avg width `558.4 px`, max `1054 px`) aur **normal images low-resolution hain** (avg width `341.3 px`, max `475 px`).
     - Is wajah se `results/preprocessing_pipeline_v2/summary_audit.csv` mein ACRIMA glaucoma ka `avg_R = 164.6 px` aata hai aur normal ka `avg_R = 95.7 px`. Jab `tools/pipeline_preprocess_and_crop_v2.py` inhe `224x224` par resize karta hai (`smart_resize`), toh glaucoma crops downsample hote hain (`INTER_AREA` -> sharp) aur normal crops upsample hote hain (`INTER_CUBIC` -> slightly blurry). CNN aur ViT is sharpness/blur difference ko glaucoma ka shortcut bana lete hain—isliye jab sharp `RIM-ONE` normal images aati hain, model unhein `0.7591` average probability ke saath Glaucoma bol deta hai (`16.95%` specificity).
     - Saath hi, tight ACRIMA images se `1.6R` crop nikaalne par **226 / 564 (40.1%)** ACRIMA crops image border se bahar jaate hain aur unmein black zero-padding lag jaati hai (`padding_mode="black"`), jabki Drishti mein `0 / 50` images padded hain. Yeh black border bhi ek artificial domain/dataset clue ban jaata hai.
  3. **SegFormer-B0 Optic Disc Localizer Sirf 42 Images Par Trained Hai (`disc_seg_option2.json`):**
     - Bhale hi `data/splits/seg_manifest.csv` mein `1,215` segmentation images (`drishti`, `refuge`, `idrid`, `rim_one`) hain, active weights `tools/unet_disc_segmentation/weights/segformer_b0_od_best.pt` sirf **Drishti ke 42 train + 8 val images** par 30 epochs train kiye gaye the (`results/option2_segformer_b0/training/per_dataset_best_val.json`).
     - Is wajah se ACRIMA par confidence `0.843` se gir ke `0.628` ho jaata hai, kuch images mein radius `9.2 px` tak toot jaata hai, aur `11` images ko fallback (`HeuristicDiscFinder` / `fixed_centre_fallback`) par jaana padta hai.
     - Plus, `configs/disc_seg_option2.json` aur `src/models/disc_localizer.py` mein `two_pass_refinement` aur `use_tta_hflip` `False` rakhe gaye hain. `G1020` (`3004x2423`) aur `ORIGA` (`2412x2048`) jaisi badi wide-field images ko ek hi baar `512x512` par resize karke segment karne se disc bahut chhota dikhta hai; agar `(cx, cy, radius)` thoda bhi galat aaya, toh classifier ke dono crops (`1.6R` aur `1.1R`) galat jagah ya galat zoom par cut jaate hain.
  4. **111.4M Parameters vs. 491 Images = Heavy Overfitting (`hybrid.py` & `history.csv`):**
     - `DualBranchHybridGlaucomaModel` mein `111,420,265` trainable parameters hain (`freeze_vit_blocks: 0` in `configs/final_abc_tripartite_model.json`). Itne bade ViT-B/16 + dual ResNet-18 model ko sirf `491` images par train karne se woh epochs `7–14` ke andar hi `100%` train accuracy par pahunch jaata hai (`results/cv_5fold/.../history.csv`).
     - `WeightedRandomSampler` (`drishti_target_ratio=0.18`) har epoch mein wahi `40` Drishti images ~2.2 baar repeat karta hai, jabki `PairTrainTransformV2` (`src/datasets/transforms_v2.py`) mein augmentations bahut mild hain (`±10°` rotation, `0.08` jitter). `label_smoothing=0.03` ke saath model weights saturate ho jaate hain aur unseen Drishti images par galat hone par bhi `0.9868` ya `0.0418` jaisi extreme confidence deta hai.
  5. **Redundant Dual-Branch Field of View (`1.6R` aur `1.1R`):**
     - `src/models/hybrid.py` mein `global_cnn` (ResNet-18) aur `vit` (ViT-B/16) **dono ko exact same `1.6R` crop** (`x[:, 0]`) milta hai, aur `local_cnn` ko `1.1R` (`x[:, 1]`) milta hai jo bas `1.6R` ke andar ka central `~69%` zoom hai.
     - Iska matlab poora fundus (RNFL defects, temporal vessel arcades) kisi bhi branch ko dikhta hi nahi, aur do heavy branches almost same crop ko process karke capacity waste kar rahi hain.
  6. **Noisy Validation Selection & Threshold Calibration Bugs (`train.py`, `metrics.py`, `train_cv.py`):**
     - Har fold ke validation split mein Drishti ke sirf **10 images (7 glaucoma, 3 normal)** hain. Ek single image flip hone se `val_drishti_auc` `0.41` se `0.79` jump kar jaata hai, jisse `best_epoch` selection noisy ho jaata hai.
     - `src/evaluation/metrics.py` mein `score_threshold_macro` ke andar `min_dataset_n=20` hardcoded hai, isliye single-fold `.pt` checkpoints (jahan Drishti `n=10 < 20`) par web app ka `resolve_threshold_presets` Drishti ko silently ignore karke ACRIMA-dominated threshold pick karta hai.
     - `train_cv.py` OOF predictions par sirf ek single threshold (`0.50`) sweep karta hai bina **Temperature Scaling / probability calibration** ke—isliye alag-alag datasets par predicted probabilities shift ho jaati hain.
  7. **Inference & XAI Bugs (`src/inference/predict.py` & `src/web/app.py`):**
     - **Resize mismatch:** Training (`pipeline_preprocess_and_crop_v2.py`) aur batch eval (`evaluate_test_set.py`) `cv2.INTER_AREA` / `cv2.INTER_CUBIC` use karte hain, lekin `GlaucomaInferencePipeline.run_multiscale_inference` (`predict.py` lines 274–277) `Image.BILINEAR` use karta hai—jisse high-res images downscale karte waqt aliasing aur blur mismatch aata hai.
     - **V1 enhancement leakage:** `enhancement_mode == "v2"` hone ke baad bhi `predict.py` aur `app.py` `enhance_pil_image(img)` (heavy V1 enhancement) run karte hain aur ussi par `BiomarkerExtractor` (`disc_crop_bio`) aur web preview chalate hain.
     - **Scale & default mismatches:** `DualBranchGradCAM.compute_quadrant_attention` (`src/explainability/gradcam.py`) `disc_r = min(h, w) / 3.0` (`1.5R` assumption) hardcode karta hai jabki V2 local crop `1.1R` hai (`min(h, w) / 2.2`), aur `predict.py` ka `DEFAULT_CHECKPOINT` abhi bhi V1 model (`phase2_arm2_disc_seed42_...pt`, threshold `0.16`) par point karta hai.
  8. **Fix Karne Ka Action Plan (P0 -> P3):**
     - **P0 (Data & Shortcuts):** `All Datasets/{G1020,LAG,ORIGA,RIM-ONE}/Training` (~5,530 images) ko training mein add karo (Testing splits ko locked rakh ke), aur ACRIMA resolution/padding shortcut khatam karne ke liye canonical physical-scale normalization + non-black/context-aware cropping lagao.
     - **P1 (Localizer):** `tools/unet_disc_segmentation/train_v2.py` se `SegFormer-B0` ko poori `1,215`-image `seg_manifest.csv` par retrain karo aur `two_pass_refinement=True` + `use_tta_hflip=True` enable karo.
     - **P2 (Architecture & Regularization):** Early ViT blocks freeze karo (`freeze_vit_blocks: 8–10`) ya lighter backbone (`convnext_tiny` / `vit_small` + DropPath) use karo, MixUp/CutMix + stronger photometric/domain randomization add karo, Branch A/C ko wider context (`2.5R–3.0R` / full fundus) do aur optional multi-task `vCDR` / cup-disc supervision add karo.
     - **P3 (Calibration & Inference Bugs):** Multi-center validation use karo, OOF logits par Temperature Scaling lagao, aur `predict.py` / `gradcam.py` ke resize (`INTER_AREA`/`INTER_CUBIC`), V1 enhancement leakage, aur `1.1R` disc radius bugs fix karo.
- **Why It Matters:** Jab tak data diversity, ACRIMA resolution shortcut, Drishti-only localizer, aur 111.4M-parameter overfitting fix nahi honge, sirf hyperparameters ya threshold tweak karne se model naye hospitals aur cameras (`G1020`, `ORIGA`, `RIM-ONE`, real clinic uploads) par accurate nahi banega. P0–P3 fixes apply karne se model camera style ke bajaye actual optic cup/rim damage seekhega.

---
## 2026-12-18 15:16: Full V2 Architecture Deep Dive
- **Related Chat:** [V2 Model Accuracy Audit and Improvement Plan](./DETAILED_CHATS.md#2026-12-18-1514-v2-model-accuracy-audit-and-improvement-plan) | [Master Summary](./SUMMARY.md#2026-12-18)
- **Quick Summary:** GlaucomaEye V2 ek 6-stage end-to-end pipeline hai jo raw retinal image se start karke `SegFormer-B0` se optic disc locate karta hai, `1.6R` (Global) aur `1.1R` (Local) crops par gentle V2 enhancement lagata hai, phir **Tripartite ABC Hybrid model** (2 ResNet-18 + 1 ViT-B/16 + Shared Cross-Attention, `111.4M` params, 5-fold ensemble) se glaucoma probability aur Dual-Pathway XAI (Grad-CAM + Biomarkers) generate karta hai.
- **Real-Life Example:** Isse ek 3-doctor specialist board ki tarah samjho jisme pehla step ek radiologist (`SegFormer-B0`) hai jo photo mein exact optic disc par zoom circle lagata hai; phir teen specialists—ek wide-view CNN (`Branch A`), ek close-up cup specialist CNN (`Branch B`), aur ek global pattern reader Transformer (`Branch C`)—aapas mein cross-attention ke through notes compare karke final diagnosis aur explanation report dete hain.
- **Step-by-Step Deep Dive:**
  1. **Stage 1 — Optic Disc Localization (`SegFormer-B0` + Fallbacks):**
     - Sabse pehle raw RGB fundus image `SegmentationDiscLocalizer` (`src/models/disc_localizer.py`) mein jaati hai—bina kisi contrast enhancement ke, kyunki V2 localizer raw pixels par trained hai.
     - Andar `SegFormerODSegmentor` (`tools/unet_disc_segmentation/model_v2.py`, `nvidia/mit-b0` encoder + All-MLP decoder, ~3.7M params) `letterbox_square` (`512x512`, aspect ratio preserve karke black padding ke saath) par 1-channel optic disc mask predict karta hai.
     - `postprocess_od_prob` (`tools/unet_disc_segmentation/infer_v2.py`) `0.5` threshold aur `MORPH_CLOSE` (crossing vessels fill karne ke liye) lagata hai, best circular contour choose karke center `(cx, cy)`, `radius`, aur `confidence` (`mean_prob * circularity`) nikaalta hai. Agar detection fail ho ya `confidence < 0.25` ho, toh yeh `HeuristicDiscFinder` (top 98th percentile bright blob) ya `fixed_centre_fallback` par girta hai.
  2. **Stage 2 — Dual-Scale Cropping (`1.6R` & `1.1R`) aur V2 Enhancement:**
     - Native raw RGB se `(cx, cy, radius)` ke around do square crops kaate jaate hain (`tools/pipeline_preprocess_and_crop_v2.py`, `configs/final_abc_tripartite_model.json`):
       - **Global crop (`1.6R`)**: half-side `1.6 * radius` (optic disc + aas-paas ka peripapillary area).
       - **Local crop (`1.1R`)**: half-side `1.1 * radius` (sirf optic disc, rim aur cup par tight zoom).
     - Agar crop border image ke bahar jaaye toh `padding_mode="black"` (0,0,0) lagta hai, aur dono crops `224x224` par resize hote hain (`smart_resize`: downsampling ke liye `INTER_AREA`, upsampling ke liye `INTER_CUBIC`).
     - Phir **Enhancement V2** (`tools/preprocess_enhancement_v2.py`) *crop karne ke baad* `224x224` par chalta hai:
       1. Valid-ROI mask (`max(RGB) > 8`) black padding ko untouched `(0,0,0)` rakhta hai.
       2. LAB color space ke L-channel par soft multiplicative shading correction (`sigma=55`, `blend=0.30`) camera vignetting level karta hai bina cup ki whiteness (pallor) mitaye.
       3. Gentle LAB L-CLAHE (`clipLimit=1.5`, `tileGridSize=(4,4)`) fine contrast clean karta hai aur `a/b` natural color preserve karta hai.
  3. **Stage 3 — Synchronized Transforms V2 (`src/datasets/transforms_v2.py`):**
     - Training mein `PairTrainTransformV2` ek hi random draw `(Global 1.6R, Local 1.1R)` dono par lagata hai taaki dono branches ko same eye orientation aur tone mile: Horizontal Flip (`p=0.5`), `28px` reflection-padded Affine (`±10°` rotation, `±2%` shift, `0.96–1.02` scale, `p=0.7`), mild ColorJitter (`0.08, 0.08, 0.05`, `hue=0`, `p=0.4`), aur ImageNet normalization.
     - Eval/Inference mein `build_eval_transform_v2` seedha `Resize((224,224))` + ImageNet normalize karta hai (V1 ka `CenterCrop(224)` hata diya gaya hai taaki `1.6R` edge cut na ho).
  4. **Stage 4 — Tripartite ABC Hybrid Network (`DualBranchHybridGlaucomaModel`, 111.4M Params):**
     - `src/models/hybrid.py`, `backbones.py`, aur `fusion.py` mein model ko `(B, 2, 3, 224, 224)` tensor milta hai (`x[:, 0] = 1.6R`, `x[:, 1] = 1.1R`):
       - **Branch A (`global_cnn`)**: ResNet-18 (without avgpool/fc) `1.6R` ko `(B, 512, 7, 7)` -> **`49` spatial tokens (`512`-d)** mein convert karta hai.
       - **Branch B (`local_cnn`)**: Alag independent ResNet-18 `1.1R` ko **`49` spatial tokens (`512`-d)** mein convert karta hai.
       - **Branch C (`vit`)**: ViT-B/16 `1.6R` se **`196` patch tokens (`768`-d)** + **`1` CLS token (`768`-d)** nikaalta hai.
     - **Shared `CrossAttentionFusion` (8 heads, `fusion_dim=512`, `attention_dropout=0.2`):**
       - CNN tokens ko `Linear(512->512) + LayerNorm` se **Query (Q)** banaya jaata hai, aur ViT ke `196` patch tokens ko `Linear(768->512)` se **Key/Value (K/V)** banaya jaata hai.
       - Ek hi shared `MultiheadAttention` module do baar call hota hai: pehle `Q = global_cnn` ke saath (`pooled_global`, `512`-d), phir `Q = local_cnn` ke saath (`pooled_local`, `512`-d), dono mein residual + `LayerNorm` + mean-pooling lagti hai.
     - **Classification Head:** ViT CLS token ko `Linear(768->512)` se project karke teeno vectors `[pooled_global, pooled_local, cls_vec]` concatenate hote hain -> **`1536`-d vector** -> `LayerNorm(1536) -> Linear(1536->256) -> GELU -> Dropout(0.5) -> Linear(256->1)` -> single glaucoma logit.
  5. **Stage 5 — 5-Fold Stratified CV Training & Ensemble Inference:**
     - `src/training/train_cv.py` aur `train.py` `614` dev images (`data/splits/cv_5fold_v2/`, 192 Gate-5 test set untouched) par 5 fold models train karte hain (`models/checkpoints/final_abc_tripartite_fold{0..4}_best.pt`).
     - Training setup: `WeightedRandomSampler` (`drishti_target_ratio=0.18`, `balance_classes=True`), `AdamW` (`head_lr=3e-4`, `backbone_lr=3e-5`, `weight_decay=0.01`), `BCEWithLogitsLoss` (`label_smoothing=0.03`), 3-epoch warmup + Cosine Annealing (`eta_min=1e-6`), CUDA AMP, grad clip `1.0`, aur `selection_metric=macro_dataset_auc` (`min_best_epoch=10`, `patience=10`).
     - `final_abc_tripartite_cv5_ensemble.json` inference ke time teeno branches wale 5 fold models run karke unki sigmoid probabilities ka average nikaalta hai aur threshold (`0.50` default ya validation presets) se `GLAUCOMA` / `NORMAL` decide karta hai.
  6. **Stage 6 — Dual-Pathway Explainable AI (XAI) & Web App:**
     - **Neural Path (`DualBranchGradCAM`, `src/explainability/gradcam.py`):** `global_cnn` aur `local_cnn` ke `layer4` par hooks laga ke `7x7 -> 224x224` Grad-CAM heatmaps, intra-disc attention %, aur Inferior/Superior/Nasal/Temporal quadrant attention nikaalta hai.
     - **Biomarker Path (`BiomarkerExtractor`, `src/explainability/biomarkers.py`):** `1.5R` disc crop par luminance percentiles (`35th`/`65th`) se disc/cup estimate karke `vCDR`, `hCDR`, rim thickness, ISNT compliance, aur focal notch flags nikaalta hai.
     - **Clinical Explainer & Tornado UI (`report_generator.py`, `src/web/app.py`):** Probability + `vCDR` + Grad-CAM ko combine karke Risk Tier (`LOW_RISK_NORMAL` se `HIGH_GLAUCOMA_SUSPICION`) aur clinical report banata hai aur Dashboard, Model Info, Grad-CAM, aur Cross-Evaluation tabs par serve karta hai.
- **Why It Matters:** Poori V2 architecture ek cohesive pipeline hai—agar upstream `SegFormer-B0` crop galat kaate, ya `1.6R` aur `1.1R` redundant ho jaayein, ya `111.4M`-param head chhote dataset par overfit ho jaaye, toh downstream cross-attention, ensemble probability, aur Grad-CAM sab par asar padta hai. Is flow ko samajhne se har module mein exact targeted fix lagana easy ho jaata hai.
