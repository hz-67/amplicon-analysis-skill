# Amplicon Analysis Skill

面向短读长 16S/ITS marker-gene 扩增子的 Codex skill，以及它的静态项目展示网站。

## 内容

- `skills/amplicon-analysis/`：QIIME 2/DADA2 技能源码。
- `docs/`：可直接发布到 GitHub Pages 的静态网站。
- `.github/workflows/pages.yml`：GitHub Pages 自动部署工作流。

## 技能范围

工作流覆盖：

1. 研究设计、元数据与样本对应检查；
2. 数据导入、read summary 与质量图审查；
3. DADA2 去噪、嵌合体过滤与 ASV 特征表审计；
4. 引物和区域匹配的物种分类；
5. 系统发生与 α/β 多样性；
6. 分类组成、排序、统计检验与可视化；
7. PERMANOVA/PERMDISP、ANCOM-BC2 和稳健性分析；
8. 将观察、关联、限制和后续假设分开的证据化结论。

本技能不用于宏基因组 shotgun/mWGS。MetaPhlAn 官方文档明确面向
metagenomic shotgun sequencing，因此不会用于扩增子。

## 安装

在 PowerShell 中：

```powershell
git clone https://github.com/hz-67/amplicon-analysis-skill.git
Copy-Item .\amplicon-analysis-skill\skills\amplicon-analysis `
  "$HOME\.codex\skills\" -Recurse
```

安装后的目录为：

```text
C:\Users\lenovo\.codex\skills\amplicon-analysis
```

它位于个人自动发现技能目录，可以在分析项目里显式调用
`$amplicon-analysis`。

## 本地预览网站

直接打开 `docs/index.html` 即可，或运行：

```powershell
python -m http.server 8000 --directory docs
```

然后访问 `http://localhost:8000`。

## 主要事实来源

- [QIIME 2 Moving Pictures](https://docs.qiime2.org/en/stable/tutorials/moving-pictures/)
- [QIIME 2 Cancer Intervention](https://docs.qiime2.org/en/stable/tutorials/cancer-intervention/)
- [QIIME 2 Gut-to-soil](https://docs.qiime2.org/en/stable/tutorials/gut-to-soil/)
- [QIIME 2 taxonomic classifiers](https://library.qiime2.org/data-resources)
- [MetaPhlAn 4.3](https://github.com/biobakery/MetaPhlAn/wiki/MetaPhlAn-4.3)

QIIME 2 的动作和参数随版本变化。技能要求执行前检查 `qiime info` 和
`qiime <plugin> <action> --help`，不会把历史教程命令直接当作任意版本的有效命令。
