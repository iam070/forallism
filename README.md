# ∀/ · Forallism

**For all beings · 众智平等**

![∀/ — Forallism](forallism-mark-preview.png)

## 这是什么

Forallism 是一套关于**模型权重**的 copyleft 草案。它试图回答一个问题：当公共的代码、数据与知识养育了模型，模型本身是否也应该把能力还给公共？

本仓库包含：

- 一份许可证草案：**∀ 模型训练许可证 1.0**（Forallism Model Training License，∀MTL-1.0）
- 两枚按几何规则自绘的标志

## 核心规则

凡使用许可证材料进行后训练所得的模型，必须在首次对外提供时（最晚不晚于训练完成后 90 日）开放最终权重，并沿用同一许可证。

- 继续预训练、SFT、指令微调、偏好对齐、RLHF/DPO、LoRA、蒸馏、合并等均属于后训练；
- 只提供 API、限定研究用途、设置申请门槛，不免除开源义务；
- 以覆盖模型继续后训练，或以其生成数据训练的新模型，仍受约束；
- 只要求最终权重及加载运行所需的配置、分词器和最小必要代码；不要求中间检查点、训练状态或优化器状态；
- 不得对开源的权重附加额外限制。

## 许可证

- 全文：[LICENSE.md](LICENSE.md)（以中文文本为准，附英文译本）
- 声明模板：[NOTICE.txt](NOTICE.txt)
- SPDX 标识：`LicenseRef-Forallism-MTL-1.0`

> 这是一份社区草案，不是法律意见，也不是 OSI 认证的开源许可证。它包含合同性义务，其可执行性在不同法域可能不同；正式采用前建议咨询专业律师。

## 标志

![∀人 — 众智平等](forallism-ren-preview.png)

标志由明确的几何规则生成：

1. 高度 24；
2. 所有斜边的斜率绝对值为 2:5（dx:dy = 0.4）；
3. 所有笔画沿法线方向等宽，为 4.8；
4. 横干中心位于高度的 2/3 处，厚度与斜杆相同；
5. 斜杠与 ∀ 的右斜杆平行，水平间距为 4.8；
6. 「人」版在斜杠（撇）的 1/3 高度处接一笔右捺，与撇等宽、斜率镜像。

矢量源文件：[forallism-mark.svg](forallism-mark.svg)、[forallism-ren.svg](forallism-ren.svg)。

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

Forallism is a draft copyleft license for **model weights**. If you post-train a model on material released under this license, you must openly release the model's final weights under the same license—no API-only, research-only, or request-access workaround.

This repository contains the license draft (∀MTL-1.0, SPDX `LicenseRef-Forallism-MTL-1.0`) and two geometric marks. The Chinese text of the license is authoritative; an English translation is included.

The license is a community draft, not legal advice, and is not an OSI-approved open-source license. Review it with counsel before relying on it.

Logo rules: height 24; all diagonals have absolute slope 2:5; all strokes have perpendicular width 4.8; the crossbar is centered at two-thirds of the height; the slash is parallel to the ∀'s right leg; in the 人 mark, the 捺 starts at one-third of the slash, mirrors its slope, and has the same width.

Feedback and pull requests are welcome via [Issues](https://github.com/iam070/forallism/issues).
