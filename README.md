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

Dear Reviewers,

We sincerely thank all reviewers for their careful evaluation of our manuscript and for their constructive and insightful comments. We have carefully considered each point. Our point-by-point responses are provided below, together with explanations of the corresponding changes made to the manuscript.

**General response from the authors**

We will address the reviewers’ concerns by clarifying the dataset construction and source-page-level split, explaining the regional evaluation protocol and baseline settings, and discussing the scope and limitations of the current experiments. We will also correct the PSNR value to 26.077 dB. Additional expert assessment and validation on independently sourced or naturally damaged manuscripts are described as future work and are not presented as completed experiments.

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

R-Recovery, U-Fidelity and RFS rely on ground-truth degradation masks (\\(M_R\\)) for regional computation. Such pixel-level damage annotations are unavailable for real-world unlabeled ancient manuscripts. The authors should explicitly discuss this critical limitation: these metrics can only serve as offline benchmark metrics on annotated synthetic/paired datasets and cannot be directly deployed for real cultural-heritage material evaluation.

**Author response**

We agree that the proposed region-based metrics rely on degradation-region annotations and paired reference pages. In our current experiments, the data-generation procedure retains the paired reference page and the pixel-level mask used to introduce the synthetic interference, allowing regional recovery and preservation to be evaluated under controlled conditions. These masks are used for training supervision and quantitative evaluation; they are not provided to SAGE-Restore at inference time. When pixel-level degradation annotations and paired references are unavailable for real historical manuscripts, these metrics cannot be directly computed in the same way. We will clarify this limitation and the scope of the evaluation protocol.

**Changes made in the manuscript**

We will clarify the dependence of the regional metrics on paired references and degradation-region annotations, and distinguish their use in quantitative evaluation from the mask-free inference process.

**2. Ambiguity about dataset degradation nature**

It remains unclear whether the degradations in the Manchu manuscript test set are real historical damages or synthetic simulated artifacts. If most test samples are synthetically degraded, the generalization performance toward real-world heavily corrupted Manchu documents is not well-validated. The authors should clarify data construction details in revision.

**Author response**

The manuscript pages used in the experiments are derived from Manchu manuscripts, whereas the ink-like occlusions and text-like interference introduced in the current experiments are synthetically generated. We use masks with shapes resembling Manchu strokes to create occlusions in text regions and add text-like interference to blank regions. The test set contains 90 text-region synthetic-occlusion samples, 26 blank-region text-like-interference samples, and 4 samples without added interference. Each sample uses the page before the corresponding interference is applied as its paired reference, and the generation procedure records the pixel-level mask. The current experiments evaluate selective restoration under controlled synthetic interference; they do not establish performance on naturally occurring historical damage. We will clarify this distinction.

**Changes made in the manuscript**

We will specify that the manuscript pages are from Manchu sources but the experimental occlusions and text-like interference are synthetically generated. We will also report the test-set composition and clarify the scope of the current validation.

---

# Reviewer 2

## Reviewer's Comments

Preserving valid strokes while repairing damage is a sensible objective for historical Manchu manuscript restoration and is relevant to ICASSP image restoration. SAGE-Restore approaches this through stroke-guided assessment and pixel-level gating. The SGA-by-gating ablation supports both components within the reported evaluation protocol.

The dataset description leaves several basic questions unanswered. Are the 600/120/120 samples pages or crops? How are original pages or document sources separated across splits? How are clean ground truth and degradation masks obtained? The distinction between synthetic and real degradation should be explicit. These details are central to interpreting the regional recovery measurements and training supervision.

The interpretation of RR and RFS also needs care. RR already multiplies local recovery by UF, and RFS subsequently combines RR with UF. Thus, the highest RR does not independently establish the highest local recovery. Please report the uncombined local recovery component and specify per-image versus dataset aggregation, pixel normalization, and handling of empty masks, particularly for clean negatives. Although lambda = 0.8 is given, these other conventions are needed to reproduce the metric.

Comparison fairness also needs clarification. Please give baseline checkpoints, adaptation data, resolution, and relevant inference settings, as well as the definitions and internal parameters of the training sub-losses. The related-work discussion should explain the task and input-condition differences from the closest historical-document restoration methods already cited and justify the comparator selection. A small expert assessment of restored strokes would help check whether the metric gains correspond to faithful character restoration.

The restoration and image-quality references are relevant. The discussion should also account for document-specific local errors when positioning the proposed metrics. Please reconcile PSNR 26.080 in the text with 26.077 in the tables. I remain unconvinced by the main claims until the data provenance, metric interpretation, and baseline protocols are clarified.

## Point-by-Point Response

### Comment 1: Dataset composition, split protocol, and degradation construction

The dataset description leaves several basic questions unanswered. Are the 600/120/120 samples pages or crops? How are original pages or document sources separated across splits? How are clean ground truth and degradation masks obtained? The distinction between synthetic and real degradation should be explicit. These details are central to interpreting the regional recovery measurements and training supervision.

**Author response**

The numbers 600/120/120 refer to full-page samples in the training, validation, and test sets, respectively, corresponding to 70/15/15 distinct source pages. Multiple samples may be generated from one source page, but all variants derived from the same source page are kept in the same split. The 512 × 512 resolution refers to image crops used during training, not the unit used to count dataset samples. For each sample, the page before the corresponding synthetic interference is applied serves as the paired reference. The generation procedure uses masks shaped like Manchu strokes to introduce synthetic occlusions in text regions or adds text-like interference to blank regions, and saves the pixel-level interference mask. Text-region samples provide target-stroke restoration supervision, whereas blank-region interference samples and samples without added interference do not have target-stroke restoration labels. The test set contains 90 text-region occlusion samples, 26 blank-region text-like-interference samples, and 4 samples without added interference. We will clarify these details in the revised manuscript.

**Changes made in the manuscript**

We will clarify the sample unit, training crop size, source-page-level split, paired-reference construction, saved interference masks, target-stroke labels, and test-set composition.

### Comment 2: Interpretation and reproducibility of RR and RFS

The interpretation of RR and RFS also needs care. RR already multiplies local recovery by UF, and RFS subsequently combines RR with UF. Thus, the highest RR does not independently establish the highest local recovery. Please report the uncombined local recovery component and specify per-image versus dataset aggregation, pixel normalization, and handling of empty masks, particularly for clean negatives. Although lambda = 0.8 is given, these other conventions are needed to reproduce the metric.

**Author response**

We agree that the highest R-Recovery value does not, by itself, establish the highest unweighted local recovery. In our evaluation, the local recovery component Rlocal and average U-Fidelity (UF) are first computed at the dataset level, and R-Recovery (RR) is then obtained by multiplying these two quantities. RFS is the harmonic-mean-style combination of RR and UF, and is therefore also affected by fidelity. Using the rounded values in Table 2, the unweighted local recovery can be approximately inferred as 0.513 for GSDM (0.420/0.819) and 0.478 for SAGE-Restore (0.463/0.968). GSDM therefore achieves a larger reduction in pixel error within target regions, whereas SAGE-Restore achieves higher fidelity in regions that should be preserved (0.968 versus 0.819). After fidelity weighting, SAGE-Restore obtains a higher RR (0.463 versus 0.420) and RFS (0.626 versus 0.555). These inferred local-recovery values are approximate because they are calculated from rounded Table 2 values. We will report the unweighted local-recovery component from the final evaluation records and clarify that SAGE-Restore achieves a better recovery–fidelity balance under the current protocol, rather than claiming the highest unweighted local recovery. RGB pixels are normalized to [0, 1]. Local recovery is calculated by aggregating pre-restoration and post-restoration regional errors relative to the paired reference over valid restoration pixels, then computing the relative error reduction. The 90 samples with valid target-stroke restoration regions contribute to local-recovery computation, while all 120 test samples contribute to UF computation. The 26 blank-region interference samples have synthetic interference masks but no target-stroke restoration labels; they are considered together with the 4 clean samples when evaluating unnecessary modifications. We will specify the normalization, aggregation order, and handling of samples without valid target-stroke regions.

**Changes made in the manuscript**

We will report the unweighted local-recovery component from the final evaluation records, explain dataset-level aggregation and RGB normalization, and clarify the treatment of samples without valid target-stroke regions.

### Comment 3: Fairness and reproducibility of baseline comparisons

Comparison fairness also needs clarification. Please give baseline checkpoints, adaptation data, resolution, and relevant inference settings, as well as the definitions and internal parameters of the training sub-losses.

**Author response**

We selected Blind-Omni as a representative blind image inpainting method, GSDM as a text-image restoration method, and DiffBIR and HYPIR as general image-restoration methods. All four baselines use their official implementations and the pretrained weights provided or specified by their respective projects; none is fine-tuned on the Manchu training set. SAGE-Restore is trained using our Manchu training set. Each method uses its applicable inference configuration, and its output is aligned with the corresponding reference page before scoring. Blind-Omni: the degraded image is directly fed into the official pretrained model. GSDM: the official structure-prediction and restoration modules are used; structural guidance is predicted from the degraded input; input resolution is 64 × 256 (height × width), with one sampling step and no ground-truth degradation mask at inference. DiffBIR: official v2.1 denoising mode, 1× scale, LLaVA-generated captions, cfg_scale=8, noise_aug=0; cleaning tile size 256/stride 128; VAE tile size 256; diffusion tile size 512/stride 256. HYPIR: official weights based on Stable Diffusion 2.1 Base; LoRA rank 256; model_t and coeff_t both 200; 4× upscaling, tile size 512, stride 256, random seed 231; output resized to reference-page dimensions before evaluation. SAGE-Restore is trained for 30 epochs, with the encoder frozen for the first 3 epochs, using 512 × 512 crops, batch size 1, and 4 gradient-accumulation steps. Its seven loss weights are 1, 5, 2, 5, 2, 1, and 0.5: gating; final-output recovery on the target region; candidate-output recovery on the target region; final-output preservation on the keep region; candidate-output preservation on the keep region; edge loss; and whole-image L1 loss. The candidate image is the decoded restoration result before pixel-level gating and input fusion. Within the gating loss, patch-level focal BCE, patch-level Tversky, and pixel-level focal BCE have coefficients 1, 0.5, and 0.5. Focal BCE uses gamma=2.0; Tversky uses alpha=0.7 and beta=0.3 for false positives and false negatives; the structure-weighted recovery term uses weights 4 for dark pixels and 2 for target edges. We will add these settings to the manuscript.

**Changes made in the manuscript**

We will add the baseline selection rationale, pretrained-weight and adaptation information, inference configurations, output-alignment procedure, and the definitions and weights of the seven training-loss terms.

### Comment 4: Related work and comparator selection

The related-work discussion should explain the task and input-condition differences from the closest historical-document restoration methods already cited and justify the comparator selection.

**Author response**

We selected Blind-Omni and GSDM to represent blind image inpainting and text-image restoration, respectively, and DiffBIR and HYPIR to represent general image restoration. For related historical-document restoration methods, the task and input conditions should also be distinguished. For example, the cited DiffHDR restoration procedure uses the content and location of the character to be repaired, whereas SAGE-Restore performs blind inference using only the degraded page. We will clarify this difference in the revised manuscript.

**Changes made in the manuscript**

We will explain the rationale for selecting the four baselines and clarify the difference between methods that use character content/location information and the blind inference setting of SAGE-Restore.

### Comment 5: Expert assessment of restored strokes

A small expert assessment of restored strokes would help check whether the metric gains correspond to faithful character restoration.

**Author response**

The current region-based metrics measure pixel-error reduction in target regions and content preservation in regions that should remain unchanged. However, for Manchu characters, errors such as a missing stroke segment, an incorrect connection between strokes, or an added stroke may affect only a small number of pixels while changing the stroke structure. Improvements in pixel-based metrics therefore provide only one aspect of evidence about restoration quality. As further validation, we plan a small-scale blinded expert assessment. The same local regions from the same samples will be presented with method names hidden. Evaluators familiar with Manchu will separately judge whether damaged strokes have been correctly restored and whether intact strokes have been unintentionally modified. An “unable to judge” option will also be provided. We will then compare expert judgments with local recovery, U-Fidelity, and RFS. This assessment has not yet been completed.

**Changes made in the manuscript**

We will discuss the limitations of pixel-based metrics for character-level stroke fidelity and describe the proposed expert assessment as future validation, not as a completed experiment.

### Comment 6: Document-specific local errors and metric positioning

The restoration and image-quality references are relevant. The discussion should also account for document-specific local errors when positioning the proposed metrics.

**Author response**

The proposed regional metrics quantify pixel-error reduction in target regions and unintended modifications in regions that should be preserved. However, document-specific structural errors require additional consideration. A missing stroke segment, an incorrect connection between strokes, or an added stroke may affect relatively few pixels while changing the character structure. Pixel-based metric improvements alone cannot fully establish character-level correctness. We will clarify this limitation and the need to consider stroke-level fidelity when interpreting the proposed metrics.

**Changes made in the manuscript**

We will discuss document-specific structural errors and clarify that the proposed metrics evaluate regional recovery and preservation, but do not by themselves fully establish character-level correctness.

### Comment 7: PSNR numerical inconsistency

Please reconcile PSNR 26.080 in the text with 26.077 in the tables.

**Author response**

Thank you for pointing out this numerical inconsistency. We have confirmed that the final PSNR value of SAGE-Restore is 26.077 dB, consistent with Tables 2 and 3. We will correct 26.080 dB in the main text to 26.077 dB and make the value consistent throughout the manuscript.

**Changes made in the manuscript**

We will replace 26.080 dB with 26.077 dB in the main text and ensure consistency with the tables.

### Comment 8: Overall concerns about the main claims

I remain unconvinced by the main claims until the data provenance, metric interpretation, and baseline protocols are clarified.

**Author response**

We appreciate this concern. We will clarify the full-page sample counts, source-page-level split, paired-reference and synthetic-mask construction, and the composition of the test set. We will also explain the relationship between the unweighted local-recovery component, U-Fidelity, R-Recovery, and RFS, including the aggregation and pixel-normalization procedures. In addition, we will provide the baseline inference settings, training-loss definitions, and the rationale for the selected comparison methods. We will revise the discussion so that the conclusions reflect the evidence available under the current evaluation protocol.

**Changes made in the manuscript**

We will revise the dataset, evaluation, baseline, and discussion sections to address data provenance, metric interpretation, and baseline protocols, and make the scope of the experimental evidence explicit.

---

# Reviewer 3

## Reviewer's Comments

This paper proposes SAGE-Restore, a risk-aware selective restoration framework for historical Manchu manuscripts. The authors correctly identify the "over-restoration" problem in blind inpainting models and introduce a fidelity-aware evaluation protocol (R-Recovery, U-Fidelity, RFS) to measure the balance between restoration and preservation.

### Weaknesses

**1. Over-complicated Pipeline**

The proposed framework seems quite heavy. It requires an encoder, a feature addition module, a gate-conditioned decoder, a patch-level repair head, a pixel-level refinement (with a separate gate head and bilinear upsampling), and final Hann blending. For a conference paper, this feels like stacking too many engineering tricks to solve a single problem.

**Author response**

The framework follows three functional stages: assessing where restoration is needed, generating a restoration candidate, and deciding where the candidate should be applied at the pixel level. The encoder and patch-level prediction head use stroke-structure information to estimate restoration needs. The patch-level probabilities are mapped into the feature space and added to the encoder features to provide spatial conditioning to the decoder. The decoder then generates a candidate residual. Pixel-level gating upsamples the coarse restoration assessment and refines its boundaries using grayscale information from the input, thereby controlling where the candidate residual is applied. Hann-window blending combines overlapping tiles during full-page inference and reduces tile-boundary artifacts. Table 3 provides paired ablations of the two core components. When pixel-level gating is retained, adding SGA increases R-Recovery from 0.405 to 0.463. When SGA is retained, adding pixel-level gating increases U-Fidelity from 0.925 to 0.968. These comparisons support the contributions of SGA and pixel-level gating under the current configuration. The current ablation results do not separately quantify the independent benefits or computational costs of every remaining implementation step. We will clarify the functional roles of the components and the scope of the ablation evidence.

**Changes made in the manuscript**

We will clarify the relationship among restoration assessment, candidate generation, and pixel-level fusion, and explain the paired ablation results for SGA and pixel-level gating. We will not imply that every implementation step has been independently validated by ablation.

**2. Limited Generalization (Single Dataset)**

All experiments are conducted on a single, custom-built Manchu manuscript dataset. Historical documents have massive variations (e.g., Latin, Chinese, Arabic scripts, different paper textures). Without validating on at least one public historical document dataset (e.g., DIBCO or other manuscript datasets), the claim of generalizability is weak.

**Author response**

This work focuses on selective restoration of Manchu manuscripts. The specific challenge is whether a model can restore target regions while protecting original handwriting when interfering patterns resemble Manchu strokes. We construct degradations using masks with Manchu-stroke-like shapes and split the training, validation, and test sets at the source-page level. All variants derived from the same source page are kept in the same split. The current results support selective restoration on unseen Manchu source pages under the degradation settings used in this study. They do not establish cross-source generalization to independent manuscript collections, transfer to other writing systems, or robustness to different paper conditions. We will clarify the scope of the current results and state that validation on independently sourced Manchu manuscripts and public historical-document datasets remains future work.

**Changes made in the manuscript**

We will narrow the generalization claims to unseen Manchu source pages under the current degradation setting, and identify cross-source, cross-script, and cross-paper-condition validation as future work.

**3. Reliance on Synthetic Degradations**

The paper mentions the test set includes ink occlusions and text-like degradations. Are these real degradations or synthetically generated? If they are synthetic (e.g., generated masks), the performance might not translate well to real-world historical damages, which are often much more complex.

**Author response**

The manuscript pages used in testing are derived from Manchu manuscripts, but the ink-like occlusions and text-like interference introduced in the experiments are generated programmatically. We use masks with shapes resembling Manchu strokes to create occlusions in text regions and add text-like interference to blank regions. The test set contains 90 samples with synthetic occlusions in text regions, 26 samples with text-like interference in blank regions, and 4 samples without added interference. Each sample is paired with the page before the corresponding interference is applied, and the generation procedure records the locations of the introduced interference. This protocol evaluates restoration and preservation under controlled synthetic interference with paired references and known interference locations. Naturally occurring historical damage, such as fading, ink bleeding, stains, and paper deterioration, has not yet been validated by the current experiments and requires further evaluation on real damaged pages.

**Changes made in the manuscript**

We will distinguish the provenance of the manuscript pages from the synthetic generation of the experimental degradations, report the test-set composition, and acknowledge that naturally occurring historical damage remains to be validated.

---

# Reviewer 4

## Reviewer's Comments

The paper addresses the restoration problem of historical Manchu manuscripts, where damaged strokes, limited annotated data, and unknown degradation regions make automated restoration difficult. The emphasis is on preserving original handwritten content while recovering damaged regions. The research finds application in areas related to historical document digitization and cultural heritage preservation. Following is the review regarding the manuscript.

### Comment 1: Restoration regions and document-specific importance

The proposed SAGE-Restore framework introduces a selective restoration strategy that distinguishes between regions requiring restoration and those that should remain unchanged. For the same, parameters such as R-Recovery and U-Fidelity are introduced. Do the regions of restoration also indicate the region of interest? Certain parts of these manuscripts are more vital for digitization of documents as compared to others (for instance background). Are these considerations taken into consideration during the restoration process?

**Author response**

The restoration region in our task is determined by whether degradation affects a stroke that needs to be recovered. Intact body-text strokes are also important for document digitization, but they belong to the regions that should be preserved rather than restored. For example, when a stroke is partially occluded by ink-like interference, the occluded part is a restoration target, while the adjacent visible part should remain unchanged. Stroke structure is considered in both the model and the evaluation. The model takes grayscale, dark-stroke, and edge information as input, uses Stroke-Guided Attention to estimate local restoration needs, and then uses pixel-level gating to determine where and to what extent the restoration candidate is applied. In evaluation, U-Fidelity separately accounts for strokes and background in the keep region, with weights of 0.8 and 0.2, respectively. This weighting penalizes unintended changes to intact strokes more strongly while also assessing preservation of the paper background. We will clarify the distinction among restoration regions, keep regions, and regions of interest for digitization, and explain that annotations, seals, and other document elements may require separately defined preservation priorities.

**Changes made in the manuscript**

We will clarify the definitions of restoration regions and keep regions, explain the 0.8/0.2 stroke/background weighting in U-Fidelity, and discuss preservation priorities for annotations, seals, and other document elements.

### Comment 2: Disadvantages of not using manually annotated masks

The Stroke-Guided Attention mechanism and pixel-level gating provide a useful approach for controlling restoration intensity while maintaining original manuscript characteristics. Avoiding manually annotated degradation masks during inference may enhance its practical applicability. However, it would be interesting to note the disadvantages of not using the manually annotated mask. A discussion is required in this regard.

**Author response**

At inference time, SAGE-Restore receives only the degraded page. The model first estimates patch-level restoration needs from stroke and spatial cues, and then refines the patch-level prediction into a pixel-level soft gate. The degradation masks used for training and quantitative evaluation are saved by the data-generation procedure; they are not supplied to the model during inference. Avoiding manual masks also means that errors in automatic degradation localization directly affect restoration. A false negative may leave a damaged target stroke unrecovered, while a false positive may allow the candidate restoration to modify an intact stroke. Both types of errors may occur for stains that resemble genuine handwriting or for severely broken strokes with very limited context. The test set includes 26 blank-region text-like-interference samples and 4 samples without added interference to examine whether the model makes unnecessary changes when no target stroke needs restoration. We will clarify the different roles of masks and discuss the potential effect of localization errors.

**Changes made in the manuscript**

We will distinguish mask usage in training, evaluation, and inference, and discuss false-negative and false-positive localization errors as limitations of mask-free inference.

### Comment 3: Blind Omni results and variation in parametric behavior

For the Blind Omni case, it can be observed (Table 2) that R-Rec value is the worst and U-Fid is the highest. Also NIQE value is also the best amongst those under consideration. A detailed analysis is required in this regard. How such variation in parametric behavior is avoided in the case of SAGE.

**Author response**

In Table 2, Blind-Omni obtains a U-Fidelity of 0.993 and a NIQE score of 3.93, but its R-Recovery is only 0.033. The qualitative examples in Fig. 3 show that Blind-Omni largely preserves the input image, while the damaged strokes remain unrecovered. This behavior is consistent with the meanings of the three metrics. U-Fidelity measures changes in regions that should be preserved, so an output close to the input can obtain a high fidelity score. NIQE measures overall image quality without using a paired reference page to determine whether a particular stroke has been restored. R-Recovery, in contrast, reflects the recovery gain in target regions relative to the reference and includes the fidelity weighting. SAGE-Restore estimates restoration locations through Stroke-Guided Attention and restricts the application of candidate restoration through pixel-level gating. On the same test set, it obtains an R-Recovery of 0.463, U-Fidelity of 0.968, RFS of 0.626, and NIQE of 4.06. Although its fidelity score is slightly lower than that of Blind-Omni, it achieves a much larger recovery gain in target regions and the highest composite RFS in Table 2. We will revise the explanation of Table 2 and discuss Fig. 3 to clarify the different metric rankings.

**Changes made in the manuscript**

We will analyze the Blind-Omni results using the definitions of U-Fidelity, NIQE, and R-Recovery, and interpret the quantitative results together with the qualitative examples in Fig. 3.

### Comment 4: Contribution of network factors, parameters, and modules

With reference to the SAGE restore framework, it would be worth investigating, the different factors / parameters / modules of the network on which the performance is dependent. The impact of each of these on the final performance also needs analysis and what are the provisions in the framework that ensure that each of these parameters / modules deliver optimum performance.

**Author response**

We conducted paired ablation experiments on Stroke-Guided Attention (SGA) and pixel-level gating, as reported in Table 3. When pixel-level gating is retained, adding SGA increases R-Recovery from 0.405 to 0.463. When SGA is retained, adding pixel-level gating increases U-Fidelity from 0.925 to 0.968. When both components are removed, RFS is 0.472, whereas the full model obtains 0.626. Under the current configuration, these comparisons indicate that SGA contributes to improved weighted recovery behavior and pixel-level gating helps reduce unintended modifications in intact regions. Structural and spatial cues help SGA identify patches that may require restoration. The gate-conditioned decoder uses this assessment to generate candidate residuals, and pixel-level gating controls where and to what extent those residuals are applied. Overlapping patches are combined using Hann-window weighted blending to reduce seams at patch boundaries. We will clarify the division of responsibilities among the modules and the scope of the current ablation evidence. The independent benefits of the remaining modules and hyperparameter sensitivity have not yet been fully evaluated.

**Changes made in the manuscript**

We will explain the roles of SGA, candidate generation, pixel-level gating, and Hann-window blending, and clarify what is and is not demonstrated by the current ablation experiments.

### Comment 5: Interpretation and practical implications of balancing restoration and preservation

The comparison with Blind-Omni and GSDM demonstrates the advantage of balancing restoration and content preservation rather than optimizing either objective independently. However, it needs to be clear as to the exact implication of the balancing keeping in mind the different applications. The worst case scenarios also need deliberation. Can restoration be avoided for content preservation? Or can content preservation / enhancement be done without restoration?

**Author response**

Yes. The appropriate trade-off depends on the intended use. For archival digitization, where preserving the original appearance is the priority, the original scan can be retained and automatic stroke completion can be avoided in regions where the damage cannot be identified reliably. For a reading or human-interpretation copy, restoration candidates may be generated for local damage when sufficient context is available, while the original scan is retained for comparison. If the goal is only to improve visibility, display enhancement, such as contrast adjustment, can be applied to a reading copy without reconstructing missing strokes. The soft gate in SAGE-Restore provides a mechanism for local trade-offs. When the gate value is close to zero, the output remains close to the input. As the gate value increases, a larger proportion of the candidate restoration is applied at that location. In Table 2, Blind-Omni behaves more conservatively, whereas GSDM achieves stronger local recovery but lower fidelity in intact regions. Under the current test conditions, SAGE-Restore obtains a higher composite score. When contextual evidence is insufficient, an automatically completed stroke may look plausible but alter the character shape. For such regions, preserving the existing record can avoid presenting a model inference as an original handwritten stroke. We will add these application conditions and failure cases to the discussion.

**Changes made in the manuscript**

We will discuss the application-dependent trade-off among archival preservation, reading/interpretation, and visibility enhancement, and add the failure case in which insufficient context may lead to plausible but incorrect stroke completion.

### Comment 6: Validation on diverse manuscript data and reliability of evaluation metrics

Although the results indicate the potential of the proposed approach, validation on larger and more diverse historical manuscript datasets is necessary. The robustness of the framework to severe stroke loss, overlapping characters, ink fading, stains, and different writing styles should be investigated. The reliability of the proposed evaluation metrics, particularly their correlation with expert assessments of historical manuscript restoration, also deserves further examination.

**Author response**

The current experiments use a Manchu dataset split at the source-page level. Testing on unseen pages includes synthetic occlusions in text regions, text-like interference in blank regions, and samples without added interference. This design examines whether the model can recover target regions while preserving existing content under controlled conditions. Severe stroke loss, overlapping characters, ink fading, stains, different writing styles, and larger collections from independent manuscript sources have not yet been comprehensively validated. These conditions require further investigation on additional and, where possible, naturally damaged manuscript pages. The proposed metrics are based on regional pixel errors. They quantify recovery gains and unintended modifications, but their sensitivity to structural errors such as stroke connectivity is limited. A missing stroke segment, an incorrect connection, or an added stroke may affect only a small number of pixels while changing the character shape. We will add this limitation to the discussion. As further work, we plan to ask experts familiar with Manchu to assess separately whether damaged strokes have been correctly restored and whether intact strokes have been unintentionally modified, and then examine the consistency between these judgments and the region-based metrics. This expert assessment has not yet been completed.

**Changes made in the manuscript**

We will state the current validation scope, acknowledge the limitations of pixel-based metrics for character-structural errors, and describe expert assessment and independent-source validation as future work rather than completed experiments.

---

# Summary of Revisions

Complete this table after all responses and manuscript revisions have been finalized.

| No. | Reviewer | Comment / issue | Action taken | Manuscript location |
|---:|---|---|---|---|
| 1 | Reviewer 1 | Evaluation-metric limitations | Clarify paired-reference and degradation-mask requirements and the scope of the metrics | To be specified in the revised manuscript |
| 2 | Reviewer 1 | Nature of dataset degradations | Clarify synthetic interference construction and test-set composition | To be specified in the revised manuscript |
| 3 | Reviewer 2 | Dataset composition and provenance | Clarify full-page sample counts, source-page split, references, and masks | To be specified in the revised manuscript |
| 4 | Reviewer 2 | RR / RFS interpretation and reproducibility | Explain unweighted local recovery, aggregation, normalization, and empty-region handling | To be specified in the revised manuscript |
| 5 | Reviewer 2 | Baseline comparison protocols | Add baseline settings, training schedule, and seven loss weights | To be specified in the revised manuscript |
| 6 | Reviewer 2 | Expert assessment and metric positioning | Discuss character-level metric limitations and planned expert assessment | To be specified in the revised manuscript |
| 7 | Reviewer 2 | PSNR consistency | Correct PSNR to 26.077 dB | To be specified in the revised manuscript |
| 8 | Reviewer 3 | Pipeline complexity | Explain component roles and paired SGA/gating ablations | To be specified in the revised manuscript |
| 9 | Reviewer 3 | Generalization beyond one dataset | Limit claims to unseen Manchu source pages under the current setting | To be specified in the revised manuscript |
| 10 | Reviewer 3 | Synthetic versus real degradations | Clarify synthetic degradations and the need for natural-damage validation | To be specified in the revised manuscript |
| 11 | Reviewer 4 | Restoration regions and regions of interest | Clarify restoration/keep regions and stroke/background weighting | To be specified in the revised manuscript |
| 12 | Reviewer 4 | No manually annotated masks | Discuss mask-free localization errors | To be specified in the revised manuscript |
| 13 | Reviewer 4 | Blind Omni metric behavior | Explain metric behavior using Table 2 and Fig. 3 | To be specified in the revised manuscript |
| 14 | Reviewer 4 | Module and parameter analysis | Clarify module roles and limits of current ablations | To be specified in the revised manuscript |
| 15 | Reviewer 4 | Restoration-preservation trade-off | Discuss application-dependent trade-offs and worst-case errors | To be specified in the revised manuscript |
| 16 | Reviewer 4 | Robustness and expert validation | State validation limits and planned expert assessment | To be specified in the revised manuscript |
---

## Final Remarks

We again thank the reviewers for their thoughtful comments and constructive suggestions. We believe that addressing these concerns will improve the clarity, rigor, and practical relevance of the manuscript.

**Final response from the authors**

We thank the reviewers again for their constructive feedback. The revisions described above clarify the evidence, experimental settings, and limitations of the current work.

---

## Notes for Completing This Document

- Keep each reviewer's original comment intact and place the response immediately below it.
- Respond to every substantive concern. If several concerns are closely related, they may be cross-referenced, but each should still receive a clear answer.
- Be specific about what was changed. Include section, page, and line numbers in the revised manuscript wherever possible.
- If no change is made, explain the technical reason respectfully and directly.
- Do not claim that an experiment, analysis, or revision has been completed unless it has actually been done.
- Before sharing this file publicly, check the conference's confidentiality rules and remove any information that should not be disclosed.
