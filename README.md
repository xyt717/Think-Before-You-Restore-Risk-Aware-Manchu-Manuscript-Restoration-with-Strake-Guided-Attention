# Author Response to Reviewers

## Manuscript Information

| Item | Details |
|---|---|
| Paper ID | 12837 |
| Title | *Think Before You Restore: Risk-Aware Manchu Manuscript Restoration with Stroke-Guided Attention* |
| Conference | ICASSP 2027 |
| Authors | [Insert author names] |

---

## General Response

We thank the reviewers for evaluating our manuscript. Based on the existing experimental results, data-construction procedure, and training settings, we respond to the comments point by point below.

---

# Reviewer 1

## Reviewer's Comments

**Overall Recommendation: Weak Accept**

### Strengths

1. This paper addresses a practically meaningful real-world task: blind full-page restoration for historical Manchu manuscripts. It highlights a critical pain point in cultural-heritage document restoration: the over-restoration / under-restoration dilemma. Aggressive restoration may alter original handwriting, while conservative models leave damaged strokes unrecovered. This practical trade-off is under-emphasized in general image-restoration literature.

2. The authors point out that conventional global full-reference and no-reference IQA metrics (PSNR, SSIM, NIQE, etc.) cannot distinguish recovery on degraded regions from unintended modifications to intact content. To mitigate this limitation, they propose fidelity-aware regional metrics: R-Recovery, U-Fidelity, and the composite RFS score. These metrics explicitly quantify the balance between damage recovery and original-content preservation, which offers valuable evaluation insights for historical-document restoration research.

3. The proposed SAGE-Restore framework is well-motivated. It performs patch-level risk assessment via Stroke-Guided Attention (SGA), generates restoration candidates conditionally on predicted repair probability, and applies pixel-level soft gating to selectively fuse restored content with the raw degraded input. No manual damage mask is required during inference, which increases practical usability for blind restoration.

### Weaknesses

**1. Limitation of the proposed fidelity-aware evaluation metrics**

R-Recovery, U-Fidelity and RFS rely on ground-truth degradation masks (\(M_R\)) for regional computation. Such pixel-level damage annotations are unavailable for real-world unlabeled ancient manuscripts. The authors should explicitly discuss this critical limitation: these metrics can only serve as offline benchmark metrics on annotated synthetic/paired datasets and cannot be directly deployed for real cultural-heritage material evaluation.

**Author response**

[No corresponding author response appears in the supplied Chinese point-by-point response document. Please add the authors' response here.]

**Changes made in the manuscript**

[To be completed by the authors after the manuscript revision.]

**2. Ambiguity about dataset degradation nature**

It remains unclear whether the degradations in the Manchu manuscript test set are real historical damages or synthetic simulated artifacts. If most test samples are synthetically degraded, the generalization performance toward real-world heavily corrupted Manchu documents is not well-validated. The authors should clarify data construction details in revision.

**Author response**

[No corresponding author response appears in the supplied Chinese point-by-point response document. Please add the authors' response here.]

**Changes made in the manuscript**

[To be completed by the authors after the manuscript revision.]

---

# Reviewer 2

## Reviewer's Comments

Preserving valid strokes while repairing damage is a sensible objective for historical Manchu manuscript restoration and is relevant to ICASSP image restoration. SAGE-Restore approaches this through stroke-guided assessment and pixel-level gating. The SGA-by-gating ablation supports both components within the reported evaluation protocol.

The dataset description leaves several basic questions unanswered. Are the 600/120/120 samples pages or crops? How are original pages or document sources separated across splits? How are clean ground truth and degradation masks obtained? The distinction between synthetic and real degradation should be explicit. These details are central to interpreting the regional recovery measurements and training supervision.

The interpretation of RR and RFS also needs care. RR already multiplies local recovery by UF, and RFS subsequently combines RR with UF. Thus, the highest RR does not independently establish the highest local recovery. Please report the uncombined local recovery component and specify per-image versus dataset aggregation, pixel normalization, and handling of empty masks, particularly for clean negatives. Although lambda = 0.8 is given, these other conventions are needed to reproduce the metric.

Comparison fairness also needs clarification. Please give baseline checkpoints, adaptation data, resolution, and relevant inference settings, as well as the definitions and internal parameters of the training sub-losses. The related-work discussion should explain the task and input-condition differences from the closest historical-document restoration methods already cited and justify the comparator selection. A small expert assessment of restored strokes would help check whether the metric gains correspond to faithful character restoration.

The restoration and image-quality references are relevant. The discussion should also account for document-specific local errors when positioning the proposed metrics. Please reconcile PSNR 26.080 in the text with 26.077 in the tables. I remain unconvinced by the main claims until the data provenance, metric interpretation, and baseline protocols are clarified.

## Author Responses

### Comment 1 — Dataset composition, split protocol, and degradation construction

**Author response**

The numbers 600/120/120 refer to the numbers of full-page samples in the training, validation, and test sets, corresponding to 70/15/15 distinct source pages. Multiple samples may be generated from one source page, but all variants derived from the same source page are kept in the same split. The 512 × 512 resolution refers to the image crops used during training, rather than the unit used to count dataset samples. Thus, samples are counted as full-page variants, while split separation is performed at the source-page level. The current dataset list supports source-page-level separation. The original manuscript does not explain which volumes or document sources the different source pages belong to; we will add traceable source information and clarify the actual split granularity in the data description.

For each sample, the page before the corresponding synthetic interference is applied serves as the paired reference. The data-generation procedure uses masks shaped like Manchu strokes to introduce synthetic occlusions in text regions or adds text-like interference to blank regions, and it saves the corresponding pixel-level interference mask. Text-region samples provide target-stroke restoration supervision, whereas blank-region interference samples and samples without added interference do not have target-stroke restoration labels. We will clarify the relationship among the paired reference, the interference mask, and the target-stroke restoration labels, and report the test-set composition: 90 text-region occlusion samples, 26 blank-region interference samples, and 4 samples without added interference.

**Changes made in the manuscript**

[The source response states that these details will be added to the data description and experimental settings. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 2 — Interpretation and computation of RR and RFS

**Author response**

We agree that the unweighted local-recovery component needs to be reported separately. In our evaluation, the local recovery component \(R_{\mathrm{local}}\) and the average U-Fidelity (UF) are first computed, and R-Recovery (RR) is then obtained as their product. RFS is the harmonic mean of RR and UF. The original manuscript does not explain this computation order or its effect on the ranking clearly enough.

Using the rounded values reported in Table 2, the unweighted local recovery can be approximately inferred as 0.513 for GSDM (0.420 ÷ 0.819) and 0.478 for SAGE-Restore (0.463 ÷ 0.968). On the current test set, GSDM achieves a larger reduction in pixel error within the target regions, whereas SAGE-Restore achieves higher fidelity in regions that should be preserved. The UF values are 0.968 for SAGE-Restore and 0.819 for GSDM. After fidelity is included, the RR values are 0.463 for SAGE-Restore and 0.420 for GSDM. Their RFS values are 0.626 and 0.555, respectively. We will report the unweighted local-recovery component from the final evaluation records in the results section and state the conclusion as follows: under the current evaluation protocol, SAGE-Restore achieves a better balance between restoration and fidelity.

RGB pixel values are normalized to [0, 1]. Local recovery is computed by first aggregating the pre-restoration and post-restoration regional absolute errors relative to the reference over the valid restoration pixels, and then calculating the relative reduction. The 90 samples with target-stroke restoration regions are used for this computation, while all 120 test samples are used for UF computation. The 26 blank-region interference samples have interference masks but no target-stroke restoration labels; they are therefore considered together with the 4 samples without added interference when examining unnecessary modifications. We will add the pixel normalization, error-aggregation order, and handling of samples without target-stroke restoration regions to the evaluation protocol.

**Changes made in the manuscript**

[The source response states that the unweighted local-recovery component and the computation details will be added. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 3 — Baseline selection and inference settings

**Author response**

We selected Blind-Omni to represent blind image inpainting, GSDM to represent text-image restoration, and DiffBIR and HYPIR to represent general image restoration. All four baselines use their official implementations and the pretrained weights provided or specified by their respective projects; none is fine-tuned on the Manchu dataset. SAGE-Restore is trained using the Manchu training set in this work. Table 2 therefore reflects the performance of a task-specific model and off-the-shelf pretrained methods on the same test set and under the same scoring protocol. The original manuscript's description of the “same settings” is not sufficiently specific. We will clarify the training data and inference configuration of each model.

The inference settings used in this work are as follows:

| Baseline | Inference settings used in this work |
|---|---|
| **Blind-Omni** | The degraded image is directly fed into the official pretrained model, and the model output is evaluated. |
| **GSDM** | The official structure-prediction and restoration modules are used. Structural information is predicted from the degraded image. The input is 64 × 256 (height × width), with one sampling step. No ground-truth degradation mask is provided at inference. |
| **DiffBIR** | The official v2.1 implementation is used in denoising mode with a 1× scale. Captions are generated by LLaVA; `cfg_scale=8` and `noise_aug=0`. The cleaning module uses tile size 256 and stride 128; VAE encoding/decoding uses tile size 256; the diffusion module uses tile size 512 and stride 256. |
| **HYPIR** | The official weights based on Stable Diffusion 2.1 Base are used. The LoRA rank is 256; `model_t` and `coeff_t` are both 200. Inference uses 4× upscaling, tile size 512, stride 256, and random seed 231. The output is resized to the reference-page dimensions before evaluation. |

We will also clarify the task differences from related historical-document restoration methods. For example, the cited DiffHDR restoration procedure uses the content and location of the character to be repaired, whereas SAGE-Restore's blind inference only receives the degraded page. We will add traceable weight identifiers, each method's input and inference parameters, and the output-alignment procedure to the comparison settings to facilitate reproduction of Table 2.

**Changes made in the manuscript**

[The source response states that traceable weight identifiers, input and inference parameters, output alignment, and related-task distinctions will be added. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 4 — Training schedule and loss weights

**Author response**

SAGE-Restore is trained for 30 epochs, with the encoder frozen for the first 3 epochs. Training uses 512 × 512 crops, batch size 1, and 4 gradient-accumulation steps. The training objective consists of seven terms:

| Loss term | Weight |
|---|---:|
| Gating loss | 1 |
| Recovery loss on the target restoration region of the final output | 5 |
| Recovery loss on the target restoration region of the candidate image | 2 |
| Preservation loss on the keep region of the final output | 5 |
| Preservation loss on the keep region of the candidate image | 2 |
| Edge loss | 1 |
| Whole-image L1 loss | 0.5 |

The candidate image is the restoration result generated by the decoder before pixel-level gating and fusion with the input. Within the gating loss, the coefficients for patch-level focal BCE, patch-level Tversky, and pixel-level focal BCE are 1, 0.5, and 0.5, respectively. Focal BCE uses \(\gamma = 2.0\). The Tversky coefficients for false positives and false negatives are \(\alpha = 0.7\) and \(\beta = 0.3\), respectively. In the structure-weighted recovery term, the weights for dark pixels and target edges are 4 and 2, respectively. The original manuscript does not fully specify the regions used by each loss term or the inner and outer coefficients. We will add the definitions of the loss terms and their complete weights to the training settings.

**Changes made in the manuscript**

[The source response states that the definitions and complete weights of the loss terms will be added to the training settings. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 5 — Stroke fidelity and expert assessment

**Author response**

The existing regional metrics measure the reduction in pixel error within target regions and the degree of modification in regions that should be preserved. The paired examples in Fig. 3 show local changes in damaged strokes and intact handwriting, providing a visual comparison for the quantitative results. We agree that stroke fidelity also involves errors that pixel scores may not fully reflect, such as omitting a short stroke segment, incorrectly connecting two stroke segments, or generating a stroke that does not exist in the reference page. The original manuscript does not discuss these issues sufficiently. We will add typical errors and explain their effects on character interpretation.

As future work, we will conduct a small-scale blind expert assessment. For the same samples, local results from the same positions will be presented with method names hidden. Evaluators familiar with Manchu will separately judge whether damaged strokes have been correctly restored and whether intact strokes have been unintentionally modified; an “unable to judge” option will be retained. We will then compare the expert judgments with local recovery, U-Fidelity, and RFS to examine how well the regional metrics reflect stroke fidelity.

**Changes made in the manuscript**

[The source response states that typical structural errors and their effects on character interpretation will be discussed. The expert assessment is described as future work, not as a completed experiment. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 6 — PSNR numerical consistency

**Author response**

Thank you for pointing out this numerical inconsistency. We checked and confirmed that the PSNR value of SAGE-Restore in the submitted version is 26.077 dB. In the revision, we will correct 26.080 dB in the main text to 26.077 dB and make the displayed precision consistent in the relevant tables and main text.

**Changes made in the manuscript**

[The source response states that 26.080 dB will be corrected to 26.077 dB and that the displayed precision will be made consistent. Insert the final section, page, and line numbers after the manuscript revision is complete.]

---

# Reviewer 3

## Reviewer's Comments

This paper proposes SAGE-Restore, a risk-aware selective restoration framework for historical Manchu manuscripts. The authors correctly identify the "over-restoration" problem in blind inpainting models and introduce a fidelity-aware evaluation protocol (R-Recovery, U-Fidelity, RFS) to measure the balance between restoration and preservation.

### Weaknesses

**1. Over-complicated Pipeline**

The proposed framework seems quite heavy. It requires an encoder, a feature addition module, a gate-conditioned decoder, a patch-level repair head, a pixel-level refinement (with a separate gate head and bilinear upsampling), and final Hann blending. For a conference paper, this feels like stacking too many engineering tricks to solve a single problem.

**Author response**

The framework first identifies where restoration is needed, then generates a restoration candidate, and finally determines which pixels should use the candidate result. The encoder and patch-level prediction head estimate restoration needs based on stroke structure. The patch-level probabilities are mapped and added to the encoder features to provide spatial conditioning to the decoder. The decoder uses this information to generate a candidate residual. Pixel-level gating upsamples the coarse restoration prediction and uses grayscale information from the original image to refine its boundaries, thereby controlling where the candidate residual is applied. Hann-window blending is used to combine overlapping patches into a full page and reduce seams at patch boundaries.

Table 3 provides paired ablations of the two core components. When pixel-level gating is retained, adding SGA increases R-Recovery from 0.405 to 0.463. When SGA is retained, adding pixel-level gating increases U-Fidelity from 0.925 to 0.968. The original manuscript presents these functions in one pipeline and does not sufficiently distinguish the problems addressed by each component. We will clarify the relationship among restoration assessment, candidate generation, and pixel-level fusion in the method and ablation descriptions, and specify that the current results support the contributions of SGA and pixel-level gating. The individual accuracy contributions and computational costs of the other implementation steps still require further quantification.

**Changes made in the manuscript**

[The source response states that the method and ablation descriptions will clarify the roles of the components and the scope of the ablation evidence. Insert the final section, page, and line numbers after the manuscript revision is complete.]

**2. Limited Generalization (Single Dataset)**

All experiments are conducted on a single, custom-built Manchu manuscript dataset. Historical documents have massive variations (e.g., Latin, Chinese, Arabic scripts, different paper textures). Without validating on at least one public historical document dataset (e.g., DIBCO or other manuscript datasets), the claim of generalizability is weak.

**Author response**

The current experiments split the training, validation, and test sets by source page. All sample variants derived from the same source page are kept in the same split. Therefore, the current results support the selective-restoration performance of the model on unseen Manchu source pages under the degradation conditions defined in this experiment.

The original manuscript does not explain the scope of this conclusion sufficiently. We will distinguish between performance on unseen pages within the same dataset, cross-source performance on independent document collections, and transfer to different scripts and paper conditions. In future work, we will add validation on Manchu manuscripts from independent sources and evaluate applicability on public historical-document datasets. For benchmarks whose target is document binarization, we will clarify the relationship between their evaluation objectives and the stroke restoration and intact-content preservation studied in this work.

**Changes made in the manuscript**

[The source response states that the generalization scope will be clarified and that independent-source Manchu manuscripts and public historical-document datasets are future validation directions. Insert the final section, page, and line numbers after the manuscript revision is complete.]

**3. Reliance on Synthetic Degradations**

The paper mentions the test set includes ink occlusions and text-like degradations. Are these real degradations or synthetically generated? If they are synthetic (e.g., generated masks), the performance might not translate well to real-world historical damages, which are often much more complex.

**Author response**

The pages used for testing come from Manchu manuscripts, but the ink occlusions and text-like interference in the experiments are generated programmatically. We use masks with shapes resembling Manchu strokes to create occlusions in text regions, and add text-like interference to blank regions, in order to examine whether the model can identify the regions that genuinely require restoration. The test set contains 90 samples with synthetic occlusions in text regions, 26 samples with text-like interference in blank regions, and 4 samples without added interference. Each sample uses the page before the corresponding interference is applied as its paired reference, and the program saves the locations of the introduced interference.

The original manuscript does not clearly distinguish the source of the pages from the source of the degradations. We will clarify in the experimental settings that this design measures restoration and fidelity under conditions where the degradation locations are known and paired references are available. Naturally occurring damage may include fading, ink bleeding, stains, or paper damage, and still needs to be validated on genuinely damaged pages.

**Changes made in the manuscript**

[The source response states that the experimental settings will distinguish the provenance of the manuscript pages from the synthetic generation of the degradations, and that naturally occurring damage still requires validation. Insert the final section, page, and line numbers after the manuscript revision is complete.]

---

# Reviewer 4

## Reviewer's Comments

The paper addresses the restoration problem of historical Manchu manuscripts, where damaged strokes, limited annotated data, and unknown degradation regions make automated restoration difficult. The emphasis is on preserving original handwritten content while recovering damaged regions. The research finds application in areas related to historical document digitization and cultural heritage preservation. Following is the review regarding the manuscript.

### Comment 1 — Restoration regions and document-specific importance

The proposed SAGE-Restore framework introduces a selective restoration strategy that distinguishes between regions requiring restoration and those that should remain unchanged. For the same, parameters such as R-Recovery and U-Fidelity are introduced. Do the regions of restoration also indicate the region of interest? Certain parts of these manuscripts are more vital for digitization of documents as compared to others (for instance background). Are these considerations taken into consideration during the restoration process?

**Author response**

The restoration region in this work is determined by whether degradation affects a stroke that needs to be recovered. Intact body-text strokes are also important for document digitization, but they belong to the regions that should be preserved. For example, when a stroke is partially occluded by ink-like interference, the occluded part needs restoration, while the adjacent visible part should be preserved.

We consider stroke structure in both the model and the evaluation. The model takes grayscale, dark-stroke, and edge information as input, estimates local restoration needs through Stroke-Guided Attention, and then uses pixel-level gating to determine where and to what extent the restoration candidate is applied. In the evaluation, U-Fidelity separately computes strokes and background in the keep region, with weights of 0.8 and 0.2, respectively. This weighting penalizes unintended changes to intact strokes more strongly while also evaluating preservation of the paper background.

The original manuscript does not explain the relationship among restoration regions, keep regions, and regions of interest for digitization clearly enough. We will clarify these distinctions in the task definition and metric description, and explain the current treatment of body-text strokes and background. We will further explain that annotations, seals, and other content may require separately defined preservation priorities.

**Changes made in the manuscript**

[The source response states that the task definition and metric description will clarify these distinctions and discuss preservation priorities for annotations, seals, and other content. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 2 — Disadvantages of not using manually annotated masks

The Stroke-Guided Attention mechanism and pixel-level gating provide a useful approach for controlling restoration intensity while maintaining original manuscript characteristics. Avoiding manually annotated degradation masks during inference may enhance its practical applicability. However, it would be interesting to note the disadvantages of not using the manually annotated mask. A discussion is required in this regard.

**Author response**

At inference time, SAGE-Restore receives only the degraded page. The model first estimates patch-level restoration needs from stroke and spatial cues, and then refines the patch-level prediction into a pixel-level soft gate. The degradation masks used for training and quantitative evaluation are saved by the data-generation procedure. The original manuscript does not clearly distinguish the use of masks in training, evaluation, and inference; we will add this explanation to the method and experimental settings.

Without manual masks, errors in degradation localization directly affect restoration. A false negative may leave a target stroke damaged, while a false positive may cause the candidate result to overwrite an intact stroke. Both types of errors may occur for stains that resemble genuine handwriting or for severely broken strokes with very limited context. The experiments include 26 blank-region text-like-interference samples and 4 samples without added interference to examine whether the model makes unnecessary changes when no target stroke needs restoration. We will add the purpose of this design and explain which over-restoration risks can be reduced when manual localization is reliable.

**Changes made in the manuscript**

[The source response states that mask usage in training, evaluation, and inference will be distinguished, and that false-negative and false-positive localization errors will be discussed. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 3 — Blind-Omni results and variation in metric behavior

For the Blind Omni case, it can be observed (Table 2) that R-Rec value is the worst and U-Fid is the highest. Also NIQE value is also the best amongst those under consideration. A detailed analysis is required in this regard. How such variation in parametric behavior is avoided in the case of SAGE.

**Author response**

In Table 2, Blind-Omni obtains a U-Fidelity of 0.993, an NIQE of 3.93, and an R-Recovery of 0.033. The local examples in Fig. 3 show that Blind-Omni largely preserves the input image, while the damaged strokes remain unrecovered. This behavior is consistent with the meanings of the three metrics. U-Fidelity measures changes in regions that should be preserved, so an output close to the input can obtain a high fidelity score. NIQE measures overall image quality and does not use a paired reference page to determine whether a particular stroke has been completed. R-Recovery reflects the recovery gain in target regions relative to the reference and includes the fidelity weighting.

SAGE-Restore estimates restoration locations through Stroke-Guided Attention and restricts where the candidate result is applied through pixel-level gating. On the same test set, it obtains an R-Recovery of 0.463, a U-Fidelity of 0.968, an RFS of 0.626, and an NIQE of 4.06. Although its fidelity score is slightly lower than Blind-Omni's, it achieves a larger recovery gain in target regions and the highest composite score in the table. We will revise the explanation of Table 2 and combine it with Fig. 3 to explain why the metrics produce different rankings and what restoration behavior those rankings represent.

**Changes made in the manuscript**

[The source response states that the explanation of Table 2 will be revised and discussed together with Fig. 3. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 4 — Contributions of network modules and parameters

With reference to the SAGE restore framework, it would be worth investigating, the different factors / parameters / modules of the network on which the performance is dependent. The impact of each of these on the final performance also needs analysis and what are the provisions in the framework that ensure that each of these parameters / modules deliver optimum performance.

**Author response**

We conducted paired ablation experiments on Stroke-Guided Attention (SGA) and pixel-level gating, as reported in Table 3. When pixel-level gating is retained, adding SGA increases R-Recovery from 0.405 to 0.463. When SGA is retained, adding pixel-level gating increases U-Fidelity from 0.925 to 0.968. When both components are removed, RFS is 0.472, whereas the full model obtains 0.626. Under the current configuration, these comparisons show that SGA helps improve weighted restoration performance and pixel-level gating helps reduce unintended modifications in intact regions.

In the design, structural and spatial cues help SGA identify patches that may require restoration. The gate-conditioned decoder uses this assessment to generate candidate residuals, and pixel-level gating controls where and to what extent those residuals are applied. Overlapping patches are combined using Hann-window weighted blending to reduce seams at patch boundaries. We will clarify the roles of the modules and the scope of the current ablation evidence. The independent benefits of the remaining modules and hyperparameter sensitivity still require further validation.

**Changes made in the manuscript**

[The source response states that the module roles and the scope of the current ablation evidence will be clarified. Independent benefits of the remaining modules and hyperparameter sensitivity are identified as requiring further validation. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 5 — Application-dependent trade-off and worst-case scenarios

The comparison with Blind-Omni and GSDM demonstrates the advantage of balancing restoration and content preservation rather than optimizing either objective independently. However, it needs to be clear as to the exact implication of the balancing keeping in mind the different applications. The worst case scenarios also need deliberation. Can restoration be avoided for content preservation? Or can content preservation / enhancement be done without restoration?

**Author response**

Yes. The appropriate trade-off depends on the intended use. For archival digitization, where preserving the original appearance is the priority, the original scan can be retained and automatic stroke completion can be avoided in regions where the damage cannot be identified reliably. For a reading or human-interpretation copy, restoration candidates can be generated for local damage when sufficient context is available, while the original scan is retained for comparison. If the goal is only to improve visibility, display enhancement such as contrast adjustment can be applied to a reading copy without reconstructing missing strokes.

The soft gate in SAGE-Restore provides a mechanism for local trade-offs. When the gate value is close to zero, the output remains close to the input. As the gate value increases, the proportion of the candidate restoration applied at that location increases. In Table 2, Blind-Omni behaves more conservatively, whereas GSDM achieves stronger local recovery but lower fidelity in intact regions. SAGE-Restore obtains a higher composite score under the current test conditions. The processing strategy can still be selected according to the purpose of the archive.

The original manuscript does not sufficiently discuss the worst-case scenario. When contextual evidence is insufficient, an automatically completed stroke may look plausible but change the character shape. For such regions, preserving the existing record can avoid presenting a model inference as original handwriting. We will add these application conditions and failure cases to the discussion.

**Changes made in the manuscript**

[The source response states that application conditions and failure cases will be added to the discussion. Insert the final section, page, and line numbers after the manuscript revision is complete.]

### Comment 6 — Validation on diverse manuscripts and expert assessment

Although the results indicate the potential of the proposed approach, validation on larger and more diverse historical manuscript datasets is necessary. The robustness of the framework to severe stroke loss, overlapping characters, ink fading, stains, and different writing styles should be investigated. The reliability of the proposed evaluation metrics, particularly their correlation with expert assessments of historical manuscript restoration, also deserves further examination.

**Author response**

The current experiments use a Manchu dataset split at the source-page level. Testing on unseen pages includes synthetic occlusions in text regions, text-like interference in blank regions, and samples without added interference. This design examines whether the model can restore target regions and preserve existing content under controlled conditions. The original manuscript does not clearly state the scope of validation. We will clarify in the discussion that severe stroke loss, overlapping characters, ink fading, stains, different writing styles, and larger collections from independent manuscript sources still require further validation.

The evaluation metrics are based on regional pixel errors. They can quantify restoration gains and unintended modifications, but their sensitivity to structural errors such as stroke connectivity is limited. A wrongly connected stroke, a missing stroke, or an added stroke may affect only a small number of pixels while changing the character shape. We will add this limitation. In future work, we will ask experts familiar with Manchu to separately assess whether damaged strokes have been correctly restored and whether intact strokes have been unintentionally modified, and then examine the consistency between these judgments and the regional metrics.

**Changes made in the manuscript**

[The source response states that the validation scope and limitations of pixel-based metrics will be clarified. Expert assessment is described as future work, not as a completed experiment. Insert the final section, page, and line numbers after the manuscript revision is complete.]

---

## Summary of Reviewer Responses and Pending Manuscript Revisions

This summary records the responses and proposed manuscript actions described in the supplied Chinese response document. It does not assert that the revisions have already been completed.

| Reviewer | Comment | Response / proposed action recorded in the source response |
|---|---|---|
| Reviewer 1 | Fidelity-aware metric limitations | No corresponding author response was found in the supplied Chinese response document. |
| Reviewer 1 | Whether test degradations are real or synthetic | No corresponding author response was found in the supplied Chinese response document. |
| Reviewer 2 | Dataset composition, split, references, and masks | Clarify full-page sample counts, source-page-level split, 512 × 512 training crops, paired references, saved interference masks, labels, and test-set composition. |
| Reviewer 2 | RR / RFS interpretation and computation | Report unweighted local recovery; clarify metric computation order, RGB normalization, error aggregation, and sample handling. |
| Reviewer 2 | Baseline selection and inference settings | Clarify comparator selection, pretrained weights, adaptation data, input/inference settings, weight identifiers, and output alignment. |
| Reviewer 2 | Training schedule and losses | Add the training schedule, seven loss terms, their weights, and the internal gating-loss coefficients. |
| Reviewer 2 | Stroke fidelity and expert assessment | Discuss structural errors that pixel metrics may miss; plan a small-scale blind expert assessment as future work. |
| Reviewer 2 | PSNR consistency | Correct 26.080 dB to 26.077 dB and make the displayed precision consistent. |
| Reviewer 3 | Pipeline complexity | Explain the functional roles of restoration assessment, candidate generation, pixel-level gating, and Hann-window blending; clarify the scope of ablations. |
| Reviewer 3 | Generalization | Scope current evidence to unseen Manchu source pages under the tested degradations; identify independent-source and public-dataset validation as future work. |
| Reviewer 3 | Synthetic degradations | Clarify that the manuscript pages are from Manchu manuscripts while the experimental occlusions/interference are programmatically generated; state that natural damage still needs validation. |
| Reviewer 4 | Restoration regions and regions of interest | Clarify restoration/keep regions, stroke/background weights (0.8/0.2), and preservation priorities for annotations and seals. |
| Reviewer 4 | No manually annotated masks at inference | Clarify mask use in training/evaluation/inference and discuss false-negative and false-positive localization errors. |
| Reviewer 4 | Blind-Omni metric behavior | Explain the U-Fidelity, NIQE, and R-Recovery behavior and discuss it with Fig. 3. |
| Reviewer 4 | Module contributions | Explain SGA and pixel-level gating ablations; identify remaining module contributions and hyperparameter sensitivity as requiring further validation. |
| Reviewer 4 | Application trade-offs and worst cases | Discuss archival preservation, reading copies, visibility enhancement, and the risk of plausible but incorrect stroke completion. |
| Reviewer 4 | Diverse data and expert assessment | Clarify current validation limits and pixel-metric limitations; identify expert assessment and broader validation as future work. |

---

## Final Remarks

[Complete this section if a final author statement is required.]

---

## Source and Completeness Notes

- The four reviewers' comments and their section numbering are retained from the supplied `author_response_to_reviewers_detailed.md`.
- The author responses are translated from the supplied `SAGE-Restore_中文逐条审稿回复(1).docx`. The Chinese source identifies the corresponding reviewers as Reviewer 5EC3, Reviewer 765A, and Reviewer 5E28; their responses are placed under the matching Reviewer 2, Reviewer 3, and Reviewer 4 comment groups in the review-comments Markdown, based on the matching comment content.
- The Chinese response document contains a baseline inference-settings table and a training-loss table. Both tables are included above with all listed rows and parameter values.
- The Chinese response document does not contain author responses to the two Reviewer 1 weaknesses in the supplied review-comments Markdown. Those two response fields are intentionally left for the authors; no answer has been invented.
- Statements about revisions are kept as planned actions where the source says that revisions “will be added,” “will be clarified,” or “will be corrected.” This document does not claim that those manuscript changes have already been completed.
- The unweighted local-recovery values 0.513 and 0.478 are explicitly approximate values inferred in the source response from rounded Table 2 values. They are not presented as exact newly measured results.
