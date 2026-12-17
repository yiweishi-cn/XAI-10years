# Explainable AI, 2016–2026

A tutorial and interactive literature map for people getting started with explainable artificial intelligence (XAI). The project brings together papers, abstracts, a method-by-domain classification matrix, and a draft tutorial. It is a learning resource in progress, not a peer-reviewed survey paper.

**[Explore the interactive matrix](https://yiweishi-cn.github.io/XAI-10years/)** · **[Read the tutorial PDF](https://yiweishi-cn.github.io/XAI-10years/XAI_Tutorial_2016_2026.pdf)** · **[Browse the paper catalogue](https://yiweishi-cn.github.io/XAI-10years/web/XAI_2016-2026.html)**

## What's in this repository?

| Resource | Description |
| --- | --- |
| [Interactive classification matrix](https://yiweishi-cn.github.io/XAI-10years/web/XAI_2016-2026_classification_matrix.html) | Explore XAI methods across application domains. Filter by venue, year, collection scope, classification status, or keywords; select a cell to inspect papers and export the current selection. |
| [Paper catalogue](https://yiweishi-cn.github.io/XAI-10years/web/XAI_2016-2026.html) | Search and browse publication records with original English titles, abstracts, and source links. |
| [Classification CSV](web/XAI_2016-2026_paper_classification.csv) | Download the underlying paper-level classifications. This source CSV uses Chinese category labels; the English matrix can export selections with English labels. |
| [Tutorial PDF](XAI_Tutorial_2016_2026.pdf) | A draft introduction to XAI concepts, methods, application areas, and open questions. |

The matrix and catalogue each have **English and Chinese interfaces**. Use the language switch at the top of either page. English is the default; paper titles and abstracts remain in their original English in both versions. Direct links: [中文分类矩阵](https://yiweishi-cn.github.io/XAI-10years/web/XAI_2016-2026_classification_matrix_zh.html) · [中文论文目录](https://yiweishi-cn.github.io/XAI-10years/web/XAI_2016-2026_zh.html).

## Reading the matrix

**Columns are XAI methods; rows are application domains.** There are 14 specific method categories plus two broad groups, and 16 domains plus a general-domain row. A paper appears in one primary cell; its entry may also list other relevant categories.

For example, **CV × input and feature attribution** contains 107 papers. They are 13.1% of the 815 CV papers in this collection. Switch between counts and within-domain percentages, then select a cell to read its papers, abstracts, source links, and classification evidence. Filters recalculate the matrix and the paper list together.

## Coverage and data notes

The catalogue contains **7,342 publication records** representing **7,339 unique titles**. It covers ICML, NeurIPS, ICLR, AAAI, and IJCAI from 2016–2026, the World Conference on Explainable Artificial Intelligence (xAI) from 2023–2026, and the IJCAI Workshop on Explainable Artificial Intelligence (WXAI) from 2017–2020. Both papers centered on XAI and broader related work are included; the website lets you filter these scopes.

The catalogue retains separate publication records when the same title appears more than once; the matrix counts each unique title once. Classification uses rules applied to titles and abstracts, so some labels may be wrong or incomplete. **Review suggested** flags uncertain assignments for checking; it is not a probability of correctness. Counts describe this collection, not the prevalence of work across the entire XAI field. For scholarly citations and detailed claims, check the original papers linked in the catalogue.

## Feedback

Suggestions on the tutorial's overall framing, missing papers, or misclassified entries are welcome through [GitHub Issues](https://github.com/yiweishi-cn/XAI-10years/issues). For a paper correction, please include its title or source URL and the proposed category. We plan to refine the tutorial before considering an arXiv version.

**Authors:** Yiwei Shi and Weiru Liu · University of Bristol
