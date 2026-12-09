# Author Response to Reviewers

## Manuscript Information

| Item | Details |
|---|---|
| Paper ID | 12837 |
| Title | *Think Before You Restore: Risk-Aware Manchu Manuscript Restoration with Stroke-Guided Attention* |
| Conference | ICASSP 2027 |
| Authors | Mingqiu Liang, Dongdong Wang, Siyang Lu, Ting Huang, and Yingjun Qi |
| Proposed method | SAGE-Restore (SAGE) |

## General Response

We thank the reviewers for their careful assessment. We conducted two additional experiments. First, we evaluated SAGE on historical Chinese document patches with synthetic damage from the public HDR28K dataset to assess its applicability to another writing system. Second, we evaluated SAGE on Manchu manuscript pages with simulated damage based on patterns observed in other historical documents. SAGE achieved the highest R-Recovery and RFS among the methods compared in both experiments. We also conducted a small-scale expert evaluation of damaged-stroke recovery and intact-stroke preservation. We will provide further details on the construction of the original Manchu benchmark, the metric calculations, and the settings used for baseline comparisons.

## Reviewer 1 (6368)

**Overall evaluation:** Marginal Accept

We appreciate the reviewer's recognition of the practical value of blind Manchu manuscript restoration and the importance of preserving authentic textual information.

### Comment 1. Can the regional metrics be used on unannotated historical manuscripts?

**Author response**

The regional metrics are designed for controlled quantitative evaluation because distinguishing damaged-stroke recovery from intact-stroke preservation requires paired references and regional annotations.

These requirements apply to evaluation, not practical inference. Although degradation masks provide supervision during training, SAGE takes only the degraded image as input during inference, automatically identifying potential repair regions and controlling restoration through pixel-level gating.

For unannotated historical manuscripts, qualitative and expert assessments provide complementary evaluation. In our supplementary small-scale expert evaluation, SAGE achieves correct stroke recovery and faithful stroke preservation rates of **28.6%** and **100%**, compared with **14.3%** and **42.9%**, respectively, for Blind-Omni, the strongest baseline on both criteria.

### Comment 2. Are the degradations in the original Manchu test set historical or synthetic?

**Author response**

Our benchmark uses authentic historical Manchu manuscript pages. Ink occlusions and text-like interference are synthesized using Microsoft's Genalog and our predefined masks, with human expert curation for visual realism. The original page serves as the paired reference, and the generation procedure records the corresponding interference mask.

Most ink occlusions are deliberately blended with existing character strokes to make degradation difficult to distinguish from authentic content. This controlled design enables systematic investigation of over-restoration while providing the paired references necessary for reproducible evaluation.

We additionally evaluated SAGE on a separate set of Manchu manuscript pages with simulated naturalistic damage derived from patterns collected from other damaged historical documents. SAGE achieves the highest R-Recovery and RFS among all evaluated methods, improving RFS from **0.540 to 0.604 (+11.9%)** over GSDM while maintaining a U-Fidelity of **0.989**.

We will clarify the degradation generation and expert curation procedures, incorporate the supplementary results, and release the generation pipeline for reproducibility.

## Reviewer 2 (5EC3)

**Overall evaluation:** Marginal Reject

We appreciate the reviewer's recognition of the importance of preserving authentic character strokes and the complementary contributions of stroke-guided assessment and pixel-level gating. We provide the requested experimental and implementation details below.

### Comment 1. Do the 600/120/120 samples refer to full pages or crops? How were the sources split, and how were the references and masks obtained?

**Author response**

The 600/120/120 samples refer to full pages in the training, validation, and test sets, generated from **70/15/15 distinct source pages**, respectively. All degradation variants derived from the same source page are assigned exclusively to the same split, preventing source-page leakage. The reported 512 × 512 dimensions refer to training crops.

The underlying images are authentic historical Manchu manuscript pages. Ink occlusions and text-like interference are synthesized using Microsoft's Genalog and our predefined masks, with human expert curation for visual realism. The page before adding interference serves as the paired reference, and the generation procedure records the corresponding pixel-level interference mask.

The original test set comprises:

| Sample category | Number |
|---|---:|
| Occlusions in text regions | 90 |
| Text-like interference in blank regions | 26 |
| No added interference | 4 |
| **Total** | **120** |

The latter 30 samples are intentionally included to evaluate preservation when no target strokes require reconstruction. Most ink occlusions are deliberately blended with existing strokes to investigate over-restoration under challenging conditions.

The degradation masks provide supervision during training and support quantitative evaluation but are not required during inference.

We will include these dataset construction and splitting details in the revised manuscript and release the degradation generation pipeline for reproducibility.

### Comment 2. Please report the local recovery component separately and explain pixel normalization, aggregation, and the handling of empty masks.

**Author response**

R-Recovery intentionally incorporates preservation fidelity rather than measuring local recovery alone:

$$
RR = R_{\mathrm{local}} \times UF.
$$

RFS subsequently combines R-Recovery with U-Fidelity. Based on the rounded results in Table 2, the approximate uncombined local recovery scores are:

| Method | Local recovery (approx.) ↑ | U-Fidelity ↑ | RFS ↑ |
|---|---:|---:|---:|
| GSDM | **0.513** | 0.819 | 0.555 |
| **SAGE** | 0.478 | **0.968** | **0.626** |

Although GSDM achieves greater pixel-error reduction within the target regions, SAGE improves U-Fidelity by **18.2%** and RFS by **12.8%**. This illustrates why local recovery alone is insufficient for evaluating historical manuscript restoration. Moreover, the expert evaluation reported in Comment 5 shows that greater pixel-level recovery does not necessarily correspond to more accurate stroke restoration.

For metric computation, RGB pixel values are normalized to $[0,1]$. Absolute errors before and after restoration are aggregated over valid target pixels across the **90 samples containing target stroke-repair regions**, followed by calculation of the relative error reduction.

The remaining 30 samples contain no target strokes and are therefore excluded from local recovery. All **120 samples** contribute to U-Fidelity. Within the preservation region, stroke and background pixels receive weights of **0.8** and **0.2**, respectively.

We will report the local recovery scores using the unrounded evaluation records and explicitly document the metric definitions, aggregation procedures, and empty-mask handling in the revised manuscript.

### Comment 3. Please clarify the fairness of the comparison, including checkpoints, adaptation data, inference settings, and baseline selection.

**Author response**

Blind-Omni is selected because it addresses blind inpainting, GSDM because it exploits text structure for restoration, and DiffBIR and HYPIR to assess whether general-purpose restoration methods can effectively handle manuscript degradation. Unlike GSDM, which uses predicted text structure to guide reconstruction, SAGE explicitly identifies potential repair regions and controls restoration intensity to preserve authentic strokes.

All four baselines are initialized with their official pretrained weights and fine-tuned on the same Manchu training dataset as SAGE using LoRA on the MLP layers ($r=16$, $\alpha=8$) with a learning rate of $10^{-5}$. The best-performing checkpoint of each method on the validation set is selected for evaluation. All methods are evaluated on the same test set under identical evaluation protocols, with only degraded images as input.

The inference configurations used in our experiments are provided below.

| Baseline | Inference configuration |
|---|---|
| Blind-Omni | The degraded image is directly processed using the fine-tuned model based on the authors' official implementation. |
| GSDM | Official structure prediction and restoration modules, input resolution of 64 × 256 (height × width), and one sampling step. The structure is predicted from the degraded image. |
| DiffBIR | Official v2.1 implementation, 1× denoising, LLaVA-generated captions, `cfg_scale=8`, and `noise_aug=0`. Cleaning tile size/stride: 256/128; VAE tile size: 256; diffusion tile size/stride: 512/256. |
| HYPIR |Official pretrained weights based on Stable Diffusion 2.1 Base with an original LoRA rank of 256, followed by Manchu-specific LoRA adaptation ($r=16$, $\alpha=8$). Inference uses `model_t=200`, `coeff_t=200`, 4× upscaling, tile size/stride of 512/256, and random seed 231. Outputs are resized to the reference dimensions before scoring. |

We will include these configurations and clarify the baseline selection, training conditions, and distinctions from related historical-document restoration methods in the revised manuscript.

### Comment 4. Please define the training loss terms and specify their weights and internal parameters.

**Author response**

SAGE is trained for **30 epochs**, with the encoder frozen for the first **3 epochs**, using **512 × 512 crops**, a batch size of **1**, and **4 gradient accumulation steps**.

The candidate image is the conditioned decoder output before pixel-level gated fusion. Both the candidate and final output receive supervision because the former should provide effective restoration and the latter should additionally control unintended modifications.

The loss weights used in our experiments are:

| Loss term | Weight |
|---|---:|
| Gating loss | 1 |
| Target-region recovery loss on the final output | 5 |
| Target-region recovery loss on the candidate image | 2 |
| Intact-region preservation loss on the final output | 5 |
| Intact-region preservation loss on the candidate image | 2 |
| Edge loss | 1 |
| Full-image L1 loss | 0.5 |

The gating loss contains three terms:

| Gating loss component | Weight |
|---|---:|
| Patch-level focal BCE | 1 |
| Patch-level Tversky loss | 0.5 |
| Pixel-level focal BCE | 0.5 |

Focal BCE uses $\gamma = 2.0$. The Tversky coefficients for false positives and false negatives are **0.7** and **0.3**, respectively. The structure-weighted recovery loss assigns weights of **4** to dark pixels and **2** to target edges.

These are the configurations used to obtain the reported experimental results. We will include the complete mathematical loss definitions and implementation parameters in the revised manuscript for reproducibility.

### Comment 5. Do the regional metrics reflect stroke fidelity, and can experts assess restored strokes?

**Author response**

As illustrated by the local examples in Fig. 3, a missing, incorrectly connected, or spurious stroke may change a character even when relatively few pixels are modified. This explains why conventional pixel-level measurements alone cannot fully characterize manuscript restoration correctness.

To complement the regional metrics, we conducted a small-scale expert evaluation using two questions that directly assess stroke recovery and preservation. Seven experts independently evaluated two samples per method, yielding 14 judgments per method for each question.

**Q1. Damaged-stroke recovery:** How accurately are the damaged character strokes restored compared with the original reference?

Response options: Correctly restored, Partially restored, Incorrectly restored or missing, and Unable to judge.

**Q2. Intact-stroke preservation:** Are the original undamaged character strokes faithfully preserved?

Response options: Faithfully preserved, Minor unintended modifications, Significant unintended modifications, and Unable to judge.

The following tables report the percentages of expert judgments. No expert selected “Unable to judge.”

**Q1. Damaged-stroke recovery**

| Method | Correctly restored | Partially restored | Incorrectly restored or missing |
|---|---:|---:|---:|
| GSDM | 0% | 57.1% | 42.9% |
| Blind-Omni | 14.3% | 50% | 35.7% |
| DiffBIR | 0% | 78.6% | 21.4% |
| HYPIR | 7.1% | 64.3% | 28.6% |
| **SAGE** | **28.6%** | 71.4% | **0%** |

**Q2. Intact-stroke preservation**

| Method | Faithfully preserved | Minor unintended modifications | Significant unintended modifications |
|---|---:|---:|---:|
| GSDM | 0% | 0% | 100% |
| Blind-Omni | 42.9% | 57.1% | 0% |
| DiffBIR | 7.1% | 71.4% | 21.4% |
| HYPIR | 28.6% | 71.4% | 0% |
| **SAGE** | **100%** | **0%** | **0%** |

SAGE achieves at least partial stroke recovery in **100%** of judgments, compared with **57.1%–78.6%** for the baselines. Its correct-recovery and faithful-preservation rates exceed those of Blind-Omni, the strongest baseline on both criteria, by **14.3** and **57.1 percentage points**, respectively.

Notably, despite its higher uncombined local recovery score, GSDM receives no correct-recovery or faithful-preservation judgments in this expert evaluation. This observation supports our distinction between pixel-level error reduction and character-level restoration correctness.

The expert results provide complementary evidence supporting the scientific rationale of our regional metrics. We will incorporate the evaluation protocol and results into the revised manuscript.

### Comment 6. Why does the main text report a PSNR of 26.080 while the table reports 26.077?

**Author response**

The value in Table 2 is correct. We have verified that SAGE achieves a PSNR of **26.077**. The typographical inconsistency in the main text will be corrected.

## Reviewer 3 (765A)

**Overall evaluation:** Marginal Reject

We appreciate the reviewer's recognition of the importance of addressing over-restoration in blind image repair.

### Comment 1. Is the pipeline overly complex, and what does each component contribute?

**Author response**

The apparent complexity arises from our detailed description of implementation operations for reproducibility. The framework essentially integrates two complementary mechanisms: stroke-guided repair assessment identifies where restoration is needed, while gate-guided restoration controls where and how much modification is applied.

Specifically, Stroke-Guided Attention (SGA) identifies potential repair patches, the conditioned decoder generates a restoration candidate, and pixel-level gating controls its application.

The ablation results already reported in Table 3 demonstrate their contributions:

- Adding SGA with gating enabled improves R-Recovery from **0.405 to 0.463 (+14.3%)**.
- Adding gating with SGA enabled improves U-Fidelity from **0.925 to 0.968 (+4.6%)**.
- Enabling both improves RFS from **0.472 to 0.626 (+32.6%)** compared with disabling both.

Bilinear upsampling and Hann-window blending are standard implementation operations for spatial alignment and reducing seams between overlapping tiles, respectively, rather than additional methodological components.

We will make this distinction clearer in the revised manuscript.

### Comment 2. Does a public dataset support applicability to other writing systems?

**Author response**

Our study specifically targets historical Manchu manuscript restoration, a low-resource problem with limited access to diverse datasets. We therefore evaluate robustness across diverse degradation patterns within the target writing system.

To further examine applicability beyond Manchu, we evaluated SAGE on historical Chinese document patches from the public HDR28K dataset, whose degradations were synthesized by the dataset authors.

**Supplementary Experiment 1. Restoration of Historical Chinese Documents on HDR28K with Synthetic Damage**

| Method | R-Recovery ↑ | U-Fidelity ↑ | RFS ↑ |
|---|---:|---:|---:|
| Blind-Omni | 0.069 | **0.997** | 0.129 |
| DiffBIR | 0.041 | 0.703 | 0.077 |
| GSDM | 0.090 | 0.206 | 0.125 |
| HYPIR | 0.027 | 0.863 | 0.052 |
| **SAGE (ours)** | **0.157** | 0.935 | **0.269** |

SAGE achieves the highest R-Recovery and RFS, improving R-Recovery by **74.4%** over GSDM (0.090 to 0.157) and RFS by **108.5%** over Blind-Omni (0.129 to 0.269).

These results support the applicability of our framework to another writing system, complementing the primary evaluation on Manchu manuscripts.

### Comment 3. Are the occlusions synthetic or naturally occurring, and what evidence is available for performance on real historical damage?

**Author response**

Our original benchmark uses authentic historical Manchu manuscript pages. Ink occlusions and text-like interference are synthesized using Microsoft's Genalog and our predefined masks, with human expert curation for visual realism.The page before adding interference serves as the paired reference, and the generation procedure records the corresponding pixel-level interference mask.

Most ink occlusions are deliberately blended with existing character strokes because distinguishing degradation from authentic content is central to the scientific problem of over-restoration. Controlled degradation generation therefore enables systematic investigation of this problem while providing paired references and regional annotations for reproducible evaluation.

We additionally evaluated SAGE on a separate set of Manchu manuscript pages with simulated naturalistic damage derived from patterns collected from other damaged historical documents.

**Supplementary Experiment 2. Manchu Manuscript Restoration with Simulated Naturalistic Damage**

| Method | R-Recovery ↑ | U-Fidelity ↑ | RFS ↑ (recalculated) |
|---|---:|---:|---:|
| Blind-Omni | 0.197 | **0.996** | 0.329 |
| DiffBIR | 0.064 | 0.851 | 0.119 |
| GSDM | 0.398 | 0.840 | 0.540 |
| HYPIR | 0.077 | 0.912 | 0.142 |
| **SAGE (ours)** | **0.435** | 0.989 | **0.604** |

SAGE achieves the highest R-Recovery and RFS while maintaining a U-Fidelity of **0.989**. Compared with GSDM, it improves R-Recovery by **9.3%** (0.398 to 0.435) and RFS by **11.9%** (0.540 to 0.604).

The supplementary small-scale expert evaluation further supports restoration correctness: SAGE achieves correct stroke recovery and faithful stroke preservation rates of **28.6%** and **100%**, compared with **14.3%** and **42.9%**, respectively, for Blind-Omni.

We will incorporate both supplementary experiments, clarify the degradation generation and expert curation procedures, and release the generation pipeline for reproducibility.

## Reviewer 4 (5E28)

**Overall evaluation:** Marginal Accept

We appreciate the reviewer's recognition of the potential applications of our work to historical document digitization and cultural heritage preservation.

### Comment 1. Are the repair regions the regions of greatest interest for digitization? How are text and background treated?

**Author response**

Both damaged and intact strokes are important for digitization because they represent recoverable and existing historical information, respectively. For a partly occluded stroke, only the occluded segment requires repair, while the adjacent legible portions should be preserved.

U-Fidelity therefore assigns weights of **0.8** to stroke pixels and **0.2** to background pixels within the preservation region, reflecting the greater archival and linguistic value of authentic text.

### Comment 2. What are the drawbacks of omitting manual damage masks at inference?

**Author response**

Manual damage annotation is labor-intensive and may require specialized linguistic expertise. SAGE eliminates this requirement by automatically identifying potential repair regions.

Missed detections may leave damaged strokes unrepaired, whereas false detections may modify authentic content. This motivates our integration of stroke-guided repair assessment with pixel-level gating, which controls the extent of restoration.

Our test set intentionally includes **26 samples with blank-region interference and 4 samples with no added interference** to evaluate preservation when stroke reconstruction is unnecessary.

### Comment 3. Why does Blind-Omni perform well on U-Fidelity and NIQE but achieve low R-Recovery?

**Author response**

Blind-Omni achieves a U-Fidelity of **0.993** and a NIQE of approximately **3.93**, but an R-Recovery of only **0.033**. As shown in Fig. 3, it largely preserves the input while leaving some damaged strokes unrepaired. This explains its high preservation score but low recovery performance.

Because NIQE does not explicitly assess character-stroke correctness, favorable image quality does not necessarily imply successful manuscript restoration.

In contrast, SAGE achieves a U-Fidelity of **0.968**, an R-Recovery of **0.463**, and an RFS of **0.626**. These results illustrate why recovery and preservation should be evaluated jointly, which is the motivation for our regional metrics.

### Comment 4. Which modules and parameters affect performance, and how were their contributions tested?

**Author response**

The framework consists of two complementary mechanisms whose contributions are directly evaluated in Table 3:

- Adding SGA with gating enabled improves R-Recovery from **0.405 to 0.463 (+14.3%)**.
- Adding gating with SGA enabled improves U-Fidelity from **0.925 to 0.968 (+4.6%)**.
- Enabling both improves RFS from **0.472 to 0.626 (+32.6%)** compared with disabling both.

Other operations, including bilinear upsampling and Hann-window blending, are standard implementation techniques described in detail for reproducibility rather than independent methodological contributions.

The training parameters and loss weights are provided in our response to Reviewer 2.

### Comment 5. How should recovery and fidelity be balanced for different uses? Can preservation or readability enhancement be performed independently, and what is the worst-case failure?

**Author response**

The appropriate balance depends on the intended application. Archival preservation prioritizes authentic historical evidence, whereas a separate reading copy may benefit from selective stroke recovery. If visibility alone is the objective, contrast enhancement can be performed without reconstructing strokes.

The most consequential failure is a visually plausible but incorrect stroke that changes a character's identity or meaning. This explains why SAGE controls the extent of restoration instead of indiscriminately applying the generated candidate.

For archival applications, the original scan should remain accessible alongside the restored version for verification.

### Comment 6. Were additional damage types and handwriting styles evaluated, and do the metrics agree with expert judgments?

**Author response**

Our study focuses on Manchu manuscripts with diverse degradation patterns. We further evaluated SAGE on historical Chinese documents from HDR28K and Manchu manuscripts with simulated naturalistic damage.

| Supplementary experiment | Best baseline RFS | SAGE RFS | Improvement |
|---|---:|---:|---:|
| HDR28K | 0.129 | **0.269** | **108.5%** |
| Manchu naturalistic damage simulation | 0.540 | **0.604** | **11.9%** |

SAGE achieves the highest R-Recovery and RFS in both experiments, supporting its applicability beyond the original benchmark.

The supplementary expert evaluation also favors SAGE:

| Expert evaluation criterion | Best baseline | SAGE |
|---|---:|---:|
| At least partial stroke recovery | 78.6% | **100%** |
| Correct stroke recovery | 14.3% | **28.6%** |
| Faithful stroke preservation | 42.9% | **100%** |

These expert judgments complement the quantitative results and support the scientific rationale of evaluating recovery and preservation jointly.

## Closing Remarks

We thank all reviewers for their constructive feedback. Our methodological design, controlled degradation generation, and regional metrics address the same scientific problem: recovering damaged textual information without compromising authentic historical content.

The ablation experiments establish the complementary contributions of our two core mechanisms, while the supplementary experiments and expert evaluation further support their effectiveness.

We will clarify the scientific rationale, dataset construction, metric definitions, and implementation details in the revised manuscript, incorporate the supplementary results, and release the degradation generation pipeline for reproducibility.
