---
slug: contribution-ai-scientific-computing
title: "AI Infrastructure for R: aisdk, ggai and Rho"
---


<style>
    @media only screen and (max-width: 768px) {
        td {
            display: block;
        }
    }
</style>


Most AI tooling arrives as a chat window: fine for a demo, hard to build on. We took the opposite route and wrote the infrastructure as ordinary R packages, so that model providers, agents, tools and skills are R objects you can inspect, test and version like anything else. Three packages carry most of that work: [**aisdk**](https://github.com/YuLab-SMU/aisdk) (the runtime), [**ggai**](https://github.com/YuLab-SMU/ggai) (AI-assisted visualization on top of it), and [**Rho**](https://github.com/YuLab-SMU/Rho) (the workspace where a person and an agent actually do the analysis together).


----

## 1. Unified AI Runtime for R


<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:35%">

<a href="https://github.com/YuLab-SMU/aisdk"><img src="/images/ai-scientific-computing/aisdk_infographic.png" style="width:100%; max-width:1000px;"/></a>


</td>
<td style="border:none;">

[**aisdk**](https://github.com/YuLab-SMU/aisdk) is one R interface to the model providers: text generation, streaming responses, structured output, image generation and editing, stateful chat sessions, and custom providers that speak the common model APIs. Provider details sit behind a small set of generics, so switching from one model backend to another is a configuration change, not a rewrite. The package is on CRAN, and a family of extension packages (providers, channels, Shiny, MCP, evidence packs) builds on it.

</td>
</tr>
</table>


## 2. Agents, Tools, Skills, and Channels


Beyond calling a model, **aisdk** implements an agent runtime:

*   **Tool calling:** R functions are exposed to the model as callable tools with generated schemas — the agent can run your actual code, not just describe it.
*   **Agent workflows:** Agents, planners, coders, flows and teams compose multi-step scientific tasks.
*   **Skills:** Domain instructions, scripts and references are packaged and loaded progressively, so context is spent on what the task needs.
*   **Channels and integrations:** Console, Shiny, Quarto, R Markdown, Feishu, MCP and document workflows share the same runtime.
*   **Operational controls:** Hooks, telemetry, model registries and context management keep runs inspectable — when an agent does something wrong, you can see which tool call and which model version produced it.

The point of this layer is that an "AI workflow" is not a chat transcript. It is R objects, files and runs that you can debug with the same tools you use for the rest of your analysis.


## 3. Grammar-Guided AI Visualization


<table style="border:none; font-size: 90%; width:100%;">
<tr style="border:none;">
<td style="border:none;width:35%">

<a href="https://github.com/YuLab-SMU/ggai"><img src="/images/ai-scientific-computing/ggai_brain_dev_infographic.png" style="width:100%; max-width:1000px;"/></a>


</td>
<td style="border:none;">

The hard problem is not "make a pretty picture" — it is letting a model touch your analysis without corrupting it. [**ggai**](https://github.com/YuLab-SMU/ggai) treats visualization as compilation: a natural-language request becomes an editable plot session (a list of **ggplot2** layers with provenance), structural edits stay inside the grammar, and only the final cosmetic pass is allowed to redraw pixels. The edit history is recorded, so every change traces back to the instruction that caused it.

</td>
</tr>
</table>


## 4. Data-Grounded Scientific Communication


The **ggai** workflow supports several communication layers on top of the same statistical result:

*   **Structured editing:** Mappings, labels, legends, annotations, facets, scales and themes are revised iteratively while the figure remains a live **ggplot** object — nothing is flattened to an image until the statistics are settled.
*   **Diagram generation:** The same session format describes conceptual diagrams and explanatory graphics, not just data plots.
*   **Glyph and asset generation:** Domain-specific visual assets can be generated once and reused inside figures.
*   **Final figure polish:** A grounded redraw turns a correct-but-plain analysis figure into a publication-style explainer while keeping the statistical reference fixed — the model cannot silently change the data.

Case studies in the **ggai** repository run the workflow on real biological data, including a brain-development enrichment analysis that starts from differential expression and **clusterProfiler** results and ends in plot-reader explanations, infographic summaries and narrative figures.


## 5. Rho: A Shared Workspace for Human–Agent Work


**aisdk** and **ggai** supply the runtime and the figure pipeline; [**Rho**](https://github.com/YuLab-SMU/Rho) is where the work happens. It is a scientific workbench for R that puts a person and an external coding agent on the same project: same files, same runs, same results. Every command the agent runs is kept with its exit code and output; every question, file change and decision goes into one graph that both sides can read. The agent keeps its own tools and permissions — Rho is the shared state, not a sandbox. See [yulab-smu.top/Rho](https://yulab-smu.top/Rho/) for the documentation and the paper.


## 6. Relationship to Existing YuLab Contributions


This work extends the YuLab software ecosystem in a new direction:

*   It complements the [Data Visualization](/contribution-data-visualization) ecosystem: **ggai** adds AI-assisted editing and figure polish on top of grammar-based visualization.
*   It supports [Biological Knowledge Mining](/contribution-knowledge-mining) workflows by helping researchers inspect, summarize and communicate enrichment and omics results.
*   It provides reusable AI infrastructure that other R packages and domain-specific agents can build on — **Rho** is the first workspace built on top of it.

The goal is to make AI an auditable computational layer in scientific work rather than an opaque final step.


## Software and Resources


<font size="3">

+ [**aisdk**](https://github.com/YuLab-SMU/aisdk): A unified AI SDK for R — model providers, agents, tools, skills, channels, image generation, and MCP-oriented workflows. On CRAN.
+ [**aisdk documentation**](https://yulab-smu.top/aisdk/): Documentation and examples for provider access, agents, tools, sessions, skills, and integrations.
+ [**ggai**](https://github.com/YuLab-SMU/ggai): Grammar-guided AI visualization for **ggplot2** — editable sessions, compiler-backed plot edits, diagram specifications, glyph generation, and grounded figure polish.
+ [**Rho**](https://github.com/YuLab-SMU/Rho): A shared workbench where a person and an agent work on the same R project — same files, runs, results, and one record of how each result was reached. Docs at [yulab-smu.top/Rho](https://yulab-smu.top/Rho/).

</font>
