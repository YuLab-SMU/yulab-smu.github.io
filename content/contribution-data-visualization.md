---
slug: contribution-data-visualization
title: "Data Visualization Tools"
---


<style>
    @media only screen and (max-width: 768px) {
        td {
            display: block;
        }
    }
</style>


## Data Visualization Ecosystem

A large fraction of R graphics work is assembly: a heatmap from pheatmap, a tree from ape, a barplot from ggplot2, and then someone has to make them look like one figure. We wrote tools for two jobs — bridging the plotting systems that do not talk to each other, and giving the data types we analyze (trees, enrichment results, alignments, glycans) their own grammar instead of a pile of geom_abline calls.

## 1. General Purpose Plotting Tools

Base R, lattice, pheatmap and ggplot2 each have their own idioms, and mixing them usually means exporting static images and arranging them by hand. The packages below remove most of that friction.

*   **[plotbb](https://github.com/YuLab-SMU/plotbb):** A Grammar-of-Graphics layer for Base R graphics — build a plot as mappings and layers instead of one long sequence of drawing calls.
*   **[ggplotify](https://cran.r-project.org/package=ggplotify):** Coerces plots from other systems (Base, lattice, pheatmap, etc.) into ggplot objects, so they can be combined, themed, and extended like anything else in the ggplot2 ecosystem.
*   **[aplot](https://cran.r-project.org/package=aplot) & [aplotExtra](https://github.com/YuLab-SMU/aplotExtra):** Assembles subplots and, unlike plain plot arrangement, aligns them automatically — matching axes, reordering shared categories — based on the underlying data, so panels stay comparable instead of merely adjacent.
*   **[ggbreak](https://cran.r-project.org/package=ggbreak):** Axis breaks and axis cuts for ggplot2 that leave the data alone. Outliers no longer flatten the range you actually care about.
*   **[ggtangle](https://github.com/YuLab-SMU/ggtangle) & [ggflow](https://github.com/YuLab-SMU/ggflow):** ggtangle draws networks as ggplot layers inside the tidy framework; ggflow is a small grammar for Sankey-style flows and process diagrams.
*   **[ggfun](https://cran.r-project.org/package=ggfun):** Shared geoms, positions, and theme helpers used across the packages above.

Together they cover the gap between "R can draw it" and "I can assemble it": one grammar across systems, automatic alignment where it matters, and escapes for the cases ggplot2 does not handle well.

## 2. Specialized Visualization Tools

For domain data, general-purpose geoms are not enough. We wrote dedicated grammars for the structures that recur in our own analyses.

*   **Phylogenetic Visualization ([Phylogenetic Contribution](/contribution-tree-data)):** [**ggtree**](https://bioconductor.org/packages/ggtree), [**ggtreeExtra**](https://bioconductor.org/packages/ggtreeExtra), [**ggtreeSpace**](https://github.com/YuLab-SMU/ggtreeSpace), and [**ggtreeDendro**](https://bioconductor.org/packages/ggtreeDendro) treat a tree as data: nodes and tips carry annotations, and those annotations are drawn with the same grammar as any other ggplot layer.
*   **Functional Enrichment ([Knowledge Mining Contribution](/contribution-knowledge-mining)):** [**enrichplot**](https://bioconductor.org/packages/enrichplot) turns enrichment results into dotplots, cnet plots and term trees, so the answer to "which pathways changed" is a figure, not a table.
*   **Sequence & Genomic Visualization:** [**seqcombo**](https://github.com/YuLab-SMU/seqcombo) charts recombination and reassortment along a genome; [**ggmsa**](https://bioconductor.org/packages/ggmsa) draws multiple sequence alignments as publication figures.
*   **Single-Cell & Fine-Scale Omics:** [**ggsc**](https://github.com/YuLab-SMU/ggsc) and [**ivolcano**](https://github.com/YuLab-SMU/ivolcano) add geometries for single-cell embeddings and large feature tables.
*   **Glycobiology:** [**gglycan**](https://cran.r-project.org/package=gglycan) draws glycan structures in standard symbolic nomenclature (SNFG) as ggplot layers.

Several of these are on CRAN or Bioconductor and are cited across the literature; the phylogenetic and enrichment tools have their own contribution pages.

## 3. Semantic Enrichment

A smaller set of packages extends what a ggplot can contain: pictures, shapes, icons, and the labels that make a figure readable in a talk or a paper.

*   **[ggimage](https://cran.r-project.org/package=ggimage) & [scatterpie](https://cran.r-project.org/package=scatterpie):** ggimage places images inside the plot area; scatterpie embeds pie charts at point positions. Together they let one panel carry heterogeneous glyphs.
*   **[ggstar](https://cran.r-project.org/package=ggstar):** A family of star and polygon point shapes that stay distinguishable in small print and for color-blind readers.
*   **[emojifont](https://cran.r-project.org/package=emojifont), [shadowtext](https://cran.r-project.org/package=shadowtext), & [meme](https://cran.r-project.org/package=meme):** Typography helpers — emoji fonts, text with a halo for busy backgrounds, and meme-style annotation.
*   **[hexSticker](https://cran.r-project.org/package=hexSticker):** The standard tool for R package hex stickers.

## Community Impact

These packages are used well beyond the lab. ggtree alone appears in thousands of papers, and most of the CRAN tools above get installed as dependencies of other packages — people use them without necessarily knowing we wrote them.

---

## Selected Publications

<font size="3">

+ S Xu, M Chen, T Feng, L Zhan, L Zhou, __G Yu__<sup>\*</sup>. [Use ggbreak to effectively utilize plotting space to deal with large datasets and outliers](https://www.frontiersin.org/articles/10.3389/fgene.2021.774846). __*Frontiers in Genetics*__. 2021, 12:774846.
+ __G Yu__. Data Integration, Manipulation and Visualization of Phylogenetic Trees (1st edition). __*Chapman and Hall/CRC*__, 2022. doi: [10.1201/9781003279242](https://doi.org/10.1201/9781003279242)
+ S Xu, H Dai, X Bo, __G Yu__<sup>\*</sup>. [ggmsa&#58; a visual exploration tool for multiple sequence alignment and associated data](https://doi.org/10.1093/bib/bbab222). __*Briefings in Bioinformatics*__. 2021, 22(6):bbab222.

</font>
