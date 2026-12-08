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

**Overall evaluation** Marginal Accept

The reviewer recognizes the practical value of blind full-page Manchu manuscript restoration and the need to balance damaged-stroke recovery with preservation of original content. The reviewer raises two concerns about the use of the regional metrics and the source of the test-set degradations.

### Comment 1. Can the regional metrics be used on unannotated historical manuscripts?

**Author response**

R-Recovery requires a paired reference image and a mask of the target repair region. U-Fidelity requires the region to be preserved to be defined, and RFS is computed from both scores. These metrics are therefore suitable for offline evaluation when the necessary reference images and regional annotations are available. At inference, SAGE takes only the degraded image as input and can restore manuscripts without manually annotated damage masks. We will clarify the inputs required for quantitative evaluation and inference in the metric definitions and experimental setup, and discuss the limitations of the regional metrics for unannotated manuscripts.

### Comment 2. Are the degradations in the original Manchu test set historical or synthetic?

**Author response**

The underlying images in the original test set are images of authentic Manchu manuscripts. We used a generative model with predefined masks to synthesize ink occlusions and text-like interference. Experts reviewed the resulting images for visual realism. The page before adding the interference serves as the paired reference, and the generation procedure saves the corresponding pixel-level interference mask.

Because genuinely damaged Manchu manuscripts are difficult to obtain, we conducted a separate evaluation by applying damage patterns collected from other damaged historical documents to Manchu manuscript pages. On this set, SAGE obtained an RFS of **0.604**, compared with **0.540** for GSDM, the second-highest result.

## Reviewer 2 (5EC3)

**Overall evaluation** Marginal Reject

The reviewer recognizes the importance of preserving intact strokes during repair and requests further details on data provenance, metric interpretation, and the baseline evaluation protocol.

### Comment 1. Do the 600/120/120 samples refer to full pages or crops? How were the sources split, and how were the references and masks obtained?

**Author response**

The counts of 600/120/120 refer to full-page samples in the training, validation, and test sets, generated from **70/15/15 distinct source pages**, respectively. All variants derived from a given source page are kept in the same split. The 512 × 512 dimensions refer to training crops. The available split records confirm separation at the source-page level.

The original test set contains **90 samples with occlusions in text regions, 26 with text-like interference in blank regions, and 4 with no added interference**. The page before adding the interference serves as the paired reference, and the generation procedure saves the interference mask. The 90 text-occlusion samples have target regions for stroke restoration. The blank-region samples have interference masks but contain no target strokes to restore.

### Comment 2. Please report the local recovery component separately and explain pixel normalization, aggregation, and the handling of empty masks.

**Author response**

R-Recovery is the product of the local recovery component $R_{\mathrm{local}}$ and U-Fidelity. RFS then combines R-Recovery with U-Fidelity. The rounded values in Table 2 imply approximate $R_{\mathrm{local}}$ values of **0.513** for GSDM and **0.478** for SAGE. On the original test set, GSDM achieved a larger reduction in pixel error within the target regions. SAGE achieved higher fidelity in the regions to be preserved (**0.968 vs. 0.819**) and a higher RFS (**0.626 vs. 0.555**). We will report $R_{\mathrm{local}}$ using the unrounded evaluation records.

RGB pixel values are normalized to $[0,1]$. To compute local recovery, we aggregate the absolute errors before and after restoration over valid target pixels in the **90 samples with target stroke-repair regions**, then calculate the relative reduction. The remaining 30 samples have no target stroke-repair region and are excluded from this calculation. All **120 test samples** contribute to U-Fidelity.

### Comment 3. Please clarify the fairness of the comparison, including checkpoints, adaptation data, inference settings, and baseline selection.

**Author response**

Blind-Omni represents blind image inpainting, GSDM represents text-image restoration, and DiffBIR and HYPIR represent general-purpose image restoration. All four baselines use their official pretrained weights. SAGE was trained on the Manchu training set used in this study. All methods were evaluated on the same test set and scored using the same protocol.

| Baseline | Inference settings for the original Manchu experiment |
|---|---|
| Blind-Omni | The degraded image is fed directly into the official pretrained model using the authors’ [Blind_Omni_Wav_Net implementation](https://github.com/shrutiphutke/Blind_Omni_Wav_Net). |
| GSDM | The official structure prediction and restoration modules are used. The input size is 64 × 256 (height × width), and inference uses one sampling step. The model predicts the structure from the degraded image. |
| DiffBIR | Official v2.1 implementation, 1× denoising, LLaVA-generated captions, `cfg_scale=8`, and `noise_aug=0`. The cleaning module uses a tile size of 256 and a stride of 128. The VAE uses a tile size of 256, and the diffusion module uses a tile size of 512 and a stride of 256. |
| HYPIR | Official weights based on Stable Diffusion 2.1 Base, LoRA rank 256, `model_t=200`, and `coeff_t=200`. Inference uses 4× upscaling, a tile size of 512, a stride of 256, and a random seed of 231. The output is resized to the reference image dimensions before scoring. |

### Comment 4. Please define the training loss terms and specify their weights and internal parameters.

**Author response**

SAGE is trained for 30 epochs, with the encoder frozen for the first 3 epochs. Training uses 512 × 512 crops, a batch size of 1, and 4 gradient accumulation steps. The candidate image is the restoration generated by the decoder before pixel-level gated fusion.

| Loss term | Weight |
|---|---:|
| Gating loss | 1 |
| Target-region recovery loss on the final output | 5 |
| Target-region recovery loss on the candidate image | 2 |
| Intact-region preservation loss on the final output | 5 |
| Intact-region preservation loss on the candidate image | 2 |
| Edge loss | 1 |
| Full-image L1 loss | 0.5 |

Within the gating loss, the weights for patch-level focal BCE, patch-level Tversky loss, and pixel-level focal BCE are 1, 0.5, and 0.5, respectively. Focal BCE uses $\gamma = 2.0$. The Tversky coefficients for false positives and false negatives are 0.7 and 0.3, respectively. In the structure-weighted recovery loss, the weights for dark pixels and target edges are 4 and 2, respectively.

### Comment 5. Do the regional metrics reflect stroke fidelity, and can experts assess restored strokes?

**Author response**

Fig. 3 shows local examples of damaged strokes and adjacent intact strokes. A missing, incorrectly connected, or spurious stroke can alter a character even when relatively few pixels change. To complement the regional metrics, we conducted a small-scale expert evaluation of the restoration outputs.

**Expert evaluation questions**

1. **Q1. Damaged-stroke recovery.** How accurately are the damaged character strokes restored compared with the original reference? Response options were **Correctly restored**, **Partially restored**, **Incorrectly restored or missing**, and **Unable to judge**.
2. **Q2. Intact-stroke preservation.** Are the original undamaged character strokes faithfully preserved? Response options were **Faithfully preserved**, **Minor unintended modifications**, **Significant unintended modifications**, and **Unable to judge**.

The two questions focus on SAGE's objectives of stroke recovery and preservation and avoid introducing subjective aesthetic judgments. The tables report the percentage of judgments in each response category. No expert selected “Unable to judge.”

**Q1. Damaged-stroke recovery**

| Method | Correctly restored | Partially restored | Incorrectly restored or missing |
|---|---:|---:|---:|
| GSDM | 0% | 57.1% | 42.9% |
| Blind-Omni | 14.3% | 50% | 35.7% |
| DiffBIR | 0% | 78.6% | 21.4% |
| HYPIR | 7.1% | 64.3% | 28.6% |
| **SAGE** | **28.6%** | **71.4%** | **0%** |

**Q2. Intact-stroke preservation**

| Method | Faithfully preserved | Minor unintended modifications | Significant unintended modifications |
|---|---:|---:|---:|
| GSDM | 0% | 0% | 100% |
| Blind-Omni | 42.9% | 57.1% | 0% |
| DiffBIR | 7.1% | 71.4% | 21.4% |
| HYPIR | 28.6% | 71.4% | 0% |
| **SAGE** | **100%** | **0%** | **0%** |

In the small-scale expert evaluation, SAGE achieved at least partial recovery of damaged strokes in 100% of judgments, compared with 57.1%–78.6% for the baselines. SAGE received correct-recovery and faithful-preservation ratings in 28.6% and 100% of judgments, respectively. Blind-Omni, the strongest baseline on both criteria, received these ratings in 14.3% and 42.9% of judgments, respectively.

### Comment 6. Why does the main text report a PSNR of 26.080 while the table reports 26.077?

**Author response**

We checked the reported value. The correct PSNR for SAGE is **26.077**.

## Reviewer 3 (765A)

**Overall evaluation** Marginal Reject

The reviewer recognizes the importance of over-restoration in blind image repair and raises three concerns about pipeline complexity, validation on a public dataset, and performance on historical damage.

### Comment 1. Is the pipeline overly complex, and what does each component contribute?

**Author response**

SAGE first estimates which patches require repair, then generates a candidate restoration, and finally controls how much of that candidate is applied at each pixel. Stroke-Guided Attention (SGA) uses stroke cues to locate patches that may require repair. The conditioned decoder generates the candidate, pixel-level gating refines the region to be modified, and Hann-window blending reduces seams between overlapping tiles.

In Table 3, adding SGA with pixel-level gating enabled increases R-Recovery from **0.405** to **0.463**. Adding pixel-level gating with SGA enabled increases U-Fidelity from **0.925** to **0.968**. The existing ablations support the contributions of these two components. The individual gains and computational costs of the other implementation steps remain to be quantified.

### Comment 2. Does a public dataset support applicability to other writing systems?

**Author response**

Although this study focuses on Manchu manuscript restoration, we also evaluated SAGE on Chinese character restoration using historical document patches from the public HDR28K dataset. This experiment examines whether the method can be applied to another writing system. The HDR28K authors synthesized the damage on images of historical Chinese documents.

**Supplementary Experiment 1. Restoration of Historical Chinese Documents on HDR28K with Synthetic Damage**

| Method | R-Recovery ↑ | U-Fidelity ↑ | RFS ↑ |
|---|---:|---:|---:|
| Blind-Omni | 0.069 | **0.997** | 0.129 |
| DiffBIR | 0.041 | 0.703 | 0.077 |
| GSDM | 0.090 | 0.206 | 0.125 |
| HYPIR | 0.027 | 0.863 | 0.052 |
| **SAGE (ours)** | **0.157** | 0.935 | **0.269** |

SAGE achieved the highest R-Recovery and RFS among the methods evaluated. Its RFS was **0.269**, compared with **0.129** for Blind-Omni, the second-highest result. These results provide initial evidence that SAGE is applicable to the Chinese document samples evaluated here.

### Comment 3. Are the occlusions synthetic or naturally occurring, and what evidence is available for performance on real historical damage?

**Author response**

The original Manchu benchmark uses authentic manuscript pages. We synthesized ink occlusions and text-like interference with a generative model and predefined masks. Experts reviewed the results for visual realism. To further assess performance on damage resembling historical deterioration, we evaluated a separate set of Manchu pages with simulated damage based on patterns collected from other damaged historical documents.

**Supplementary Experiment 2. Manchu Manuscript Restoration with Simulated Naturalistic Damage**

| Method | R-Recovery ↑ | U-Fidelity ↑ | RFS ↑ (recalculated) |
|---|---:|---:|---:|
| Blind-Omni | 0.197 | **0.996** | 0.329 |
| DiffBIR | 0.064 | 0.851 | 0.119 |
| GSDM | 0.398 | 0.840 | 0.540 |
| HYPIR | 0.077 | 0.912 | 0.142 |
| **SAGE (ours)** | **0.435** | 0.989 | **0.604** |

On these samples, SAGE achieved the highest R-Recovery and RFS among the methods tested. Its RFS was **0.604**, compared with **0.540** for GSDM, the second-highest result.

## Reviewer 4 (5E28)

**Overall evaluation** Marginal Accept

The reviewer recognizes the potential application to historical document digitization and cultural heritage preservation. The reviewer raises six points about region definitions, model limitations, and the scope of the evaluation.

### Comment 1. Are the repair regions the regions of greatest interest for digitization? How are text and background treated?

**Author response**

Repair regions are defined by which strokes are damaged and require restoration. Intact text strokes also have archival value and belong to the region to be preserved. For a partly occluded stroke, the occluded segment is the repair target, while the adjacent legible portions should be preserved. Within the region to be preserved, U-Fidelity assigns weights of **0.8** to stroke pixels and **0.2** to background pixels.

### Comment 2. What are the drawbacks of omitting manual damage masks at inference?

**Author response**

SAGE predicts where to apply repairs from the degraded image, so localization errors affect the result. A missed detection may leave damaged strokes unrepaired, while a false detection may alter intact content. Challenging cases include stains resembling strokes and severe breaks with insufficient surrounding context. The original test set includes 26 samples with blank-region interference and 4 with no added interference, which allow us to examine changes when there are no target strokes to restore.

### Comment 3. Why does Blind-Omni perform well on U-Fidelity and NIQE but achieve low R-Recovery?

**Author response**

On the original Manchu test set, Blind-Omni achieved a U-Fidelity of **0.993**, a NIQE of approximately **3.93**, and an R-Recovery of **0.033**. Fig. 3 shows that its output largely preserves the input, while some damaged strokes remain unrepaired. Limited changes to intact regions favor U-Fidelity. NIQE measures overall image quality. Evaluating the recovery of particular strokes requires local metrics and visual comparisons.

On the same test set, SAGE achieved a U-Fidelity of **0.968**, an R-Recovery of **0.463**, and an RFS of **0.626**, reflecting its performance on both recovery and preservation under the current protocol.

### Comment 4. Which modules and parameters affect performance, and how were their contributions tested?

**Author response**

Adding SGA with pixel-level gating enabled increases R-Recovery from **0.405** to **0.463**. Adding pixel-level gating with SGA enabled increases U-Fidelity from **0.925** to **0.968**. With both components disabled, RFS is **0.472**, compared with **0.626** for the full model. These experiments show the contributions of SGA and pixel-level gating under the current configuration. The individual gains of the remaining modules and sensitivity to hyperparameter choices require further validation.

### Comment 5. How should recovery and fidelity be balanced for different uses? Can preservation or readability enhancement be performed independently, and what is the worst-case failure?

**Author response**

For archival preservation, the original scan can be retained and automatic stroke completion can be avoided in regions with insufficient evidence. For a reading copy, local repair can be applied where sufficient context is available, with the original scan retained for verification. If visibility is the only goal, contrast can be adjusted on the reading copy while preserving existing strokes.

A particularly consequential failure is a visually plausible added stroke that changes a character or its meaning. In such uncertain regions, the original record should be retained and any repaired areas clearly marked.

### Comment 6. Were additional damage types and handwriting styles evaluated, and do the metrics agree with expert judgments?

**Author response**

We added experiments on historical Chinese document patches from HDR28K and Manchu manuscript pages with simulated naturalistic damage. SAGE obtained RFS values of **0.269** and **0.604**, respectively. These experiments provide additional evidence about performance on another writing system and on damage modeled on patterns observed in historical documents. Severe stroke loss, overlapping characters, fading, staining, and different handwriting styles still require separate evaluation.

In a small-scale expert evaluation, SAGE achieved at least partial damaged-stroke recovery in 100% of judgments, compared with 57.1%–78.6% for the baselines. For intact strokes, its faithful-preservation rate was 100%, compared with 42.9% for Blind-Omni, the strongest baseline on this criterion. Quantifying agreement between expert judgments and the regional metrics would require a larger evaluation with paired expert ratings and metric scores.

## Closing Remarks

SAGE achieved the highest R-Recovery and RFS among the methods compared on both sets of supplementary samples. We will specify the samples and conditions to which these conclusions apply and provide further details on data construction, evaluation, and inference to support reproducibility.

For the original synthetic benchmark, experts reviewed the generated degradations for visual realism. The small-scale expert evaluation examined the restored strokes. We will clarify the dataset construction process and release the degradation generation pipeline. We also plan to develop additional Manchu datasets with simulated naturalistic damage.
