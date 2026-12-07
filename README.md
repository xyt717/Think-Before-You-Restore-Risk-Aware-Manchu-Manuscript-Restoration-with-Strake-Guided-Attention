# Author Response to Reviewers

**Manuscript:** *Think Before You Restore: Risk-Aware Manchu Manuscript Restoration with Stroke-Guided Attention*  
**Paper ID:** 12837  
**Conference:** ICASSP 2027

---

## General Response

We sincerely thank the reviewers for their careful evaluation of our manuscript and for their constructive comments. We have considered the comments in relation to the current experimental results, dataset construction procedure, model design, and training configuration. The responses below follow the evidence and results available in the submitted work.

For clarity, each item contains the reviewer's original comment, a Chinese translation for reference, and our response in English and Chinese. Where additional validation has not yet been conducted, we explicitly describe it as future work or as a limitation rather than presenting it as a completed experiment.

---

# Reviewer 1

**Overall recommendation: Weak Accept**

## Comment 1. Limitations of the proposed fidelity-aware evaluation metrics

### Reviewer's comment (English)

R-Recovery, U-Fidelity and RFS rely on ground-truth degradation masks (\(M_R\)) for regional computation. Such pixel-level damage annotations are unavailable for real-world unlabeled ancient manuscripts. The authors should explicitly discuss this critical limitation: these metrics can only serve as offline benchmark metrics on annotated synthetic/paired datasets and cannot be directly deployed for real cultural-heritage material evaluation.

### 中文翻译

R-Recovery、U-Fidelity 和 RFS 在进行区域计算时依赖真实标注的退化掩码（\(M_R\)）。对于现实中没有标注的古代手稿，这类像素级损伤标注通常无法获得。作者应明确讨论这一关键局限性：这些指标只能作为离线基准评价指标，用于具有标注信息的合成数据集或配对数据集，而不能直接用于真实文化遗产材料的评价。

### Author Response (English)

We agree that the proposed region-aware metrics require degradation-region annotations and therefore cannot be directly computed for real-world manuscripts when pixel-level degradation masks are unavailable. In our current experimental protocol, the paired reference pages and degradation masks are retained by the data-generation procedure, allowing the recovery and preservation metrics to be computed under controlled evaluation conditions. These masks are used for training supervision and quantitative evaluation; they are not provided to SAGE-Restore at inference time.

The test set contains 90 samples with synthetic occlusions in text regions, 26 samples with text-like interference added to blank regions, and 4 samples without added interference. The 26 blank-region interference samples and the 4 clean samples are used to examine whether the model introduces unnecessary changes when there is no target stroke to recover. Accordingly, the proposed metrics should be understood as offline evaluation measures for annotated, paired data, rather than metrics that can be directly applied to unannotated historical materials.

We will make this scope explicit in the revised manuscript and discuss the need for alternative assessment procedures, such as expert assessment, when evaluating real historical manuscripts without pixel-level degradation annotations.

### 作者回复（中文）

我们认同，所提出的区域感知评价指标需要退化区域标注，因此，当真实手稿缺少像素级退化掩码时，无法直接计算这些指标。在当前实验方案中，数据生成程序保留了配对参考页面和退化掩码，使得我们能够在可控评价条件下计算恢复与保真指标。这些掩码用于训练监督和定量评价；在推理阶段，SAGE-Restore 不需要输入这些掩码。

测试集包含 90 个文字区域合成遮挡样本、26 个空白区域类文字干扰样本，以及 4 个未添加干扰的样本。26 个空白区域干扰样本和 4 个干净样本用于考察模型在没有目标笔画需要恢复时，是否会引入不必要的改动。因此，所提出的指标应被理解为适用于带标注配对数据的离线评价指标，而不是能够直接应用于未标注历史材料的指标。

我们将在修订稿中明确这一适用范围，并讨论在缺少像素级退化标注的真实历史手稿上，采用专家评价等替代评价方式的必要性。

### Planned manuscript changes

- Clarify that the proposed metrics require paired references and region annotations.
- Distinguish the use of degradation masks in training, quantitative evaluation, and inference.
- State that direct evaluation on unannotated real historical manuscripts remains outside the current metric protocol.

---

## Comment 2. Ambiguity about the nature of dataset degradations

### Reviewer's comment (English)

It remains unclear whether the degradations in the Manchu manuscript test set are real historical damages or synthetic simulated artifacts. If most test samples are synthetically degraded, the generalization performance toward real-world heavily corrupted Manchu documents is not well-validated. The authors should clarify data construction details in revision.

### 中文翻译

目前仍不清楚满文手稿测试集中的退化究竟是真实历史损伤，还是通过合成方式模拟生成的退化伪影。如果测试样本大多是合成退化数据，那么模型在现实中面对严重损坏的满文文档时，其泛化性能尚未得到充分验证。作者应在修订稿中澄清数据构建细节。

### Author Response (English)

Thank you for pointing out that the source of the manuscript pages and the source of the degradations should be distinguished more clearly. The test pages are derived from Manchu manuscripts, whereas the ink-like occlusions and text-like interference used in the current experiments are synthetically generated. Specifically, masks with shapes resembling Manchu strokes are used to create occlusions in text regions, and text-like interference is added to blank regions to test whether the model can distinguish regions that genuinely require stroke recovery from regions that should remain unchanged.

The test set consists of 90 text-region synthetic-occlusion samples, 26 blank-region text-like-interference samples, and 4 samples without added interference. Each sample uses the page before the corresponding interference is applied as its paired reference, and the generation procedure records the pixel-level mask used to introduce the interference.

We will clarify these details in the revised experimental setup. The current protocol evaluates selective restoration under controlled synthetic degradations with paired references and known degradation locations. It does not establish performance on naturally occurring historical damage. Natural damage, including fading, ink bleeding, stains, and paper deterioration, requires further validation on real damaged pages.

### 作者回复（中文）

感谢审稿人指出，手稿页面的来源与退化的来源需要更加清楚地区分。测试页面来源于满文手稿，而当前实验中使用的墨迹状遮挡和类文字干扰由程序合成生成。具体而言，我们使用形态类似满文笔画的掩膜在文字区域构造遮挡，并在空白区域添加类文字干扰，以检验模型能否区分真正需要恢复笔画的区域与应当保持不变的区域。

测试集由 90 个文字区域合成遮挡样本、26 个空白区域类文字干扰样本，以及 4 个未添加干扰的样本组成。每个样本均以施加相应干扰之前的页面作为配对参考图，数据生成程序同时记录用于引入干扰的像素级掩膜。

我们将在修订稿的实验设置中澄清这些细节。当前实验方案是在具有配对参考图和已知退化位置的可控合成退化条件下评价选择性修复能力，并不能据此证明模型在自然形成的历史损伤上也具有相同表现。对于褪色、渗墨、污渍和纸张破损等自然损伤，仍需使用真实受损页面进行进一步验证。

### Planned manuscript changes

- Explicitly distinguish manuscript-page provenance from degradation generation.
- Report the test-set composition and the paired-reference/mask construction procedure.
- Limit the current generalization claim to the controlled degradation setting.

---

# Reviewer 2 (Reviewer ID: 5EC3)

## Comment 1. Dataset units, source-page separation, references, and degradation masks

### Reviewer's comment (English)

The dataset description leaves several basic questions unanswered. Are the 600/120/120 samples pages or crops? How are original pages or document sources separated across splits? How are clean ground truth and degradation masks obtained? The distinction between synthetic and real degradation should be explicit. These details are central to interpreting the regional recovery measurements and training supervision.

### 中文翻译

目前的数据集描述仍有若干基本问题没有得到解答。600/120/120 个样本究竟是完整页面还是裁剪图块？训练集、验证集和测试集之间如何隔离原始页面或文档来源？干净真实参考图和退化掩码如何获得？合成退化与真实退化之间的区别应明确说明。这些细节对于理解区域恢复测量结果和训练监督至关重要。

### Author Response (English)

The numbers 600/120/120 refer to the numbers of full-page samples in the training, validation, and test sets, respectively. They correspond to 70/15/15 distinct source pages. Multiple sample variants may be generated from one source page, but all variants derived from the same source page are kept in the same split. The 512 × 512 resolution refers to the image crops used during training, not to the unit used to count the dataset samples. Thus, samples are counted as full-page variants, while split separation is performed at the source-page level.

For each sample, the page before the corresponding synthetic interference is applied serves as the paired clean reference. The data-generation program applies masks shaped like Manchu strokes to create synthetic occlusions in text regions or adds text-like interference to blank regions. The pixel-level interference mask is saved by the generation procedure. Text-region samples provide target-stroke restoration supervision, whereas blank-region interference samples and samples without added interference do not have target-stroke restoration labels.

The test set contains 90 text-region synthetic-occlusion samples, 26 blank-region text-like-interference samples, and 4 samples without added interference. We will clarify the sample unit, crop size, source-page-level split procedure, paired-reference construction, and the distinction between interference masks and target-stroke restoration labels in the revised manuscript. The current dataset records support source-page-level separation; the provenance of the volumes or document collections associated with different source pages will be clarified to the extent supported by the available records.

### 作者回复（中文）

600/120/120 分别表示训练集、验证集和测试集中的整页样本数，对应 70/15/15 张不同的源页。一个源页可以生成多个样本变体，但同一源页生成的全部变体均保留在同一个数据集合中。512 × 512 指训练时使用的图像裁剪尺寸，而不是数据集样本计数的单位。因此，样本数按整页变体统计，而数据集合之间按源页进行隔离。

对于每个样本，施加相应合成干扰之前的页面作为配对干净参考图。数据生成程序使用形态类似满文笔画的掩膜，在文字区域构造合成遮挡，或在空白区域添加类文字干扰，同时保存像素级干扰掩膜。文字区域样本提供目标笔画修复监督，而空白区域干扰样本和未添加干扰的样本不具有目标笔画修复标签。

测试集包含 90 个文字区域合成遮挡样本、26 个空白区域类文字干扰样本，以及 4 个未添加干扰的样本。我们将在修订稿中澄清样本单位、裁剪尺寸、源页级划分程序、配对参考图构造方式，以及干扰掩膜与目标笔画修复标签之间的区别。现有数据清单支持源页级隔离；对于不同源页所属册卷或文献集合的来源信息，我们将在现有记录能够支持的范围内进一步说明。

### Planned manuscript changes

- Define 600/120/120 as full-page sample counts and 512 × 512 as the training crop size.
- Describe the 70/15/15 source-page split and keep variants of one source page in a single split.
- Explain paired clean references, synthetic interference masks, and target-stroke labels separately.
- Clarify source provenance only to the extent supported by the available records.

---

## Comment 2. Interpretation and aggregation of local recovery and fidelity metrics

### Reviewer's comment (English)

The interpretation of RR and RFS also needs care. RR already multiplies local recovery by UF, and RFS subsequently combines RR with UF. Thus, the highest RR does not independently establish the highest local recovery. Please report the uncombined local recovery component and specify per-image versus dataset aggregation, pixel normalization, and handling of empty masks, particularly for clean negatives. Although lambda = 0.8 is given, these other conventions are needed to reproduce the metric.

### 中文翻译

RR 和 RFS 的解释也需要谨慎。RR 已经将局部恢复率与 UF 相乘，而 RFS 又进一步将 RR 与 UF 结合。因此，RR 最高并不能独立证明未加权局部恢复率最高。请报告未结合保真度的局部恢复分量，并说明指标是逐图计算还是在数据集层面聚合、像素归一化方式，以及空掩膜的处理方式，尤其是干净负样本的处理。虽然论文给出了 λ = 0.8，但要复现指标，还需要明确上述其他约定。

### Author Response (English)

We agree that the highest R-Recovery value does not, by itself, establish the highest unweighted local recovery. In our evaluation, the local recovery component \(R_{\mathrm{local}}\) and the average U-Fidelity (UF) are first computed at the dataset level, and R-Recovery (RR) is then obtained by multiplying these two quantities. RFS is the harmonic-mean-style combination of RR and UF; it is therefore also affected by fidelity.

Using the rounded values reported in Table 2, the unweighted local recovery can be approximately inferred as 0.513 for GSDM (0.420/0.819) and 0.478 for SAGE-Restore (0.463/0.968). Thus, GSDM achieves a larger reduction in pixel error within the target regions, whereas SAGE-Restore achieves higher fidelity in regions that should be preserved (0.968 versus 0.819). After fidelity weighting, SAGE-Restore obtains a higher RR (0.463 versus 0.420) and RFS (0.626 versus 0.555). These inferred local-recovery values are approximate because they are calculated from the rounded Table 2 values. We will report the unweighted local-recovery component from the final evaluation records and revise the interpretation to state that SAGE-Restore achieves a better recovery–fidelity balance under the current evaluation protocol, rather than claiming the highest unweighted local recovery.

For computation, RGB pixel values are normalized to [0, 1]. Local recovery is calculated by aggregating the pre-restoration and post-restoration regional absolute errors relative to the paired reference over valid restoration pixels, and then computing the relative error reduction. The 90 samples with valid target-stroke restoration regions contribute to local-recovery computation, while all 120 test samples contribute to UF computation. The 26 blank-region interference samples have synthetic interference masks but no target-stroke restoration labels; they are therefore considered together with the 4 clean samples when evaluating unnecessary modifications. We will specify the normalization, aggregation order, and handling of samples without valid target-stroke regions in the revised evaluation protocol.

### 作者回复（中文）

我们认同，最高的 R-Recovery 数值本身并不能证明未加权局部恢复率最高。在本文的评价中，首先在数据集层面计算局部恢复分量 \(R_{\mathrm{local}}\) 和平均 U-Fidelity（UF），随后将二者相乘得到 R-Recovery（RR）。RFS 则采用 RR 与 UF 的调和平均形式，因此同样会受到保真度的影响。

根据表 2 中已经舍入的数值近似反推，GSDM 的未加权局部恢复率约为 0.513（0.420/0.819），SAGE-Restore 约为 0.478（0.463/0.968）。因此，GSDM 在目标区域内取得了更大的像素误差降幅，而 SAGE-Restore 在应保留区域取得了更高的保真度（0.968 对 0.819）。在计入保真度后，SAGE-Restore 获得了更高的 RR（0.463 对 0.420）和 RFS（0.626 对 0.555）。这些未加权局部恢复率是根据表 2 中已舍入的数值近似推算的。我们将在结果部分根据最终评测记录报告未加权局部恢复分量，并将结论调整为：在当前评价协议下，SAGE-Restore 获得了更好的恢复与保真平衡，而不是声称其未加权局部恢复率最高。

计算时，RGB 像素值归一化至 [0, 1]。局部恢复率通过对有效恢复像素上的修复前、修复后区域绝对误差进行汇总，并相对于配对参考图计算误差降幅得到。90 个具有有效目标笔画修复区域的样本参与局部恢复计算，全部 120 个测试样本参与 UF 计算。26 个空白区域干扰样本虽然具有合成干扰掩膜，但没有目标笔画修复标签，因此与 4 个干净样本一起用于评价模型是否造成不必要的改动。我们将在修订后的评价协议中明确像素归一化方式、误差聚合顺序，以及没有有效目标笔画修复区域的样本如何处理。

### Planned manuscript changes

- Report the unweighted \(R_{\mathrm{local}}\) component separately using the final evaluation records.
- Identify the values inferred from rounded table entries as approximate.
- Explain dataset-level aggregation, RGB normalization, and the 90/120 sample participation in the respective metrics.
- Clarify the treatment of blank-region interference samples and clean negatives.

---

## Comment 3. Baseline selection, comparison fairness, and inference settings

### Reviewer's comment (English)

Comparison fairness also needs clarification. Please give baseline checkpoints, adaptation data, resolution, and relevant inference settings, as well as the definitions and internal parameters of the training sub-losses. The related-work discussion should explain the task and input-condition differences from the closest historical-document restoration methods already cited and justify the comparator selection. A small expert assessment of restored strokes would help check whether the metric gains correspond to faithful character restoration.

### 中文翻译

对比实验的公平性也需要进一步澄清。请提供基线模型的权重检查点、适配数据、输入分辨率及相关推理设置，同时说明训练子损失的定义和内部参数。相关工作部分应解释本文任务与已引用的最接近的历史文档修复方法在任务和输入条件上的差异，并说明选择这些对比方法的理由。对修复笔画进行小规模专家评价，将有助于检验指标提升是否对应于忠实的字符修复。

### Author Response (English)

We selected Blind-Omni as a representative blind image inpainting method, GSDM as a text-image restoration method, and DiffBIR and HYPIR as general image-restoration methods. All four baselines use their official implementations and the pretrained weights provided or specified by their respective projects; none is fine-tuned on the Manchu training set. SAGE-Restore is trained using our Manchu training set. Therefore, Table 2 compares a task-specific model with off-the-shelf pretrained methods on the same test set and under the same evaluation protocol. Each method uses its applicable inference configuration, and its output is aligned with the corresponding reference page before scoring.

The inference configurations used in our experiments are as follows:

| Baseline | Inference configuration |
|---|---|
| Blind-Omni | The degraded image is directly fed into the official pretrained model, and the model output is evaluated. |
| GSDM | The official structure-prediction and restoration modules are used. Structural guidance is predicted from the degraded input. The input resolution is 64 × 256 (height × width), with one sampling step; no ground-truth degradation mask is provided at inference. |
| DiffBIR | The official v2.1 implementation is used in denoising mode with a 1× scale. Captions are generated by LLaVA; `cfg_scale = 8` and `noise_aug = 0`. The cleaning module uses a tile size of 256 and stride 128; VAE encoding/decoding uses a tile size of 256; the diffusion module uses a tile size of 512 and stride 256. |
| HYPIR | The official weights based on Stable Diffusion 2.1 Base are used. The LoRA rank is 256; `model_t` and `coeff_t` are both 200. Inference uses 4× upscaling, tile size 512, stride 256, and random seed 231. The output is resized to the reference-page dimensions before evaluation. |

For related historical-document restoration methods, the task and input conditions should be distinguished. For example, the cited DiffHDR restoration procedure uses the content and location of the character to be repaired, whereas SAGE-Restore performs blind inference using only the degraded page. We will clarify this distinction and provide traceable checkpoint identifiers, input configurations, inference parameters, and output-alignment procedures to improve reproducibility.

SAGE-Restore is trained for 30 epochs. The encoder is frozen for the first 3 epochs. Training uses 512 × 512 crops, batch size 1, and 4 gradient-accumulation steps. The overall training objective consists of seven weighted terms:

| Loss term | Weight |
|---|---:|
| Gating loss | 1 |
| Recovery loss on the target restoration region of the final output | 5 |
| Recovery loss on the target restoration region of the candidate output | 2 |
| Preservation loss on the keep region of the final output | 5 |
| Preservation loss on the keep region of the candidate output | 2 |
| Edge loss | 1 |
| Whole-image L1 loss | 0.5 |

The candidate image is the decoded restoration result before pixel-level gating and fusion with the input. Within the gating loss, the coefficients for patch-level focal BCE, patch-level Tversky, and pixel-level focal BCE are 1, 0.5, and 0.5, respectively. Focal BCE uses \(\gamma = 2.0\). The Tversky coefficients for false positives and false negatives are \(\alpha = 0.7\) and \(\beta = 0.3\), respectively. In the structure-weighted recovery term, the weights for dark pixels and target edges are 4 and 2, respectively.

Regarding expert assessment, we agree that pixel-based metrics alone cannot fully establish character-level fidelity. A small-scale blinded expert assessment is planned as further validation. The same image regions will be shown to evaluators familiar with Manchu, with method names hidden. Evaluators will separately judge whether damaged strokes are correctly restored and whether intact strokes are unintentionally modified; an “unable to judge” option will be provided. The agreement between expert judgments and local recovery, U-Fidelity, and RFS will then be examined. This assessment has not yet been completed, and we will describe it as planned validation rather than as an existing experimental result.

### 作者回复（中文）

我们选择 Blind-Omni 代表盲图像修补方法，选择 GSDM 代表文字图像修复方法，选择 DiffBIR 和 HYPIR 代表通用图像复原方法。四种基线均使用各自官方实现及其提供或指定的预训练权重，均未使用满文训练集进行微调。SAGE-Restore 则使用本文的满文训练集进行训练。因此，表 2 比较的是任务专用模型与现成预训练方法在同一测试集、同一评价协议下的表现。各方法采用适用于自身模型的推理配置，并在评分前将输出与对应参考页面对齐。

本实验采用的推理配置如下：

| 基线方法 | 推理配置 |
|---|---|
| Blind-Omni | 将退化图像直接输入官方预训练模型，并对模型输出进行评价。 |
| GSDM | 使用官方结构预测和修复模块，由退化输入自行预测结构引导信息。输入分辨率为 64 × 256（高 × 宽），采样步数为 1；推理时不提供真实退化掩码。 |
| DiffBIR | 使用官方 v2.1 实现的去噪模式，放大倍率为 1×。使用 LLaVA 生成描述，`cfg_scale = 8`，`noise_aug = 0`。清理模块分块尺寸为 256、步长为 128；VAE 编解码分块尺寸为 256；扩散模块分块尺寸为 512、步长为 256。 |
| HYPIR | 使用基于 Stable Diffusion 2.1 Base 的官方权重。LoRA 秩为 256，`model_t` 和 `coeff_t` 均为 200。采用 4× 放大、512 分块、256 步长和随机种子 231。评价前将输出缩放至参考页面尺寸。 |

对于相关历史文档修复方法，需要区分其任务和输入条件。例如，已引用的 DiffHDR 修复流程使用待修复字符的内容和位置信息，而 SAGE-Restore 在盲推理时只接收退化页面。我们将在修订稿中明确这一差异，并补充可追溯的权重标识、输入配置、推理参数和输出对齐流程，以提高实验的可复现性。

SAGE-Restore 共训练 30 轮，前 3 轮冻结编码器。训练使用 512 × 512 裁剪、批大小 1 和 4 步梯度累积。整体训练目标由七项加权损失组成：

| 损失项 | 权重 |
|---|---:|
| 门控损失 | 1 |
| 最终输出在目标修复区域的恢复损失 | 5 |
| 候选图在目标修复区域的恢复损失 | 2 |
| 最终输出在应保留区域的保留损失 | 5 |
| 候选图在应保留区域的保留损失 | 2 |
| 边缘损失 | 1 |
| 全图 L1 损失 | 0.5 |

候选图是经过解码生成、但尚未通过像素级门控与输入融合的修复结果。在门控损失内部，图块级 focal BCE、图块级 Tversky 和像素级 focal BCE 的系数分别为 1、0.5 和 0.5。Focal BCE 使用 \(\gamma = 2.0\)。Tversky 中假阳性和假阴性的系数分别为 \(\alpha = 0.7\) 和 \(\beta = 0.3\)。结构加权恢复项中，暗像素和目标边缘的加权系数分别为 4 和 2。

关于专家评价，我们认同仅凭像素指标无法充分证明字符层面的忠实度。我们计划通过小规模盲评进行进一步验证：向熟悉满文的评价者展示相同样本位置的局部图像，并隐藏方法名称；评价者分别判断受损笔画是否得到正确恢复、完好笔画是否遭到非预期修改，同时提供“无法判断”选项。随后分析专家判断与局部恢复率、U-Fidelity 和 RFS 之间的一致性。该评价目前尚未完成，我们会将其表述为计划开展的验证，而不是已有实验结果。

### Planned manuscript changes

- Explain baseline selection, pretrained-weight use, lack of Manchu fine-tuning for the four baselines, and output alignment.
- Add the inference settings and SAGE-Restore training-loss definitions and weights.
- Clarify the task/input difference between DiffHDR and blind SAGE-Restore inference.
- Describe expert assessment as planned validation unless it has actually been completed.

---

## Comment 4. Document-specific local errors and the positioning of the proposed metrics

### Reviewer's comment (English)

The restoration and image-quality references are relevant. The discussion should also account for document-specific local errors when positioning the proposed metrics. Please reconcile PSNR 26.080 in the text with 26.077 in the tables. I remain unconvinced by the main claims until the data provenance, metric interpretation, and baseline protocols are clarified.

### 中文翻译

论文引用的图像修复和图像质量评价文献是相关的。在阐述所提出指标的定位时，讨论还应考虑文档特有的局部错误。请统一正文中的 PSNR 26.080 与表格中的 26.077。在数据来源、指标解释和基线实验协议得到澄清之前，我仍然无法信服论文的主要结论。

### Author Response (English)

We agree that region-based pixel metrics have limitations when applied to document-specific structural errors. The proposed metrics quantify pixel-error reduction in target regions and unintended modifications in regions that should be preserved. However, a small local error, such as a missing stroke segment, an incorrectly connected pair of strokes, or an added stroke absent from the reference, may affect relatively few pixels while changing the perceived character structure. We will make this limitation explicit and clarify that the proposed metrics provide evidence about regional recovery and preservation, but do not by themselves fully establish character-level correctness.

We also confirm that the PSNR value for SAGE-Restore in the submitted results is 26.077 dB. We will correct the 26.080 dB value in the text to 26.077 dB and make the displayed precision consistent across the main text and tables.

The clarifications concerning dataset construction, metric computation, and baseline protocols are addressed in the responses above. We will revise the manuscript to make the evidence and the scope of the conclusions more explicit.

### 作者回复（中文）

我们认同，区域像素指标在评价文档特有的结构错误时存在局限。所提出的指标能够量化目标区域内的像素误差下降，以及应保留区域中的非预期改动。然而，局部的小范围错误，例如漏掉一小段笔画、错误连接两段笔画，或生成参考图中不存在的笔画，可能只影响较少像素，却改变字符的结构判断。我们将在修订稿中明确这一局限，并说明所提出的指标能够提供区域恢复与内容保留方面的证据，但不能单独充分证明字符层面的正确性。

我们同时确认，投稿结果中 SAGE-Restore 的 PSNR 数值为 26.077 dB。我们将把正文中的 26.080 dB 更正为 26.077 dB，并统一正文和表格中的显示精度。

关于数据集构建、指标计算和基线实验协议的澄清，已在上述回复中分别说明。我们将修订论文，使实验依据和结论适用范围更加明确。

### Planned manuscript changes

- Discuss document-specific structural errors and the limits of pixel-based metrics.
- Correct PSNR from 26.080 dB to 26.077 dB throughout the manuscript.
- Align the claims with the clarified data, metric, and baseline evidence.

---

# Reviewer 3 (Reviewer ID: 765A)

## Comment 1. Over-complicated pipeline and the contribution of individual components

### Reviewer's comment (English)

The proposed framework seems quite heavy. It requires an encoder, a feature addition module, a gate-conditioned decoder, a patch-level repair head, a pixel-level refinement (with a separate gate head and bilinear upsampling), and final Hann blending. For a conference paper, this feels like stacking too many engineering tricks to solve a single problem.

### 中文翻译

所提出的框架看起来相当复杂。它包含编码器、特征相加模块、门控条件解码器、图块级修复头、像素级细化模块（包括独立门控头和双线性上采样），以及最后的 Hann 融合。对于一篇会议论文而言，评审认为这似乎堆叠了过多工程技巧来解决一个问题。

### Author Response (English)

The framework follows three functional stages: assessing where restoration is needed, generating a restoration candidate, and deciding where the candidate should be applied at the pixel level. The encoder and patch-level prediction head use stroke-related structural information to estimate restoration needs. The patch-level probabilities are mapped into the feature space and added to the encoder features to provide spatial conditioning to the decoder. The decoder then generates a candidate residual. Pixel-level gating upsamples the coarse restoration assessment and refines its boundaries using grayscale information from the input, thereby controlling where and to what extent the candidate residual is applied. Hann-window blending is used to combine overlapping tiles during full-page inference and reduce tile-boundary artifacts.

Table 3 provides paired ablations of the two core components. When pixel-level gating is retained, adding SGA increases R-Recovery from 0.405 to 0.463. When SGA is retained, adding pixel-level gating increases U-Fidelity from 0.925 to 0.968. These comparisons support the contributions of SGA and pixel-level gating under the current configuration: SGA improves the weighted recovery behavior, while pixel-level gating helps reduce unintended modifications to intact regions.

We acknowledge that the original manuscript did not sufficiently distinguish the roles of restoration assessment, candidate generation, and pixel-level fusion. We will clarify this functional relationship in the method and ablation descriptions. The current ablation results support the two core components, SGA and pixel-level gating; the independent benefits and computational costs of the remaining implementation steps have not been separately quantified and require further study.

### 作者回复（中文）

该框架包含三个功能阶段：判断哪些位置需要修复、生成修复候选结果，以及在像素层面决定候选结果应当施加的位置。编码器和图块级预测头利用笔画结构信息估计修复需求。图块级概率被映射到特征空间，并与编码器特征相加，为解码器提供空间条件。随后，解码器生成候选残差。像素级门控将粗粒度修复预测上采样，并利用输入图像的灰度信息细化边界，从而控制候选残差施加的位置和程度。Hann 窗加权融合用于整页推理时合并重叠图块，以减少图块边界伪影。

表 3 对两个核心组件进行了成对消融。在保留像素级门控的情况下，加入 SGA 使 R-Recovery 从 0.405 提高到 0.463。在保留 SGA 的情况下，加入像素级门控使 U-Fidelity 从 0.925 提高到 0.968。这些对照结果支持了 SGA 和像素级门控在当前配置下的作用：SGA 有助于改善加权恢复表现，而像素级门控有助于减少对完好区域的非预期修改。

我们承认，原稿没有充分区分修复需求评估、候选结果生成和像素级融合各自的作用。我们将在方法和消融实验说明中澄清这些功能之间的关系。现有消融结果支持两个核心组件 SGA 和像素级门控的贡献；其余实现步骤的独立收益和计算开销尚未分别量化，仍需进一步研究。

### Planned manuscript changes

- Explain the three functional stages and the role of each implementation component.
- Highlight the paired ablation evidence for SGA and pixel-level gating.
- Avoid claiming that every implementation step has independently demonstrated a performance gain.

---

## Comment 2. Limited generalization due to the use of a single dataset

### Reviewer's comment (English)

All experiments are conducted on a single, custom-built Manchu manuscript dataset. Historical documents have massive variations (e.g., Latin, Chinese, Arabic scripts, different paper textures). Without validating on at least one public historical document dataset (e.g., DIBCO or other manuscript datasets), the claim of generalizability is weak.

### 中文翻译

所有实验均在一个自行构建的满文手稿数据集上进行。历史文档存在很大的差异，例如拉丁字母、中文、阿拉伯文等不同文字体系，以及不同的纸张纹理。如果没有至少在一个公开历史文档数据集（例如 DIBCO 或其他手稿数据集）上进行验证，那么论文关于泛化能力的主张就缺乏足够说服力。

### Author Response (English)

This work focuses on selective restoration of Manchu manuscripts. The specific challenge we investigate is whether a model can restore target regions while protecting original handwriting when the interfering patterns resemble Manchu strokes. To study this under controlled conditions, we construct degradations using masks with Manchu-stroke-like shapes and split the training, validation, and test sets at the source-page level. All variants from the same source page are kept in the same split.

The current results therefore support selective restoration on unseen Manchu source pages under the degradation settings used in this study. They do not establish cross-source generalization to independent manuscript collections, transfer to other writing systems, or robustness to different paper conditions. We will narrow the wording of the generalization claims accordingly. Validation on independently sourced Manchu manuscripts and public historical-document datasets remains future work. For public benchmarks designed primarily for document binarization, we will also clarify how their evaluation objectives differ from the stroke-recovery and intact-content-preservation objectives considered in this work.

### 作者回复（中文）

本文聚焦于满文手稿的选择性修复。我们研究的具体问题是：当干扰形态与满文笔画相似时，模型能否在修复目标区域的同时保护原始手写内容。为在可控条件下研究这一问题，我们使用形态类似满文笔画的掩膜构造退化，并在源页层面划分训练集、验证集和测试集。同一源页生成的全部变体均保留在同一个集合中。

因此，当前结果支持的是模型在本文所采用的退化设置下，对未参与训练的满文源页进行选择性修复的表现。这些结果并不能证明模型具有对独立手稿集合的跨来源泛化能力、向其他文字体系的迁移能力，或对不同纸张条件的鲁棒性。我们将相应收窄论文中关于泛化能力的表述。对独立来源满文手稿和公开历史文档数据集的验证仍属于后续工作。对于主要面向文档二值化设计的公开基准，我们也将说明其评价目标与本文关注的笔画恢复和完好内容保留目标之间的差异。

### Planned manuscript changes

- Limit the generalization claim to unseen Manchu source pages under the current synthetic-degradation protocol.
- State that cross-source, cross-script, and cross-paper-condition validation remains future work.
- Explain the task difference when discussing public binarization benchmarks.

---

## Comment 3. Reliance on synthetic degradations

### Reviewer's comment (English)

The paper mentions the test set includes ink occlusions and text-like degradations. Are these real degradations or synthetically generated? If they are synthetic (e.g., generated masks), the performance might not translate well to real-world historical damages, which are often much more complex.

### 中文翻译

论文提到测试集包含墨迹遮挡和类文字退化。这些是真实退化，还是合成生成的？如果它们是合成的（例如由生成掩膜构造），那么模型性能可能无法很好地迁移到现实历史损伤中，因为真实损伤通常更加复杂。

### Author Response (English)

The manuscript pages used in testing are derived from Manchu manuscripts, but the ink-like occlusions and text-like interference introduced in the experiments are generated programmatically. We use masks with shapes resembling Manchu strokes to create occlusions in text regions, and add text-like interference to blank regions. This design tests whether the model can identify regions that genuinely require restoration rather than modifying regions where similar-looking interference should be removed or ignored.

The test set contains 90 samples with synthetic occlusions in text regions, 26 samples with text-like interference in blank regions, and 4 samples without added interference. Each sample is paired with the page before the corresponding interference is applied, and the generation procedure records the locations of the introduced interference.

We will clarify that this protocol evaluates restoration and preservation under controlled synthetic interference with paired references and known interference locations. Naturally occurring historical damage may involve fading, ink bleeding, stains, and paper deterioration, which are more complex and have not yet been validated by the current experiments. Evaluation on naturally damaged pages remains necessary future work.

### 作者回复（中文）

测试所使用的手稿页面来源于满文手稿，但实验中引入的墨迹状遮挡和类文字干扰由程序生成。我们使用形态类似满文笔画的掩膜在文字区域构造遮挡，并在空白区域添加类文字干扰。该设计用于检验模型能否识别真正需要修复的区域，而不是修改那些外观相似、但应当去除或忽略的干扰区域。

测试集包含 90 个文字区域合成遮挡样本、26 个空白区域类文字干扰样本，以及 4 个未添加干扰的样本。每个样本均与施加相应干扰之前的页面配对，数据生成程序记录所引入干扰的位置。

我们将在修订稿中明确，该实验方案是在具有配对参考图和已知干扰位置的可控合成干扰条件下，评价模型的恢复与保真能力。自然形成的历史损伤可能涉及褪色、渗墨、污渍和纸张破损，其复杂程度更高，目前实验尚未对这些情况进行验证。使用自然受损页面开展评价仍是必要的后续工作。

### Planned manuscript changes

- Explicitly state which parts of the test data are synthetic.
- Describe the purpose and composition of the three test subsets.
- Acknowledge that naturally occurring complex damage has not yet been validated.

---

# Reviewer 4 (Reviewer ID: 5E28)

## Comment 1. Restoration regions and regions of interest for digitization

### Reviewer's comment (English)

The proposed SAGE-Restore framework introduces a selective restoration strategy that distinguishes between regions requiring restoration and those that should remain unchanged. For the same, parameters such as R-Recovery and U-Fidelity are introduced. Do the regions of restoration also indicate the region of interest? Certain parts of these manuscripts are more vital for digitization of documents as compared to others (for instance background). Are these considerations taken into consideration during the restoration process?

### 中文翻译

所提出的 SAGE-Restore 框架引入了一种选择性修复策略，用于区分需要修复的区域和应当保持不变的区域，并为此引入 R-Recovery 和 U-Fidelity 等指标。那么，修复区域是否也代表文档数字化中的感兴趣区域？对于这些手稿而言，某些部分在文档数字化过程中可能比其他部分更加重要，例如背景。修复过程中是否考虑了这些因素？

### Author Response (English)

The restoration region in our task is determined by whether degradation affects a stroke that needs to be recovered. Intact body-text strokes are also important for document digitization, but they belong to the regions that should be preserved rather than restored. For example, when a stroke is partially occluded by ink-like interference, the occluded part is a restoration target, while the adjacent visible part should remain unchanged.

Stroke structure is considered in both the model and the evaluation. The model takes grayscale, dark-stroke, and edge information as input, uses Stroke-Guided Attention to estimate local restoration needs, and then uses pixel-level gating to determine where and to what extent the restoration candidate is applied. In evaluation, U-Fidelity separately accounts for strokes and background in the keep region, with weights of 0.8 and 0.2, respectively. This weighting penalizes unintended changes to intact strokes more strongly while also assessing preservation of the paper background.

We acknowledge that the original manuscript did not sufficiently distinguish restoration regions, keep regions, and regions of interest for digitization. We will clarify these concepts in the task definition and metric description. We will also explain that the current weighting distinguishes body-text strokes from background, while annotations, seals, and other document elements may require separately defined preservation priorities.

### 作者回复（中文）

本文中的修复区域由退化是否影响需要恢复的笔画决定。完好的正文笔画同样是文档数字化中需要关注的内容，但它们属于应当保留而非修复的区域。例如，当一段笔画被墨迹状干扰部分遮挡时，被遮挡的部分需要恢复，而相邻仍然可见的部分应当保持不变。

模型和评价过程都考虑了笔画结构。模型以灰度、暗笔画和边缘信息作为输入，通过笔画引导注意力估计局部修复需求，再由像素级门控决定候选修复内容施加的位置和幅度。在评价时，U-Fidelity 将应保留区域中的笔画和背景分别计算，权重分别为 0.8 和 0.2。这一权重设置使完好笔画受到非预期修改时受到更大惩罚，同时也考察纸张背景的保留情况。

我们承认，原稿没有充分区分修复区域、应保留区域与文档数字化感兴趣区域。我们将在任务定义和指标说明中澄清这些概念，并说明当前权重用于区分正文笔画与背景；批注、印章和其他文档元素可能需要单独定义保护优先级。

### Planned manuscript changes

- Define restoration regions, keep regions, and digitization regions of interest separately.
- Explain the 0.8/0.2 stroke/background weighting in U-Fidelity.
- Discuss document elements such as annotations and seals that may require separate preservation priorities.

---

## Comment 2. Trade-offs of inference without manually annotated masks

### Reviewer's comment (English)

The Stroke-Guided Attention mechanism and pixel-level gating provide a useful approach to controlling restoration intensity while maintaining the original manuscript characteristics. Avoiding manually annotated degradation masks during inference may enhance its practical applicability. However, it would be interesting to note the disadvantages of not using the manually annotated mask. A discussion is required in this regard.

### 中文翻译

笔画引导注意力机制和像素级门控为控制修复强度、保持原始手稿特征提供了一种有效方法。在推理阶段避免使用人工标注的退化掩码，可能提高实际应用价值。然而，不使用人工标注掩码也可能存在缺点，作者需要对此进行讨论。

### Author Response (English)

At inference time, SAGE-Restore receives only the degraded page. The model first estimates patch-level restoration needs from stroke and spatial cues, and then refines the patch-level prediction into a pixel-level soft gate. The degradation masks used for training and quantitative evaluation are saved by the data-generation procedure; they are not supplied to the model during inference. We will clarify the different roles of masks in training, evaluation, and inference in the revised method and experimental setup.

Avoiding manual masks also means that errors in automatic degradation localization directly affect restoration. A false negative may leave a damaged target stroke unrecovered, while a false positive may allow the candidate restoration to modify an intact stroke. Both types of errors may occur for stains that resemble genuine handwriting or for severely broken strokes with very limited context. The test set includes 26 blank-region text-like-interference samples and 4 samples without added interference to examine whether the model makes unnecessary changes when no target stroke needs restoration. We will explain the purpose of these samples and discuss how reliable manual localization, when available, could reduce certain localization-related restoration errors.

### 作者回复（中文）

在推理阶段，SAGE-Restore 只接收退化页面。模型首先根据笔画和空间线索估计图块级修复需求，再将图块级预测细化为像素级软门控。训练和定量评价所使用的退化掩码由数据生成程序保存；推理时不会将这些掩码提供给模型。我们将在修订稿的方法和实验设置中明确掩码在训练、评价和推理三个环节中的不同用途。

不使用人工掩码也意味着，自动退化定位中的错误会直接影响修复结果。漏检可能使目标受损笔画仍然无法恢复，而误检则可能使候选修复结果覆盖完好的笔画。对于外观接近真实字迹的污迹，或只剩少量上下文的严重断笔，这两类错误都可能发生。测试集中加入了 26 个空白区域类文字干扰样本和 4 个未添加干扰的样本，用于考察模型在没有目标笔画需要恢复时是否产生不必要的改动。我们将在讨论中补充这些样本的设计用途，以及在人工定位可靠时可能降低哪些定位相关的修复错误。

### Planned manuscript changes

- Separate mask usage in training, evaluation, and inference.
- Discuss false-negative and false-positive localization errors.
- Explain the role of blank-region interference and clean negative samples.

---

## Comment 3. Different metric behavior of Blind-Omni

### Reviewer's comment (English)

For the Blind Omni case, it can be observed (Table 2) that R-Rec value is the worst and U-Fid is the highest. Also NIQE value is also the best amongst those under consideration. A detailed analysis is required in this regard. How such variation in parametric behavior is avoided in the case of SAGE.

### 中文翻译

对于 Blind-Omni 方法，从表 2 可以观察到，其 R-Rec 数值最差，而 U-Fid 最高。同时，其 NIQE 数值也是所有参与比较的方法中最好的。对此现象需要进行详细分析。SAGE-Restore 如何避免这种指标表现差异？

### Author Response (English)

In Table 2, Blind-Omni obtains a U-Fidelity of 0.993 and a NIQE score of 3.93, but its R-Recovery is only 0.033. The qualitative examples in Fig. 3 show that Blind-Omni largely preserves the input image, while the damaged strokes remain unrecovered. This behavior is consistent with the meanings of the three metrics. U-Fidelity measures changes in regions that should be preserved, so an output close to the input can obtain a high fidelity score. NIQE measures overall image quality without using a paired reference page to determine whether a particular stroke has been restored. R-Recovery, in contrast, reflects the recovery gain in target regions relative to the reference and includes the fidelity weighting.

SAGE-Restore estimates restoration locations through Stroke-Guided Attention and restricts the application of candidate restoration through pixel-level gating. On the same test set, it obtains an R-Recovery of 0.463, U-Fidelity of 0.968, RFS of 0.626, and NIQE of 4.06. Although its fidelity score is slightly lower than that of Blind-Omni, it achieves a much larger recovery gain in target regions and the highest composite RFS in Table 2. We will revise the explanation of Table 2 and discuss Fig. 3 to clarify why the metrics produce different rankings and what restoration behavior each ranking represents.

### 作者回复（中文）

在表 2 中，Blind-Omni 的 U-Fidelity 为 0.993，NIQE 为 3.93，但 R-Recovery 仅为 0.033。图 3 的定性示例显示，Blind-Omni 基本保留了输入图像，但受损笔画仍未得到恢复。这一现象与三个指标的含义一致。U-Fidelity 衡量应保留区域相对于输入图像的改动程度，因此，接近输入图像的结果可以获得较高的保真度分数。NIQE 衡量整体图像质量，并不使用配对参考页面判断某一笔画是否得到补全。相比之下，R-Recovery 反映目标区域相对于参考图像的恢复收益，并计入保真度权重。

SAGE-Restore 通过笔画引导注意力估计修复位置，再通过像素级门控限制候选修复内容的施加范围。在同一测试集上，其 R-Recovery 为 0.463，U-Fidelity 为 0.968，RFS 为 0.626，NIQE 为 4.06。尽管其保真度略低于 Blind-Omni，但它在目标区域取得了更大的恢复收益，并获得表 2 中最高的综合 RFS。我们将在修订稿中改写表 2 的结果说明，并结合图 3 解释不同指标为何产生不同排序，以及这些排序分别对应怎样的修复行为。

### Planned manuscript changes

- Explain the behavior of Blind-Omni using the definitions of U-Fidelity, NIQE, and R-Recovery.
- Interpret Table 2 together with the qualitative examples in Fig. 3.
- Avoid treating the best value on one metric as evidence of overall restoration superiority.

---

## Comment 4. Contributions of core modules and parameter effects

### Reviewer's comment (English)

With reference to the SAGE restore framework, it would be worth investigating, the different factors / parameters / modules of the network on which the performance is dependent. The impact of each of these on the final performance also needs analysis and what are the provisions in the framework that ensure that each of these parameters / modules deliver optimum performance.

### 中文翻译

针对 SAGE-Restore 框架，有必要研究网络中影响模型性能的不同因素、参数和模块。还需要分析它们各自对最终性能的影响，以及框架中采用了哪些设计来确保这些参数或模块能够达到较优性能。

### Author Response (English)

We conducted paired ablation experiments on Stroke-Guided Attention (SGA) and pixel-level gating, as reported in Table 3. When pixel-level gating is retained, adding SGA increases R-Recovery from 0.405 to 0.463. When SGA is retained, adding pixel-level gating increases U-Fidelity from 0.925 to 0.968. When both components are removed, RFS is 0.472, whereas the full model obtains 0.626. Under the current configuration, these comparisons indicate that SGA contributes to improved weighted recovery behavior and pixel-level gating helps reduce unintended modifications in intact regions.

In the design, structural and spatial cues help SGA identify patches that may require restoration. The gate-conditioned decoder uses this assessment to generate candidate residuals, and pixel-level gating controls where and to what extent those residuals are applied. Overlapping patches are combined using Hann-window weighted blending to reduce seams at patch boundaries.

We acknowledge that the original manuscript did not explain the division of responsibilities among the modules and the scope of the ablation evidence sufficiently clearly. We will add the key parameter values and their purposes, and state explicitly that the current ablations verify the contributions of the two core components under the current configuration. The independent benefits of the remaining modules and hyperparameter sensitivity have not yet been fully evaluated and will be left for further validation.

### 作者回复（中文）

我们在表 3 中对笔画引导注意力（SGA）和像素级门控进行了成对消融。在保留像素级门控时，加入 SGA 使 R-Recovery 从 0.405 提高到 0.463。在保留 SGA 时，加入像素级门控使 U-Fidelity 从 0.925 提高到 0.968。当两个组件都移除时，RFS 为 0.472，而完整模型为 0.626。这些对照表明，在当前配置下，SGA 有助于改善加权恢复表现，像素级门控有助于减少对完好区域的非预期修改。

在模型设计中，结构和空间线索帮助 SGA 判断哪些图块可能需要修复。门控条件解码器根据这一评估生成候选残差，像素级门控再控制这些残差实际施加的位置和幅度。重叠图块通过 Hann 窗加权融合，以减少图块边界处的接缝。

我们承认，原稿没有充分解释各模块的分工，以及现有消融实验能够支持的结论范围。我们将在修订稿中补充关键参数的取值及用途，并明确说明现有消融验证的是两个核心组件在当前配置下的贡献。其余模块的独立收益和超参数敏感性尚未得到完整评估，将留待进一步验证。

### Planned manuscript changes

- Clarify the division of responsibilities among SGA, the decoder, pixel-level gating, and Hann blending.
- Report the paired ablation results and their supported interpretation.
- State the limits of the current ablations and avoid unsupported claims about untested modules or hyperparameters.

---

## Comment 5. Application-dependent trade-off between restoration and preservation

### Reviewer's comment (English)

The comparison with Blind-Omni and GSDM demonstrates the advantage of balancing restoration and content preservation rather than optimizing either objective independently. However, it needs to be clear so as to the exact implication of the balancing keeping in mind the different applications. The worst case scenarios also need deliberation. Can restoration be avoided for content preservation? Or can content preservation / enhancement be done without restoration?

### 中文翻译

与 Blind-Omni 和 GSDM 的比较表明，相比于单独优化修复或内容保留目标，平衡二者具有优势。然而，考虑到不同应用场景，还需要明确这种平衡的具体含义，并讨论最坏情况。例如，为了保留内容，是否可以避免修复？或者，能否在不修复的情况下实现内容保留或增强？

### Author Response (English)

Yes. The appropriate trade-off depends on the intended use. For archival digitization, where preserving the original appearance is the priority, the original scan can be retained and automatic stroke completion can be avoided in regions where the damage cannot be identified reliably. For a reading or human-interpretation copy, restoration candidates may be generated for local damage when sufficient context is available, while the original scan is retained for comparison. If the goal is only to improve visibility, display enhancement, such as contrast adjustment, can be applied to a reading copy without reconstructing missing strokes.

The soft gate in SAGE-Restore provides a mechanism for local trade-offs. When the gate value is close to zero, the output remains close to the input. As the gate value increases, a larger proportion of the candidate restoration is applied at that location. In Table 2, Blind-Omni behaves more conservatively, whereas GSDM achieves stronger local recovery but lower fidelity in intact regions. Under the current test conditions, SAGE-Restore obtains a higher composite score. The appropriate processing strategy should nevertheless be selected according to the purpose of the archive or reading copy.

The original manuscript did not sufficiently discuss adverse cases. When contextual evidence is insufficient, an automatically completed stroke may look plausible but alter the character shape. For such regions, preserving the existing record can avoid presenting a model inference as an original handwritten stroke. We will add these application conditions and failure cases to the discussion.

### 作者回复（中文）

可以。具体取舍取决于预期用途。对于以保留原貌为优先目标的档案数字化，可以保留原始扫描图像，并对无法可靠识别的区域避免自动补笔。对于用于阅读或人工释读的副本，如果局部损伤具有足够的上下文信息，可以生成修复候选结果，同时保留原始扫描图像供对照。如果目标只是提高可见性，也可以在阅读副本上进行对比度调整等显示增强，而无需重建缺失笔画。

SAGE-Restore 的软门控提供了局部取舍机制。当门控值接近零时，输出接近输入；随着门控值增大，该位置采用候选修复内容的比例也随之提高。表 2 中，Blind-Omni 表现得更加保守，而 GSDM 的局部恢复更强，但完好区域的保真度更低。在当前测试条件下，SAGE-Restore 获得了更高的综合分数。不过，具体处理策略仍应根据档案保存或阅读副本的用途进行选择。

原稿对不利情形的讨论不够充分。当上下文证据不足时，自动补出的笔画可能看似合理，却改变字符字形。对于这类区域，保留现有记录可以避免将模型推断误当作原始手写笔画。我们将在讨论部分补充这些应用条件和失败情形。

### Planned manuscript changes

- Discuss archival, reading/interpretation, and visibility-enhancement use cases separately.
- Explain the role of the soft gate in controlling local restoration intensity.
- Add the failure case in which insufficient context may lead to plausible but incorrect stroke completion.

---

## Comment 6. Validation on diverse manuscripts, complex damage, and expert assessment

### Reviewer's comment (English)

Although the results indicate the potential of the proposed approach, validation on larger and more diverse historical manuscript datasets is necessary. The robustness of the framework to severe stroke loss, overlapping characters, ink fading, stains, and different writing styles should be investigated. The reliability of the proposed evaluation metrics, particularly their correlation with expert assessments of historical manuscript restoration, also deserves further examination.

### 中文翻译

尽管实验结果表明所提出方法具有一定潜力，但仍有必要在规模更大、更多样的历史手稿数据集上进行验证。还应研究该框架对严重笔画缺失、字符重叠、墨迹褪色、污渍和不同书写风格的鲁棒性。所提出评价指标的可靠性，尤其是其与历史手稿修复专家评价之间的相关性，也值得进一步考察。

### Author Response (English)

The current experiments use a Manchu dataset split at the source-page level. Testing on unseen pages includes synthetic occlusions in text regions, text-like interference in blank regions, and samples without added interference. This design examines whether the model can recover target regions while preserving existing content under controlled conditions. We acknowledge that the original manuscript did not describe the scope of this validation clearly enough.

We will explicitly state that severe stroke loss, overlapping characters, ink fading, stains, different writing styles, and larger collections from independent manuscript sources have not yet been comprehensively validated. These conditions require further investigation on additional and, where possible, naturally damaged manuscript pages.

The proposed metrics are based on regional pixel errors. They quantify recovery gains and unintended modifications, but their sensitivity to structural errors such as stroke connectivity is limited. A missing stroke segment, an incorrect connection, or an added stroke may affect only a small number of pixels while changing the character shape. We will add this limitation to the discussion. As further work, we plan to ask experts familiar with Manchu to assess separately whether damaged strokes have been correctly restored and whether intact strokes have been unintentionally modified, and then examine the consistency between these judgments and the region-based metrics. This expert assessment has not yet been completed.

### 作者回复（中文）

现有实验使用按源页划分的满文数据，在未见页面上测试了文字区域合成遮挡、空白区域类文字干扰，以及未添加干扰的样本。该设计考察的是模型在可控条件下能否恢复目标区域并保留原有内容。我们承认，原稿对这一验证范围的说明不够清楚。

我们将在修订稿中明确，严重笔画缺失、字符重叠、墨迹褪色、污渍、不同书写风格，以及来自独立手稿来源的更大规模数据，目前尚未得到全面验证。这些情况仍需要使用更多数据，尤其是自然受损的手稿页面，开展进一步研究。

所提出的指标基于区域像素误差，能够量化恢复收益和非预期改动，但对笔画连接等结构错误的敏感性有限。漏掉一小段笔画、错误连接笔画或添加额外笔画，可能只影响少量像素，却改变字符字形。我们将在讨论中补充这一局限。作为后续工作，我们计划邀请熟悉满文的专家分别评价受损笔画是否得到正确恢复、完好笔画是否遭到非预期修改，再检验这些判断与区域评价指标之间的一致性。该专家评价目前尚未完成。

### Planned manuscript changes

- State the current validation scope and the damage types not yet tested.
- Acknowledge the limitations of pixel-based metrics for character-structural errors.
- Describe expert assessment and independent-source validation as future work, not completed experiments.

---

# Consolidated Experimental Facts and Values

The following values are retained from the supplied response materials and the submitted manuscript. They are included here to make the responses internally consistent.

## Test-set composition

| Test subset | Number of samples | Role in evaluation |
|---|---:|---|
| Synthetic occlusions in text regions | 90 | Target-stroke restoration and local-recovery evaluation |
| Text-like interference in blank regions | 26 | Evaluation of unnecessary modifications where no target stroke should be restored |
| Samples without added interference | 4 | Clean negative samples for preservation evaluation |
| **Total** | **120** | Full test set |

## Dataset split and image size

| Item | Description |
|---|---|
| Training / validation / test samples | 600 / 120 / 120 full-page sample variants |
| Distinct source pages | 70 / 15 / 15 |
| Split policy | All variants from the same source page are kept in the same split |
| Training crop size | 512 × 512 |

## Table 2 values relevant to the recovery–fidelity discussion

| Method | R-Recovery | U-Fidelity | RFS | NIQE |
|---|---:|---:|---:|---:|
| Blind-Omni | 0.033 | 0.993 | 0.063 | 3.93 |
| GSDM | 0.420 | 0.819 | 0.555 | 4.25 |
| SAGE-Restore | 0.463 | 0.968 | 0.626 | 4.06 |

**Important interpretation:** Based on the rounded Table 2 values, the inferred unweighted local-recovery component is approximately 0.513 for GSDM and 0.478 for SAGE-Restore. GSDM therefore has the higher inferred unweighted local recovery, while SAGE-Restore has higher U-Fidelity and higher RFS. These approximate values should not be presented as exact independently measured values unless confirmed from the final evaluation records.

## Table 3 ablation values

| SGA | Pixel-level gate | R-Recovery | U-Fidelity | RFS | PSNR | SSIM | MAE |
|---|---|---:|---:|---:|---:|---:|---:|
| – | – | 0.322 | 0.881 | 0.472 | 21.270 | 0.873 | 0.028 |
| ✓ | – | 0.448 | 0.925 | 0.596 | 22.980 | 0.914 | 0.014 |
| – | ✓ | 0.405 | 0.965 | 0.571 | 24.780 | 0.944 | 0.009 |
| ✓ | ✓ | 0.463 | 0.968 | 0.626 | 26.077 | 0.975 | 0.006 |

## Training configuration and loss weights

- Training duration: 30 epochs.
- Encoder frozen for the first 3 epochs.
- Training crop size: 512 × 512.
- Batch size: 1.
- Gradient accumulation: 4 steps.
- Seven loss weights, in order: 1, 5, 2, 5, 2, 1, and 0.5.
- Gating-loss internal coefficients: patch-level focal BCE = 1; patch-level Tversky = 0.5; pixel-level focal BCE = 0.5.
- Focal BCE parameter: \(\gamma = 2.0\).
- Tversky coefficients: \(\alpha = 0.7\), \(\beta = 0.3\).
- Structure-weighted recovery coefficients: dark pixels = 4; target edges = 2.

## PSNR correction

The SAGE-Restore PSNR value to be used consistently is **26.077 dB**. The value 26.080 dB in the text should be corrected to 26.077 dB.

---

# Outstanding Validation and Revision Checklist

The following items are described as future work or manuscript revisions in the supplied response materials. They should not be represented as completed experiments unless they have subsequently been carried out.

- [ ] Add the unweighted local-recovery component from the final evaluation records.
- [ ] Clarify source-page provenance and the exact split granularity to the extent supported by the records.
- [ ] Add traceable baseline checkpoint identifiers and complete inference/output-alignment details.
- [ ] Clarify the definitions and weights of the seven training-loss terms.
- [ ] Discuss the limitations of pixel-based metrics for character-level stroke topology and fidelity.
- [ ] Conduct a small-scale blinded expert assessment, if feasible.
- [ ] Validate on independently sourced Manchu manuscripts and/or naturally damaged pages, if suitable data are available.
- [ ] Correct all occurrences of PSNR 26.080 dB to 26.077 dB.
- [ ] Narrow generalization claims to the conditions actually evaluated.

---

## Closing Statement

We sincerely thank all reviewers again for their constructive comments. We will revise the manuscript to clarify the dataset construction and evaluation protocol, improve the explanation of the model components and baseline settings, correct the reported PSNR value, and state the limitations and scope of the current evidence more explicitly. We believe these revisions will improve the transparency, reproducibility, and interpretation of the work.
