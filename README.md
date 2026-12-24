# 兰道《分析基础》（*Grundlagen der Analysis*）中文全译本

> **[翻译路线](ROADMAP.md)**　只据原著逐句直译为现代书面汉语，按原有数学概念转写现代符号。起草、定词和校对都不得查阅或沿用已有中译本及其衍生资料。下文记载现有成书与文件结构。

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> **Grundlagen der Analysis (Das Rechnen mit ganzen, rationalen, irrationalen, komplexen Zahlen)** — Edmund Landau, 1930

## 项目说明

本项目为德国数学家埃德蒙德·兰道（Edmund Landau, 1877–1938）经典名著《分析基础》（1930 年莱比锡德文初版）的中文全译与 LaTeX 重排公有版，从皮亚诺公理出发严格公理化构造自然数、正分数、戴德金分割、实数与复数体系。

- **成书 PDF**：[`analysis.pdf`](./analysis.pdf)（共 **111 页**，XeLaTeX 零报错编译）
- **法理底本（100% 公有领域）**：1930 年莱比锡 Akademische Verlagsgesellschaft 德文初版（作者卒于 1938 年，已进入全球公有领域）
- **内容结构（全书 5 章，共 301 条定理）**：
  - `frontmatter/landau_frontmatter.tex`：德文初版扉页、出版信息及两篇原序（致学生序、致教师序）
  - `volume1/chapter1/`：第一章 自然数（公理、加法、序、乘法）
  - `volume1/chapter2/`：第二章 分数（定义与等价、序、加法、乘法、有理数与整数）
  - `volume1/chapter3/`：第三章 分割（戴德金分割定义、序、加法、乘法、有理与整数分割）
  - `volume1/chapter4/`：第四章 实数（定义、序、加法、乘法、戴德金基本定理）
  - `volume1/chapter5/`：第五章 复数（定义、四则运算、共轭、绝对值、和与积、幂、实数嵌入）

## 英文字母点标版

[阅读补丁版 PDF](analysis_LatinLabels.pdf)　·　[生成脚本](latin_labels.py)

本书的希腊字母表示数或数类。图中的标记已经使用英文字母。兰道正文及已有增补原样保留，补丁版只在扉页和 PDF 标题上标明版次。

在本书仓库根目录运行 `python latin_labels.py`，使用 XeLaTeX 生成独立的补丁版。原稿和原版 PDF 保持不变。`--check` 可单独检查改写，`--source 新目录` 可导出排版用的 TeX 文件。

## 本地编译

需要 TeX Live（含 `ctex` 宏包与 `Gentium Plus` 字体），在仓库根目录执行两轮：

```bash
xelatex -interaction=nonstopmode analysis.tex
xelatex -interaction=nonstopmode analysis.tex
```

## 许可证

本仓库中的中文译注、LaTeX 源码、TikZ 矢量图及脚本等原创内容采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)（`LicenseRef-MITNC-1.0`）许可协议（历史原典底本仍属公有领域）。
