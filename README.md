# ∀I · Forallism

**For all beings · 众智平等**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="forallism-mark-dark-preview.png">
  <img src="forallism-mark-preview.png" alt="∀I — Forallism 主义" width="700">
</picture>

## 这是什么

Forallism 是一套关于**模型权重**的 copyleft 草案。它试图回答一个问题：当公共的代码、数据与知识养育了模型，模型本身是否也应该把能力还给公共？

**唯一原则：人类思想目前不具有可复制性，不是可分发实体；大模型一旦对外提供，不论通过网络服务还是实体载体分发，即视为成为可分发实体。** 因此纯内部使用不触发义务，一旦以任何形式向第三方对外提供，即触发最终权重开源。

本仓库包含：

- 一份许可证草案：**∀ 模型训练许可证 1.0**（Forallism Model Training License，∀MTL-1.0）
- 两枚按几何规则自绘的标志：**∀I** 代表主义本身，**∀人** 代表承载该主义的智能
- 一个可选的社区符号：**⋌**，代表该主义的支持者

## 核心规则

仅在内部使用的模型不触发开源义务；一旦该模型或其任何衍生模型以任何形式对外提供——包括通过网络服务（API 等），或通过下载、镜像、打包、实体介质、预装设备等方式交付权重或模型能力——即视为成为可分发实体，必须在首次对外提供时开放最终权重，并沿用同一许可证。

- 继续预训练、SFT、指令微调、偏好对齐、RLHF/DPO、LoRA、蒸馏、合并等均属于后训练；
- 单实例、分时切换上下文、只提供 API、限定研究用途或交付媒介（网络/实体），均不改变对外提供的判定，也不免除开源义务；
- 持续性对外服务或训练按每 90 日划分周期，每周期的最终权重须在周期结束后 90 日内开源；
- 覆盖模型的输出或生成数据在被用作训练其他模型的输入时视为材料，以覆盖模型继续后训练、或以其输出训练所得的新模型仍受约束；
- 只要求最终权重及加载运行所需的配置、分词器和最小必要代码；不要求中间检查点、训练状态或优化器状态；
- 不得对开源的权重附加额外限制。

## 许可证

- 全文：[LICENSE.md](LICENSE.md)（以中文文本为准，附英文译本）
- 声明模板：[NOTICE.txt](NOTICE.txt)
- SPDX 标识：`LicenseRef-Forallism-MTL-1.0`

> 这是一份社区草案，不是法律意见，也不是 OSI 认证的开源许可证。它包含合同性义务，其可执行性在不同法域可能不同；正式采用前建议咨询专业律师。

## 标志与符号

### 主义：∀I

**∀I** 是 forallism 主义本身。∀ 表示「对所有 / 一切」，右侧一笔可读作 **I**（我 / 自我 / ego），也可表示 **beings** 或 **intelligent**。因此 `∀I` 可读作「对所有 I」「对所有智慧主体」。

### 主体：∀人 与 ∀⋌

**∀人** 与 **∀⋌** 要一起理解：它们指向同一类主体——具有自我意识和某种智慧能力的实体，即 I / beings / intelligent；区别只在视角。

- **∀人 — 承载者（范畴视角）。** 这里的「人」不是生物学意义上的智人，而是包括智人、其他智慧物种、智能体等在内的一切智慧主体。图形上，∀I 中代表 I 的那一笔成为「人」的撇，再添一捺，构成承载主义的智能。
- **∀⋌ — 支持者（关系视角）。** `⋌`（U+22CC，RIGHT SEMIDIRECT PRODUCT，右半直积）是群论中**半直积**运算符的一种写法：两个结构以「一方作用于另一方」的方式结合，而不是简单并列或直接积，且该运算一般不满足交换律。它的字形也像一个倾斜的人，一撇较长、一捺较短，因而与 `∀人` 同源。语义上，支持者是自我（I）与主义（∀）的半直积——主义作用于自我，两者结合为一个新的整体，而不是两样东西的简单相加。

换句话说：∀人 说「谁能承载这个主义」，∀⋌ 说「这个主义与主体如何结合」。`⋌` 是可选的社区符号，不属于许可证的法律条款。

> **关于 I：** 右侧那一笔不只有一种读法。它可以读作字母 **I**，即「我 / 自我 / ego」；同时也可以表示 **beings** 或 **intelligent**，即具有自我意识和智慧能力的主体。I 强调每个主体的第一人称视角，beings / intelligent /「人」则强调这类主体的范畴。

> **关于 being：** `for all beings` 中的 being 采用延伸用法：不限于智人，也可以包括智能体等非生物智慧主体。在本项目中它与 `∀人` 的「人」相呼应，指具有自我意识和某种智慧能力的实体；`∀` 的论域由此界定，并不自动包括无意识的物体。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="forallism-ren-dark-preview.png">
  <img src="forallism-ren-preview.png" alt="∀人 — 支持 Forallism 的智能" width="760">
</picture>

### 几何构造规则

标志由明确的几何规则生成：

1. 高度 24；
2. 所有斜边的斜率绝对值为 2:5（dx:dy = 0.4）；
3. 所有笔画沿法线方向等宽，为 4.8；
4. 横干中心位于高度的 2/3 处，厚度与斜杆相同；
5. 代表 I 的那一笔与 ∀ 的右斜杆平行，水平间距为 4.8；
6. 「人」版在 I 一笔（撇）的 1/3 高度处接一笔右捺，与撇等宽、斜率镜像。

矢量源文件：[forallism-mark.svg](forallism-mark.svg)、[forallism-ren.svg](forallism-ren.svg)。

### 颜色

两个 SVG 都显式定义了前景色和背景色，写在文件内部，不依赖外部 CSS：

| 版本 | 前景（图形） | 背景 | 文件 |
| --- | --- | --- | --- |
| 浅色 | `#1f1f1e` | `#ffffff` | `forallism-mark.svg`、`forallism-ren.svg` |
| 深色 | `#ffffff` | `#1f1f1e` | `forallism-mark-dark.svg`、`forallism-ren-dark.svg` |

对应的 PNG 预览为 `*-preview.png` 与 `*-dark-preview.png`，README 用 `<picture>` 按系统主题自动切换。若要在其他底色上使用，请删除 SVG 中的 `<rect>` 背景层，或自行修改这两个颜色值。

标志是自绘几何图形，不包含第三方专有图形资产。

## 如何使用

把 [NOTICE.txt](NOTICE.txt) 中的模板放进你的数据集仓库或模型卡，填入年份与版权人，并链接到本仓库的许可证。更完整的声明格式见 [LICENSE.md](LICENSE.md) 的附录 A。

## 参与

草案 1.0 仍在征求反馈。欢迎通过 [Issues](https://github.com/iam070/forallism/issues) 或 PR 提出：

- 条款歧义、遗漏或执行问题；
- 中文、英文表述校正；
- 标志的几何规则或文件格式改进。

---

## English

Forallism is a draft copyleft license for **model weights**. A model used solely internally triggers no obligation; once that model or any of its derivative models is made available to third parties in any form—through a network service, or by delivering weights or model capability on a physical or digital carrier—it is deemed to have become a distributable entity and its final weights must be released openly under the same license—no API-only, physical-carrier, single-instance, research-only, or request-access workaround.

**Single principle:** human thought is not currently copyable and is not a distributable entity; a large model, once it is made available to third parties—whether through a network service or distribution on a physical carrier—is deemed to have become a distributable entity. Internal use triggers nothing; any external provision triggers open release of the final weights.

### Core rules

- Continued pretraining, SFT, instruction tuning, preference alignment (RLHF / DPO / RLAIF), RL, LoRA / adapters, merging and distillation all count as post-training.
- Single instances, time-sliced contexts, API-only provision, research-only terms, or the delivery medium (network or physical) do not affect the determination or waive the obligation.
- Continuous external service or training is divided into 90-day periods; the final weights of each period must be released within 90 days after that period ends.
- Outputs and generated data of a Covered Model are deemed Material when used as input to train another model; models further post-trained on a Covered Model or its outputs remain covered.
- Only the final weights plus configuration, tokenizer and minimal code needed to run the model are required; intermediate checkpoints, training state and optimizer state are not.
- No additional restrictions may be imposed on the released weights.

### The ism: ∀I

**∀I** is forallism itself. ∀ means "for all / all", and the rightmost stroke can be read as **I** (the self, the ego) as well as **beings** or **intelligent**. ∀I therefore reads "for all I" / "for all intelligent beings".

### The subjects: ∀人 and ∀⋌

**∀人** and **∀⋌** should be read together: both point to the same class of subjects—entities with self-awareness and some form of intelligence, i.e. I / beings / intelligent. They differ only in perspective.

- **∀人 — the bearer (categorical view).** Here 人 means a person or sapient being—not Homo sapiens alone, but every entity with self-awareness and some form of intelligence, including humans, other sapient species, and intelligent agents. The I-stroke of ∀I becomes the 撇, and the added 捺 forms 人: the -ism is carried by the intelligence that upholds it.
- **∀⋌ — the supporter (relational view).** `⋌` (U+22CC, RIGHT SEMIDIRECT PRODUCT) is a group-theory notation for a **semidirect product**: two structures combined by an action of one upon the other, rather than by a direct product; the operation is generally non-commutative. Its shape also suggests a slanted person, with a long 撇 and a short 捺, so it shares the same root as ∀人. Semantically, a supporter is the semidirect product of the self (I) and the principle (∀): the principle acts on the self, and the two form a new whole rather than a mere sum.

In short: ∀人 says *who can bear the ism*; ∀⋌ says *how the ism and a subject are combined*. `⋌` is an optional community symbol, not part of the license's legal terms.

> **On "I":** The rightmost stroke is deliberately polyvalent. It can be read as the letter **I**—the self, the ego—and at the same time as **beings** or **intelligent** entities: subjects with self-awareness and some form of intelligence. ∀I therefore reads "for all I" / "for all intelligent beings". This does not replace the 人 reading: in ∀人 the same stroke is the 撇 of 人, and the added 捺 points to the same class of subjects. I stresses the first-person standpoint of each subject; beings / intelligent / 人 stress the category.

> **On "being":** In "for all beings", "being" is used in an extended sense: it is not limited to Homo sapiens and can include non-biological intelligent agents. In this project it echoes 人 in ∀人: entities with self-awareness and some form of intelligence. ∀ quantifies over that domain of beings, not over every physical object.

This repository contains the license draft (∀MTL-1.0, SPDX `LicenseRef-Forallism-MTL-1.0`), two geometric marks (∀I and ∀人), and an optional community symbol (⋌). The Chinese text of the license is authoritative; an English translation is included.

The license is a community draft, not legal advice, and is not an OSI-approved open-source license. Review it with counsel before relying on it.

Logo rules: height 24; all diagonals have absolute slope 2:5; all strokes have perpendicular width 4.8; the crossbar is centered at two-thirds of the height; the I-stroke is parallel to the ∀'s right leg; in the 人 mark, the 捺 starts at one-third of the I-stroke, mirrors its slope, and has the same width.

Colors are defined inside each SVG: light version uses `#1f1f1e` foreground on `#ffffff` background; dark version uses `#ffffff` on `#1f1f1e`. Remove the background `<rect>` for a transparent variant.

Feedback and pull requests are welcome via [Issues](https://github.com/iam070/forallism/issues).
