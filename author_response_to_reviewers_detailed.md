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

[Write your general response here.]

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

[Write your response here.]

**Changes made in the manuscript**

[Describe the corresponding revision and provide section, page, and line numbers.]

**2. Ambiguity about dataset degradation nature**

It remains unclear whether the degradations in the Manchu manuscript test set are real historical damages or synthetic simulated artifacts. If most test samples are synthetically degraded, the generalization performance toward real-world heavily corrupted Manchu documents is not well-validated. The authors should clarify data construction details in revision.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe the corresponding revision and provide section, page, and line numbers.]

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

[Write your response here.]

**Changes made in the manuscript**

[Describe the dataset clarification and provide section, page, and line numbers.]

### Comment 2: Interpretation and reproducibility of RR and RFS

The interpretation of RR and RFS also needs care. RR already multiplies local recovery by UF, and RFS subsequently combines RR with UF. Thus, the highest RR does not independently establish the highest local recovery. Please report the uncombined local recovery component and specify per-image versus dataset aggregation, pixel normalization, and handling of empty masks, particularly for clean negatives. Although lambda = 0.8 is given, these other conventions are needed to reproduce the metric.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe the metric clarification, additional results, and implementation details; provide section, page, and line numbers.]

### Comment 3: Fairness and reproducibility of baseline comparisons

Comparison fairness also needs clarification. Please give baseline checkpoints, adaptation data, resolution, and relevant inference settings, as well as the definitions and internal parameters of the training sub-losses.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe the added baseline, adaptation, inference, and loss-function details; provide section, page, and line numbers.]

### Comment 4: Related work and comparator selection

The related-work discussion should explain the task and input-condition differences from the closest historical-document restoration methods already cited and justify the comparator selection.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe the revision to related work and the justification of comparator selection; provide section, page, and line numbers.]

### Comment 5: Expert assessment of restored strokes

A small expert assessment of restored strokes would help check whether the metric gains correspond to faithful character restoration.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe any expert assessment, analysis, or limitation discussion; provide section, page, and line numbers.]

### Comment 6: Document-specific local errors and metric positioning

The restoration and image-quality references are relevant. The discussion should also account for document-specific local errors when positioning the proposed metrics.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe how document-specific local errors and the scope of the proposed metrics are discussed; provide section, page, and line numbers.]

### Comment 7: PSNR numerical inconsistency

Please reconcile PSNR 26.080 in the text with 26.077 in the tables.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[State the verified value and identify all corrected locations.]

### Comment 8: Overall concerns about the main claims

I remain unconvinced by the main claims until the data provenance, metric interpretation, and baseline protocols are clarified.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Summarize the revisions addressing data provenance, metric interpretation, and baseline protocols; provide section, page, and line numbers.]

---

# Reviewer 3

## Reviewer's Comments

This paper proposes SAGE-Restore, a risk-aware selective restoration framework for historical Manchu manuscripts. The authors correctly identify the "over-restoration" problem in blind inpainting models and introduce a fidelity-aware evaluation protocol (R-Recovery, U-Fidelity, RFS) to measure the balance between restoration and preservation.

### Weaknesses

**1. Over-complicated Pipeline**

The proposed framework seems quite heavy. It requires an encoder, a feature addition module, a gate-conditioned decoder, a patch-level repair head, a pixel-level refinement (with a separate gate head and bilinear upsampling), and final Hann blending. For a conference paper, this feels like stacking too many engineering tricks to solve a single problem.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe the response, clarification, ablation, or simplification and provide section, page, and line numbers.]

**2. Limited Generalization (Single Dataset)**

All experiments are conducted on a single, custom-built Manchu manuscript dataset. Historical documents have massive variations (e.g., Latin, Chinese, Arabic scripts, different paper textures). Without validating on at least one public historical document dataset (e.g., DIBCO or other manuscript datasets), the claim of generalizability is weak.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe any additional cross-dataset validation or a more carefully scoped discussion of generalization; provide section, page, and line numbers.]

**3. Reliance on Synthetic Degradations**

The paper mentions the test set includes ink occlusions and text-like degradations. Are these real degradations or synthetically generated? If they are synthetic (e.g., generated masks), the performance might not translate well to real-world historical damages, which are often much more complex.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Clarify the origin and construction of the degradations and discuss the implications for real-world generalization; provide section, page, and line numbers.]

---

# Reviewer 4

## Reviewer's Comments

The paper addresses the restoration problem of historical Manchu manuscripts, where damaged strokes, limited annotated data, and unknown degradation regions make automated restoration difficult. The emphasis is on preserving original handwritten content while recovering damaged regions. The research finds application in areas related to historical document digitization and cultural heritage preservation. Following is the review regarding the manuscript.

### Comment 1: Restoration regions and document-specific importance

The proposed SAGE-Restore framework introduces a selective restoration strategy that distinguishes between regions requiring restoration and those that should remain unchanged. For the same, parameters such as R-Recovery and U-Fidelity are introduced. Do the regions of restoration also indicate the region of interest? Certain parts of these manuscripts are more vital for digitization of documents as compared to others (for instance background). Are these considerations taken into consideration during the restoration process?

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe the clarification or revision and provide section, page, and line numbers.]

### Comment 2: Disadvantages of not using manually annotated masks

The Stroke-Guided Attention mechanism and pixel-level gating provide a useful approach for controlling restoration intensity while maintaining original manuscript characteristics. Avoiding manually annotated degradation masks during inference may enhance its practical applicability. However, it would be interesting to note the disadvantages of not using the manually annotated mask. A discussion is required in this regard.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Discuss the advantages, limitations, and trade-offs of not requiring manually annotated masks; provide section, page, and line numbers.]

### Comment 3: Blind Omni results and variation in parametric behavior

For the Blind Omni case, it can be observed (Table 2) that R-Rec value is the worst and U-Fid is the highest. Also NIQE value is also the best amongst those under consideration. A detailed analysis is required in this regard. How such variation in parametric behavior is avoided in the case of SAGE.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Analyze the reported metric behavior and explain how SAGE handles the restoration-preservation trade-off; provide section, page, and line numbers.]

### Comment 4: Contribution of network factors, parameters, and modules

With reference to the SAGE restore framework, it would be worth investigating, the different factors / parameters / modules of the network on which the performance is dependent. The impact of each of these on the final performance also needs analysis and what are the provisions in the framework that ensure that each of these parameters / modules deliver optimum performance.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe the relevant ablation or sensitivity analyses and explain the design choices; provide section, page, and line numbers.]

### Comment 5: Interpretation and practical implications of balancing restoration and preservation

The comparison with Blind-Omni and GSDM demonstrates the advantage of balancing restoration and content preservation rather than optimizing either objective independently. However, it needs to be clear as to the exact implication of the balancing keeping in mind the different applications. The worst case scenarios also need deliberation. Can restoration be avoided for content preservation? Or can content preservation / enhancement be done without restoration?

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Explain the practical interpretation, application-dependent trade-offs, and relevant worst-case scenarios; provide section, page, and line numbers.]

### Comment 6: Validation on diverse manuscript data and reliability of evaluation metrics

Although the results indicate the potential of the proposed approach, validation on larger and more diverse historical manuscript datasets is necessary. The robustness of the framework to severe stroke loss, overlapping characters, ink fading, stains, and different writing styles should be investigated. The reliability of the proposed evaluation metrics, particularly their correlation with expert assessments of historical manuscript restoration, also deserves further examination.

**Author response**

[Write your response here.]

**Changes made in the manuscript**

[Describe additional validation, robustness analysis, expert assessment, or limitations; provide section, page, and line numbers.]

---

# Summary of Revisions

Complete this table after all responses and manuscript revisions have been finalized.

| No. | Reviewer | Comment / issue | Action taken | Manuscript location |
|---:|---|---|---|---|
| 1 | Reviewer 1 | Evaluation-metric limitations | [To be completed] | [Section / page / lines] |
| 2 | Reviewer 1 | Nature of dataset degradations | [To be completed] | [Section / page / lines] |
| 3 | Reviewer 2 | Dataset composition and provenance | [To be completed] | [Section / page / lines] |
| 4 | Reviewer 2 | RR / RFS interpretation and reproducibility | [To be completed] | [Section / page / lines] |
| 5 | Reviewer 2 | Baseline comparison protocols | [To be completed] | [Section / page / lines] |
| 6 | Reviewer 2 | Expert assessment and metric positioning | [To be completed] | [Section / page / lines] |
| 7 | Reviewer 2 | PSNR consistency | [To be completed] | [Section / page / lines] |
| 8 | Reviewer 3 | Pipeline complexity | [To be completed] | [Section / page / lines] |
| 9 | Reviewer 3 | Generalization beyond one dataset | [To be completed] | [Section / page / lines] |
| 10 | Reviewer 3 | Synthetic versus real degradations | [To be completed] | [Section / page / lines] |
| 11 | Reviewer 4 | Restoration regions and regions of interest | [To be completed] | [Section / page / lines] |
| 12 | Reviewer 4 | No manually annotated masks | [To be completed] | [Section / page / lines] |
| 13 | Reviewer 4 | Blind Omni metric behavior | [To be completed] | [Section / page / lines] |
| 14 | Reviewer 4 | Module and parameter analysis | [To be completed] | [Section / page / lines] |
| 15 | Reviewer 4 | Restoration-preservation trade-off | [To be completed] | [Section / page / lines] |
| 16 | Reviewer 4 | Robustness and expert validation | [To be completed] | [Section / page / lines] |

---

## Final Remarks

We again thank the reviewers for their thoughtful comments and constructive suggestions. We believe that addressing these concerns will improve the clarity, rigor, and practical relevance of the manuscript.

**Final response from the authors**

[Write your final response here.]

---

## Notes for Completing This Document

- Keep each reviewer's original comment intact and place the response immediately below it.
- Respond to every substantive concern. If several concerns are closely related, they may be cross-referenced, but each should still receive a clear answer.
- Be specific about what was changed. Include section, page, and line numbers in the revised manuscript wherever possible.
- If no change is made, explain the technical reason respectfully and directly.
- Do not claim that an experiment, analysis, or revision has been completed unless it has actually been done.
- Before sharing this file publicly, check the conference's confidentiality rules and remove any information that should not be disclosed.
