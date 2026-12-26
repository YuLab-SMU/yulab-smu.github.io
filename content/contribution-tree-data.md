---
slug: contribution-tree-data
title: "Phylogenetic Data Integration and Visualization"
---


<style>
    @media only screen and (max-width: 768px) {
        td {
            display: block;
        }
    }
</style>


Phylogenetic software writes trees in its own dialect, and the annotations people actually care about — divergence times, traits, geography, omics measurements — live in separate files. The packages below treat the tree as a data object rather than a picture: parse almost any tree file, attach data to its nodes and tips, and draw the result with ggplot2.


Two monographs have been published to introduce this series of work: "[Data integration, manipulation and visualization of phylogenetic trees](https://www.routledge.com/Data-Integration-Manipulation-and-Visualization-of-Phylogenetic-Trees/Yu/p/book/9781032233574)" (in English) by CRC Press and 《[R实战：系统发育树的数据集成操作与可视化](https://weread.qq.com/web/bookDetail/8ad32a00813ab81bbg0183d2)》 (in Chinese) by Publishing House of Electronics Industry (电子工业出版社).

<a href="https://www.routledge.com/Data-Integration-Manipulation-and-Visualization-of-Phylogenetic-Trees/Yu/p/book/9781032233574"><img src="https://yulab-smu.top/treedata-book/9781032233574_cover_review.png" style="height:320px;border:2px solid black;"/></a>
<a href="https://weread.qq.com/web/bookDetail/8ad32a00813ab81bbg0183d2"><img src="/images/book-cover-cn.png" style="height:320px;border:2px solid black;"/></a>


----

## 1. Parsing and Integrating Phylogenetic Data


<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:25%">

<a href="https://academic.oup.com/mbe/article/37/2/599/5601621"><img src="/images/ggtree/treeio-2020.png" style="width:100%; max-width:1000px;"/></a>


</td>
<td style="border:none;">

BEAST, MrBayes, RAxML, IQ-TREE, ape, phangorn — each writes trees in its own format, and none of them carry your annotations. [treeio](https://www.bioconductor.org/packages/treeio) parses standard and non-standard tree files into a single `treedata` object (tree + tip data + node data), merges in external data, and exports back out for downstream analysis or for other tools. Published in [*Molecular Biology and Evolution*](https://academic.oup.com/mbe/article/37/2/599/5601621) in 2020.

</td>
</tr>
</table>


## 2. Visualizing Phylogenetic Trees with Grammar of Graphics


<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:25%">

<a href="http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12628/abstract"><img src="/images/ggtree/ggtree-2017.png" style="width:100%; max-width:1000px;"/></a>


</td>
<td style="border:none;">


Most tree viewers draw branches and stop there. [ggtree](https://www.bioconductor.org/packages/ggtree) applies the grammar of graphics to trees: the phylogeny is just another layer in ggplot2, so colored clades, tip labels, heatmaps, silhouettes and divergence-time axes are layers you add, theme and facet like anything else. Published in [*Methods in Ecology and Evolution*](http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12628/abstract) in 2017; an invited protocol paper in [*Current Protocols in Bioinformatics*](https://currentprotocols.onlinelibrary.wiley.com/doi/abs/10.1002/cpbi.96) (2020) is the standard how-to.


</td>
</tr>
</table>


## 3. Associating and Visualizing Data on Phylogeny


<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:25%">

<a href="https://doi.org/10.1093/molbev/msab166"><img src="/images/ggtree/ggtreeExtra-2021.png" style="width:100%; max-width:1000px;"/></a>


</td>
<td style="border:none;">

Two jobs come up repeatedly: draw data on the tree itself (rings, heatmaps, branch segments), or restructure external data along the tree's topology so it can be plotted in any layout and aligned back. ggtree covers the first; [ggtreeExtra](https://www.bioconductor.org/packages/ggtreeExtra) packages the second — densmaps, subtrees, bi-level annotation — on top of it. Published in [*Molecular Biology and Evolution*](https://academic.oup.com/mbe/article/35/12/3041/5142656) (2018) and [*MBE*](https://doi.org/10.1093/molbev/msab166) (2021).

</td>
</tr>
</table>



## 4. Enhancing Reproducibility



<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:25%">

<a href="https://onlinelibrary.wiley.com/doi/abs/10.1002/imt2.56"><img src="/images/ggtree/imeta-2022.png" style="width:100%; max-width:1000px;"/></a>


</td>
<td style="border:none;">

A plotted tree is usually a dead PNG: you cannot get the data back out or re-render it with different annotations. The `ggtree` object keeps the tree, the data, and the plotting instructions together as one R object — render it to an image, extract the tree or annotations back out, or hand the same object to a different layout. Published in [*iMeta*](https://onlinelibrary.wiley.com/doi/abs/10.1002/imt2.56) in 2022.

</td>
</tr>
</table>

## 5. Extending to General Hierarchical Structures


<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:25%">

<a href="https://www.bioconductor.org/packages/ggtreeDendro"><img src="/images/ggtree/ggtreeDendro.png" style="width:100%; max-width:1000px;"/></a>


</td>
<td style="border:none;">

Nothing in the grammar requires the input to be a phylogeny. [ggtreeDendro](https://www.bioconductor.org/packages/ggtreeDendro) applies the same machinery to hierarchical clustering and other tree-like structures; [ecluster](https://github.com/YuLab-SMU/ecluster) (in progress) extends it to omics cluster hierarchies.

</td>
</tr>
</table>

----

## Feedback from the academic community


<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:75%">

> It is embarrassing to me that I just learned about "**ggtree**" this month, but I am looking forward to incorporating it into several projects in my lab.  I am looking forward to using it to visualizing annotation results after doing BLAST or FASTA similarity searches, and for high lighting errors in protein sequences among closely related organisms.  I have been searching for a tool like "**ggtree**" for several years, not appreciating that you had already built it.  So my interest in recruiting your paper is somewhat selfish.  I would like more help in understanding how to add graphical annotations to the leaves of trees.
>
> -- The email from Professor [William Pearson](https://fasta.bioch.virginia.edu/wrpearson/) (ISCB Fellow), dated September 14, 2019, invited [Guangchuang Yu](https://twitter.com/guangchuangyu) to contribute to *Current Protocols in Bioinformatics*.


</td>
<td style="border:none;">
<a href="https://fasta.bioch.virginia.edu/wrpearson/"><img src="https://fasta.bioch.virginia.edu/wrpearson/wrp_crop_2018.jpg" width='200px'/></a>
</td>
</tr>
</table>


## Publications


<font size="3">

+ M Chen<sup>#</sup>, X Luo<sup>#</sup>, S Xu<sup>#</sup>, L Li, J Li, Z Xie, Q Wang, Y Liao, B Liu, W Liang, K Mo, Q Song, X Chen<sup>\*</sup>, TTY Lam<sup>\*</sup>, __G Yu__<sup>\*</sup>. [Scalable method for exploring phylogenetic placement uncertainty with custom visualizations using treeio and ggtree](https://doi.org/10.1002/imt2.269). __*iMeta*__. 2025, 4(1):e269.
+ L Zhan<sup>#</sup>, X Luo<sup>#</sup>, W Xie<sup>#</sup>, XA Zhu<sup>#</sup>, Z Xie, J Lin, L Li, W Tang, R Wang, L Deng, Y Liao, B Liu, Y Cai, Q Wang, S Xu<sup>\*</sup>, __G Yu__<sup>\*</sup>. [shinyTempSignal&#58; an R shiny application for exploring temporal and other phylogenetic signals](https://www.sciencedirect.com/science/article/pii/S167385272400033X). __*Journal of Genetics and Genomics*__. 2024, 51(7):762-768.
+ L Li, W Xie, L Zhan, S Wen, X Luo, S Xu, Y Cai, W Tang, Q Wang, M Li, Z Xie, L Deng, H Zhu, __G Yu__<sup>\*</sup>. [Resolving Tumor Evolution&#58; A Phylogenetic Approach](https://www.sciencedirect.com/science/article/pii/S2667005424000206). __*Journal of the National Cancer Center*__. 2024, 4(2):97-106.
+ S Xu, L Li, X Luo, M Chen, W Tang, L Zhan, Z Dai, TT. Lam, Y Guan, __G Yu__<sup>\*</sup>. [Ggtree&#58; A serialized data object for visualization of a phylogenetic tree and annotation data](https://onlinelibrary.wiley.com/doi/full/10.1002/imt2.56). __*iMeta*__, 2022, 1(4):e56.
+ __G Yu__. Data Integration, Manipulation and Visualization of Phylogenetic Treess (1st edition). __*Chapman and Hall/CRC*__, 2022. doi: [10.1201/9781003279242](https://doi.org/10.1201/9781003279242)
+ L Zhou<sup>#</sup>, T Feng<sup>#</sup>, S Xu, F Gao, TT Lam, Q Wang, T Wu, H Huang, L Zhan, L Li, Y Guan, Z Dai<sup>\*</sup>, __G Yu__<sup>\*</sup>. [ggmsa&#58; a visual exploration tool for multiple sequence alignment and associated data](https://doi.org/10.1093/bib/bbac222). __*Briefings in Bioinformatics*__. 2022, 23(4):bbac222.
+ S Xu, Z Dai, P Guo, X Fu, S Liu, L Zhou, W Tang, T Feng, M Chen, L Zhan, T Wu, E Hu, Y Jiang<sup>\*</sup>, X Bo<sup>\*</sup>, __G Yu__<sup>\*</sup>. [ggtreeExtra&#58; Compact visualization of richly annotated phylogenetic data](https://doi.org/10.1093/molbev/msab166). __*Molecular Biology and Evolution*__. 2021, 38(9):4039-4042.
+ __G Yu__<sup>\*</sup>. [Using ggtree to Visualize Data on Tree-Like Structure](https://doi.org/10.1002/cpbi.96). __*Current Protocols in Bioinformatics*__. 2020, 69(1):e96.
+ LG Wang, TTY Lam, S Xu, Z Dai, L Zhou, T Feng, P Guo, CW Dunn, BR Jones, T Bradley, H Zhu, Y Guan, Y Jiang, __G Yu__<sup>\*</sup>. [treeio&#58; an R package for phylogenetic tree input and output with richly annotated and associated data](https://doi.org/10.1093/molbev/msz240). __*Molecular Biology and Evolution*__. 2020, 37(2):599-603.
+ __G Yu__<sup>\*</sup>, TTY Lam, H Zhu, Y Guan<sup>\*</sup>. [Two methods for mapping and visualizing associated data on phylogeny using ggtree](https://academic.oup.com/mbe/article-abstract/35/12/3041/5142656). __*Molecular Biology and Evolution*__. 2018, 35(12):3041-3043.
+ __G Yu__, DK Smith, H Zhu, Y Guan, TTY Lam<sup>\*</sup>. [ggtree&#58; an R package for visualization and annotation of phylogenetic trees with their covariates and other associated data](http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12628/abstract). __*Methods in Ecology and Evolution*__. 2017, 8(1):28-36.

</font>
