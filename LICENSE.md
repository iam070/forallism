# ∀ 模型训练许可证 1.0

**Forallism Model Training License (∀MTL-1.0)**

> **∀I — for all beings · 众智平等**

**SPDX 标识：** `LicenseRef-Forallism-MTL-1.0`

> **提示**：本文为社区草案文本，不是法律意见。用于真实项目或商业发布前，建议由熟悉所在司法辖区著作权与软件许可的律师审阅。本许可证的「权重开源」义务是合同性约定，其可执行性在不同法域可能不同。

> **语言：** 本许可证以中文文本为准；英文文本为方便阅读的译本。如中英文文本不一致，以中文文本为准。

---

## 前言

大模型的能力建立在人类共同积累的语言、代码、数据与知识之上。当一部分人把公共遗产转化为封闭权重并据此设租时，后来者便失去了站在同一肩膀上继续前行的机会。

本许可证借鉴 GPL 的「传染性」思想，并继承 AGPL「网络服务不得架空 copyleft」的原则，将其作用于新的对象：**模型权重**。其唯一原则是：**人类思想目前不具有可复制性，不是可分发实体；而大模型一旦对外提供，不论通过网络服务还是实体载体分发，即视为成为可分发实体。**

因此，仅在内部使用、未向第三方提供能力或权重的模型不触发开源义务；一旦该模型或其任何衍生模型通过网络服务对外提供服务，或通过下载、镜像、打包、实体介质、预装设备等方式向第三方交付权重或模型能力，即触发第 4 条，必须公开最终权重并沿用同一许可证。这里的「视为」是明确的约定：无需证明实际交付了权重副本，也不以运行实例数量、分时上下文或交付媒介为判定依据。

---

## 1. 定义

1.1 **「本许可证」** 指本文本；就依第 9.2 条标明适用后续版本的材料而言，亦包括经第 9.2 条发布的后续版本。

1.2 **「材料」** 指以本许可证声明发布的任何内容，包括但不限于：文本语料、代码、数据集、标注、提示词、评测集、模型权重与检查点、配置文件、文档及其组合；不论其以何种媒介或形式提供。覆盖模型的输出与生成数据，以及从该等输出派生的数据，在被用作训练或后训练其他模型的输入时，视为本许可证下的材料。

1.3 **「派生材料」** 指对材料进行复制、翻译、清洗、标注、筛选、重组、扩充、压缩、转换格式或其他修改后形成的成果。

1.4 **「模型」** 指任何可通过训练获得参数的机器学习模型，包括但不限于神经网络、Transformer 语言模型、多模态模型及其适配器。

1.5 **「后训练」** 指以材料（或派生材料）为输入，对模型进行任何改变其参数或行为的处理，包括但不限于：继续预训练、监督微调（SFT）、指令微调、偏好对齐（RLHF / DPO / RLAIF）、强化学习、参数高效微调（LoRA / Adapter / Prefix）、模型合并、融合、蒸馏、量化感知训练，以及使用上述任一过程产出的模型生成数据再进行的训练。

1.6 **「覆盖模型」** 指任何因使用材料进行后训练而落入第 4 条范围的模型，无论该后训练是全部使用材料、部分使用材料，还是与其他来源的材料混合使用。

1.7 **「开源权重」** 指以如下方式显著公开模型权重：任何第三方均可获取、下载、加载、运行、检查、修改并再次分发最终权重，且获取过程除自愿注册或遵守本许可证外，不得附加审批、保密协议、付费门槛或其他实质性限制；权重须附带足以独立加载与运行模型所需的配置、分词器及最小必要代码。向网络用户提供服务本身不构成对开源义务的免除或替代。

1.8 **「发布」** 指以任何方式使第三方获得材料、派生材料或模型，包括但不限于提供下载、镜像、打包分发、通过实体介质或预装设备交付、通过 API 提供服务、嵌入产品，或以其他形式对外提供。通过网络服务向第三方提供模型能力，或通过实体、数字载体向第三方交付权重或模型能力，均视为具有分发特性并构成发布，不论运行实例数量、分时上下文或交付媒介为何。

1.9 **「你」** 指获取、使用、分发材料，或行使本许可证所授予权利的任何自然人或组织。

---

## 2. 授权

2.1 在遵守本许可证全部条款的前提下，版权人在此授予你一项全球范围、免版税、非独占、可再许可（仅限本许可证范围内）的权利：复制、修改、传播、展示、商业使用材料，以及使用材料进行模型训练与后训练。

2.2 本许可证不授予使用材料中可能包含的第三方商标或标识的权利；专利许可仅按第 7 条授予。

2.3 **接受。** 取得材料副本构成依本许可证使用材料的要约；你使用、修改或分发材料，即视为接受本许可证。若你不接受本许可证，则不得使用、修改或分发材料，亦不得依据本许可证主张任何权利。

---

## 3. 材料的条件

3.1 **保留声明。** 你分发材料或派生材料时，必须保留原有的版权声明、本许可证文本及来源信息，并随附本许可证副本。

3.2 **标注修改。** 若你修改了材料，必须在显著位置说明修改事实与修改日期，不得将修改后的版本冒充原始版本。

3.3 **同许可证发布。** 你发布的派生材料，必须整体以本许可证（或第 9.2 条允许的后续版本）发布，不得对其附加额外限制，也不得将其置于与本许可证冲突的其他条款之下。

3.4 **禁止再授权收紧。** 你不得以合同、技术措施、服务条款或其他手段，减少本许可证已授予后续使用者的权利。

---

## 4. 权重传染条款（核心）

4.1 **覆盖范围的产生。** 凡使用材料或派生材料进行后训练所得的模型，即为覆盖模型。混合使用其他来源材料不构成豁免；只要材料对模型的参数或行为产生了影响，该模型即为覆盖模型。

4.2 **内部使用豁免与对外触发。** 覆盖模型仅在本组织内部使用、未向任何第三方提供其能力或权重的，不适用本条开源义务。覆盖模型或其任何衍生模型一旦以任何形式向任何第三方对外提供——包括通过 API、网页、应用或其他网络服务提供服务，或通过下载、镜像、打包、实体介质、预装设备、嵌入产品等方式交付权重或模型能力——即视为成为可分发实体，触发本条；你必须开源该模型的最终权重，且该义务不因是否商用、是否仅通过单一实例或分时切换上下文提供服务、运行副本数量或交付媒介而免除。开源时间不得晚于该模型首次向任何第三方对外提供之时。对持续性、在线或其他未明确结束的对外服务或训练，按每九十（90）日划分为一个周期；每一周期结束时的参数视为该周期的最终参数，须在该周期结束后九十（90）日内开源。

4.3 **开源内容的范围。** 第 4.2 条所称「权重」指最终权重，即覆盖模型或其衍生模型对外提供服务或交付权重时实际使用的参数。不要求公开中间检查点、训练状态、优化器状态，或任何可恢复训练过程的材料；第 5.1 条要求的说明性信息不属于此列。为使他人能够独立加载和运行该模型，须随同提供模型配置、分词器与最小必要代码。以蒸馏版、剪枝版等其他模型的参数，或以 API 接口、演示页面替代最终权重，不视为履行本条义务。

4.4 **同一许可证。** 覆盖模型必须以本许可证（或其后续版本）发布，且适用第 3.3、3.4 条；你不得对权重增加额外限制，不得以「仅供研究」「禁止商用」「需申请授权」等条款削弱本许可证授予的权利。

4.5 **递归适用。** 以覆盖模型的权重（含任何适配器或中间形态）或其生成的数据作为材料再进行后训练所得的模型，仍为覆盖模型，仍须遵守本条全部义务。

4.6 **合并与蒸馏。** 将覆盖模型与其他模型合并、融合、插值、蒸馏，或以覆盖模型的输出训练其他模型，所得模型即为覆盖模型。能否分离或移除本许可证材料的贡献，不影响本条的适用。

4.7 **服务提供。** 通过 API、网页、应用或其他网络服务对外提供覆盖模型或其衍生模型的能力，依第 1.8 条视为具有分发特性，触发第 4.2 条；服务的存在本身不构成对开源义务的免除或替代。

---

## 5. 署名与透明度

5.1 发布覆盖模型时，你必须随附一份说明文件，载明：所用材料的来源与本许可证标识、所受后训练的类型、主要训练配置与参数规模，以及是否包含派生材料。

5.2 你不得以删除、隐藏或模糊化处理第 5.1 条信息的方式规避本许可证；对材料的贡献给予适当署名是我们对共同遗产的最低回报。

---

## 6. 终止与恢复

6.1 你违反本许可证的任何条款，本许可证对你自动终止，你使用、修改与发布材料及覆盖模型的权利随即停止。

6.2 若你在收到权利人或材料贡献者的书面通知后三十（30）日内完全纠正违约行为，并以书面方式确认今后遵守本许可证，则你的许可可恢复；但同一方第二次违反第 4 条的，许可不可恢复。

---

## 7. 专利

7.1 各版权人按其有权许可的范围，授予你为实施本许可证所必需的专利许可。

7.2 若你就覆盖模型或材料对本许可证的其他参与者提起专利侵权主张，则本许可证对你（提起主张的一方）的授权自提起诉讼之日起终止。

---

## 8. 免责声明

8.1 材料与覆盖模型按「原样」提供，不附带任何明示或默示的担保，包括但不限于对适销性、特定用途适用性、准确性或不侵权的担保。

8.2 在任何情况下，版权人或贡献者均不对因使用或无法使用材料、覆盖模型而产生的任何直接、间接、附带或后果性损害承担责任。

---

## 9. 其他条款

9.1 若本许可证的任何条款被认定为无效或不可执行，其余条款仍继续有效。

9.2 版权人可发布本许可证的修订版本。你可以在材料上标明「本许可证 1.0 或任何后续版本」，以允许使用者选择适用后续版本；未标明的，适用 1.0 版。

9.3 本许可证不授予你将材料或覆盖模型置于本许可证以外的条款之下的权利，除非获得全体版权人的书面同意。

9.4 **许可证文本。** 版权人允许任何人在不修改内容的前提下复制和分发本许可证文本。对本许可证的正式修订仅按第 9.2 条进行；未经版权人书面许可，不得以其他方式修改本许可证文本。

---

## 附 A：声明模板（可直接复制）

在你的材料、数据集仓库或模型卡中放入以下声明：

```text
Copyright (c) <年份> <版权人/作者>

本材料依《∀ 模型训练许可证 1.0》(Forallism Model Training License,
∀MTL-1.0) 发布；SPDX 标识：LicenseRef-Forallism-MTL-1.0。

凡以本材料（或其派生材料）进行后训练所得的模型，其权重必须依照
同一许可证公开，且不得以任何方式规避该义务。

本材料按「原样」提供，不附带任何担保。详情见许可证全文：
<许可证链接>
```

英文简版：

```text
Copyright (c) <YEAR> <HOLDER>

This material is released under the Forallism Model Training License 1.0
(∀MTL-1.0), SPDX: LicenseRef-Forallism-MTL-1.0.

Any model post-trained on this material (or derivatives thereof) MUST
have its weights released openly under the same license. No API-only,
research-only, or gated release may substitute for this obligation.

Provided "AS IS", without warranty of any kind.
```

---
---

# Forallism Model Training License 1.0 (English translation)

> **∀I — for all beings**

**SPDX identifier:** `LicenseRef-Forallism-MTL-1.0`

> **Note:** This is a community draft, not legal advice. Have it reviewed by counsel before relying on it in production or commercial releases.

> **Language:** This English text is a translation provided for convenience. The Chinese text is the authoritative version; in case of conflict, the Chinese text prevails.

## Preamble

Large models are built on the shared language, code, data and knowledge of humanity. When part of that common heritage is turned into closed weights, everyone after us loses the ground on which to stand.

This license borrows the copyleft idea of the GPL and carries forward the AGPL principle that network services must not circumvent copyleft, applying both to a new object: **model weights**. Its single principle is: **human thought is not currently copyable and is not a distributable entity; a large model, once it is made available to third parties—whether through a network service or distribution on a physical carrier—is deemed to have become a distributable entity.**

Accordingly, a model used solely internally, with neither its capability nor its weights provided to third parties, triggers no open-weight obligation. Once that model or any of its derivative models provides a service through a network, or delivers its weights or capability by download, image, package, physical medium, preinstalled device or other means, Section 4 is triggered and its final weights must be released openly under the same license. "Deemed" is an express convention: no proof of an actual transfer of weight copies is required, and neither the number of running instances, time-sliced context nor the delivery medium affects the determination.

## 1. Definitions

1.1 **License** means this document; for Material marked under Section 9.2 as licensed under any later version, it also includes later versions published under Section 9.2.

1.2 **Material** means any work released under this license, including text corpora, code, datasets, annotations, prompts, evaluation sets, model weights and checkpoints, configuration files, documentation, and combinations thereof. Outputs and generated data of a Covered Model, and data derived from such outputs, are deemed Material under this license when used as input to train or post-train another model.

1.3 **Derivative Material** means any work resulting from copying, translating, cleaning, annotating, filtering, reorganizing, augmenting, compressing, reformatting, or otherwise modifying the Material.

1.4 **Model** means any machine-learned model with trainable parameters, including neural networks, Transformer language models, multimodal models, and their adapters.

1.5 **Post-training** means any process that changes a model's parameters or behaviour using the Material, including continued pretraining, supervised fine-tuning, instruction tuning, preference alignment (RLHF / DPO / RLAIF), reinforcement learning, parameter-efficient tuning (LoRA / adapters / prefixes), merging, fusion, distillation, quantization-aware training, and further training on data generated by a model produced by any of these processes.

1.6 **Covered Model** means any model produced by post-training that uses the Material, in whole or in part, alone or mixed with other sources.

1.7 **Openly Released Weights** means weights that are prominently made available so that any third party can obtain, download, load, run, inspect, modify and redistribute them, without approval, non-disclosure agreements, paywalls or other material restrictions beyond this license, accompanied by the configuration, tokenizer and minimal code needed to load and run the model independently. Providing a service to network users is not a waiver of, or substitute for, this obligation.

1.8 **Publish** means making Material, Derivative Material or a Model available to third parties, including by download, redistribution, delivery on a physical medium or preinstalled device, API access, embedding in a product, or any other form of provision. Providing model capability through a network service, or delivering weights or model capability on a physical or digital carrier, is deemed to have distribution characteristics and constitutes publishing, regardless of the number of running instances, time-sliced context or delivery medium.

1.9 **You** means any natural person or entity that accesses, uses or distributes the Material, or exercises the rights granted here.

## 2. Grant

2.1 Subject to all terms of this License, the copyright holders grant you a worldwide, royalty-free, non-exclusive license to copy, modify, distribute, display, commercially use the Material and use it for model training and post-training.

2.2 No trademark or other branding rights are granted. Patent rights are granted only as stated in Section 7.

2.3 **Acceptance.** Obtaining a copy of the Material constitutes an offer to use it under this License. By using, modifying or distributing the Material, you accept this License. If you do not accept this License, you may not use, modify or distribute the Material, and you have no rights under this License.

## 3. Conditions on the Material

3.1 **Preserve notices.** When distributing Material or Derivative Material you must retain copyright notices, this license and source information, and include a copy of this license.

3.2 **Mark changes.** You must conspicuously state that you modified the Material, with the date of modification.

3.3 **Same license.** Derivative Material must be released, as a whole, under this license (or a later version permitted by Section 9.2), with no additional or conflicting restrictions.

3.4 **No tightening.** You may not reduce the rights granted by this license to later users through contracts, technical measures or terms of service.

## 4. Weight Copyleft (Core)

4.1 **Scope.** Any model produced by post-training that uses the Material is a Covered Model. Mixing in other sources is not an exemption: if the Material affected the model's parameters or behaviour, the model is covered.

4.2 **Internal-use exemption and external trigger.** A Covered Model used solely within your organization, with neither its capability nor its weights provided to any third party, is exempt from the open-weight obligation of this Section. Once the Covered Model or any of its derivative models is made available to any third party in any form—including provision of a service through an API, website, application or other network service, or delivery of weights or model capability by download, image, package, physical medium, preinstalled device or embedded product—it is deemed to have become a distributable entity and this Section is triggered: you must openly release that model's final weights. This duty is not waived by non-commercial use, provision through a single instance or time-sliced context, the number of running copies, or the delivery medium. Release must occur no later than the first provision of the model to any third party. Continuous, online or otherwise unterminated external service or training is divided into periods of ninety (90) days; the parameters at the end of each period are treated as that period's final parameters and must be released within ninety (90) days after the period ends.

4.3 **Scope of release.** "Weights" means the final weights, i.e. the parameters actually used when the Covered Model or its derivative model provides a service or delivers its weights. Intermediate checkpoints, training state, optimizer state, and any material that would allow reconstruction of the training process are NOT required; the informational notice required by Section 5.1 is not included in that category. Model configuration, tokenizer and minimal code necessary to load and run the model must accompany the weights. Parameters of a different model (e.g. a distilled or pruned variant), an API, or a demo page do not satisfy this section.

4.4 **Same license for the model.** The Covered Model must be released under this license (or a later version), subject to Sections 3.3 and 3.4. No "research-only", "non-commercial" or "request-access" restriction may weaken the rights granted here.

4.5 **Recursion.** A model further post-trained on the weights (including any adapters or intermediate forms) of a Covered Model, or on data generated by a Covered Model, is itself a Covered Model.

4.6 **Merging and distillation.** A model merged, fused, interpolated with, or distilled from a Covered Model, or trained on outputs of a Covered Model, is a Covered Model. Whether the contribution of the Material can be separated or removed does not affect this Section.

4.7 **Service provision.** Offering a Covered Model or its derivative model through an API, website, application or other network service is deemed to have distribution characteristics under Section 1.8 and triggers Section 4.2; the existence of the service is not a waiver of, or substitute for, the open-weight obligation.

## 5. Attribution and Transparency

5.1 When publishing a Covered Model you must include a notice stating the sources and license identifier of the Material used, the type of post-training performed, the main training configuration and parameter scale, and whether Derivative Material was used.

5.2 You may not remove, hide or obscure this information to evade this license.

## 6. Termination and Reinstatement

6.1 Violating any term terminates this license for you automatically, together with your rights to use, modify and publish the Material and Covered Models.

6.2 If you fully cure the breach within thirty (30) days of written notice and confirm in writing that you will comply, your license may be reinstated; a second violation of Section 4 by the same party is not curable.

## 7. Patents

7.1 Each copyright holder grants you any patent license necessary to exercise this license, to the extent they are entitled to do so.

7.2 If you assert a patent infringement claim relating to the Material or a Covered Model against another participant under this License, your license terminates as of the date the claim is filed.

## 8. Disclaimer

8.1 The Material and Covered Models are provided "AS IS", without warranties of any kind, including merchantability, fitness for a particular purpose, accuracy or non-infringement.

8.2 In no event shall copyright holders or contributors be liable for any direct, indirect, incidental or consequential damages arising from use or inability to use the Material or Covered Models.

## 9. Miscellaneous

9.1 If any provision is held invalid or unenforceable, the remaining provisions stay in effect.

9.2 Copyright holders may publish revised versions. You may mark your Material as "this license 1.0 or any later version" to allow downstream users to choose a later version; otherwise version 1.0 applies.

9.3 Nothing here grants you the right to place the Material or Covered Models under terms other than this License without written consent of all copyright holders.

9.4 **License text.** The copyright holders permit anyone to copy and distribute this license document without modification. Official revisions are made only under Section 9.2; the text may not otherwise be modified without the written permission of the copyright holders.
