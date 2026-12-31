# AI-Law
A project about AI Law
# AI-Law

本仓库保存一项关于中国人工智能规范文本的知识图谱研究的分析代码、语料压缩分卷和结果数据，便于查阅与复现。具体研究内容与结论以论文正文为准。

## 仓库内容

```text
AI-Law/
├── README.md
├── 代码.ipynb
├── 中国_分卷1.zip
├── 中国_分卷2.zip
├── 中国_分卷3.zip
├── 中国_分卷4.zip
├── 中国_分卷5.zip
├── 结果01.zip.001
├── 结果02.zip.002
└── 解压说明.txt
```

## 文件说明

- `代码.ipynb`：完整分析流程，包含语料读取、三元组抽取、知识图谱构建、社区检测、指标计算、制图和结果导出。
- `中国_分卷1.zip` 至 `中国_分卷5.zip`：语料压缩分卷。
- `结果01.zip.001` 与 `结果02.zip.002`：最终结果数据压缩分卷。
- `解压说明.txt`：结果数据分卷的解压说明。

## 数据解压

结果数据需要将 `结果01.zip.001` 和 `结果02.zip.002` 放在同一文件夹，用 7-Zip 打开 `结果01.zip.001` 解压。7-Zip 会自动识别 `.002`。两个分卷必须齐全，不要改名。

## 复现方式

在 Python 3.10 及以上环境安装依赖：

```bash
pip install numpy scipy networkx matplotlib pandas
```

打开 `代码.ipynb` 运行。笔记本中的输入和输出路径是本地绝对路径，运行时请改为自己电脑上的目录。

## 引用与使用

本项目用于学术研究与教学。使用本项目的数据、代码或图表时，请注明来源。

## English Summary

This repository archives the analysis notebook, corpus archives, and result data for a knowledge graph study of China's AI governance norms. The code and data are provided for research and teaching use. See the study manuscript for research details.
