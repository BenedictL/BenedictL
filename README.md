
[README.md](https://github.com/user-attachments/files/36444886/README.md)<div align="center">

<img src="assets/header.svg" width="100%" alt="Benedict Lourduraj: Bioinformatics × Workflow Engineering × Cloud × ML"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-benedictl-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b1220)](https://linkedin.com/in/benedictl)
[![Email](https://img.shields.io/badge/Email-benedict.lourdu-2dd4bf?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b1220)](mailto:benedict.lourdu@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-FU_Berlin-a78bfa?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0b1220)](https://userpage.fu-berlin.de/benedil99/)
[![Seqera](https://img.shields.io/badge/Seqera-Nextflow_certified-0DC09D?style=for-the-badge&logo=nextflow&logoColor=white&labelColor=0b1220)](https://github.com/BenedictL/nf-variant-calling)

</div>

<img src="assets/now.svg" width="100%" alt="Now: Werkstudent in the Genomic Epidemiology (GE) team at the Robert Koch Institute, M.Sc. Bioinformatics at FU Berlin, Seqera Nextflow certificates, open to Werkstudent roles"/>

## `01` &nbsp;About<div align="center">

<img src="assets/header.svg" width="100%" alt="Benedict Lourduraj: Bioinformatics × Workflow Engineering × Cloud × ML"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-benedictl-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0b1220)](https://linkedin.com/in/benedictl)
[![Email](https://img.shields.io/badge/Email-benedict.lourdu-2dd4bf?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b1220)](mailto:benedict.lourdu@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-FU_Berlin-a78bfa?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0b1220)](https://userpage.fu-berlin.de/benedil99/)
[![Seqera](https://img.shields.io/badge/Seqera-Nextflow_certified-0DC09D?style=for-the-badge&logo=nextflow&logoColor=white&labelColor=0b1220)](https://github.com/BenedictL/nf-variant-calling)

</div>

<img src="assets/now.svg" width="100%" alt="Now: Werkstudent in the Genomic Epidemiology (GE) team at the Robert Koch Institute, M.Sc. Bioinformatics at FU Berlin, Seqera Nextflow certificates, open to Werkstudent roles"/>

## `01` &nbsp;About

I'm a bioinformatician who came in through infrastructure. Four years of **Azure cloud engineering at Accenture** taught me how production systems fail; now I bring that discipline to genomics.

Today I'm a **Werkstudent in the Genomic Epidemiology (GE) team at the Robert Koch Institute**, alongside my **M.Sc. Bioinformatics at Freie Universität Berlin** (graduating Sep 2027).

**Where I'm heading**

- 🧬 **Clinical genomics & rare disease**: reading coding and non-coding variants together, not in isolation
- 🔬 **Proteomics & multi-omics** as extra evidence layers on top of the genome
- 📐 **ML × statistics**: models I can actually defend
- ⚙️ **Reproducible workflows** (Nextflow, Snakemake, containers) as the backbone of all of it

## `02` &nbsp;Featured work

<p align="center">
  <a href="https://github.com/BenedictL/SnakeLLM"><img src="assets/card-snakellm.svg" width="49%" alt="SnakeLLM"/></a>
  <a href="https://github.com/BenedictL/nf-variant-calling"><img src="assets/card-nf-variant-calling.svg" width="49%" alt="nf-variant-calling"/></a>
  <a href="https://github.com/BenedictL/VariantMind"><img src="assets/card-variantmind.svg" width="49%" alt="VariantMind"/></a>
  <a href="https://github.com/BenedictL/HelixEvidence"><img src="assets/card-helixevidence.svg" width="49%" alt="HelixEvidence"/></a>
  <a href="https://github.com/BenedictL/adenovirus-genome-pipeline"><img src="assets/card-adenovirus.svg" width="49%" alt="Adenovirus genome pipeline"/></a>
  <a href="https://github.com/BenedictL/linux-observability-stack"><img src="assets/card-observability.svg" width="49%" alt="Linux observability stack"/></a>
</p>

## `03` &nbsp;Under the hood

**[nf-variant-calling](https://github.com/BenedictL/nf-variant-calling)**: a Nextflow DSL2 pipeline I built stage by stage after the Seqera training. Every process has a `stub:` block, so the whole DAG can be checked in seconds; nf-test covers the full pipeline, single-end FASTP and the variant filter, and CI runs on every push.

<a href="https://github.com/BenedictL/nf-variant-calling"><img src="assets/pipeline.svg" width="100%" alt="nf-variant-calling DAG: samplesheet to FASTP, BWA-MEM, samtools, bcftools, SnpEff, with FastQC and MultiQC reporting"/></a>

**[SnakeLLM](https://github.com/BenedictL/SnakeLLM)**: can an LLM write a Snakemake pipeline you'd actually run? A *Plan* RAG picks the tools and their order, an *Execute* RAG grounds each one in a pinned BioContainers image, and the result is a pydantic-validated spec rendered to a Snakefile that must pass `snakemake --dry-run`. A benchmark harness compares models and RAG conditions; a QLoRA fine-tune of Qwen2.5-Coder-7B is the next arm.

<a href="https://github.com/BenedictL/SnakeLLM"><img src="assets/snakellm.svg" width="100%" alt="SnakeLLM architecture: prompt, Plan RAG and Execute RAG, LLM, PipelineSpec, Snakefile"/></a>

<details>
<summary><b>More on my GitHub</b></summary>
<br/>

| Repo | What it is |
|---|---|
| [bioinformatics-bootcamp](https://github.com/BenedictL/bioinformatics-bootcamp) | Fundamentals from scratch: shell one-liners, a FASTQ parser, null and overdispersion simulations, Benjamini–Hochberg, Needleman–Wunsch alignment |
| [adenovirus-genome-pipeline](https://github.com/BenedictL/adenovirus-genome-pipeline) | Snakemake: fastp → SPAdes → RagTag → MAFFT → IQ-TREE 2, with per-rule conda envs |
| [linux-observability-stack](https://github.com/BenedictL/linux-observability-stack) | Prometheus · Grafana · Netdata · cAdvisor in one compose file |

</details>

## `04` &nbsp;Toolbox

<img src="assets/stack.svg" width="100%" alt="Tech stack: Python, R, Bash, PowerShell, SQL, Nextflow, Snakemake, Azure, Google Cloud, Docker, PyTorch, Hugging Face, GATK, bcftools and more"/>

## `05` &nbsp;Journey

<img src="assets/timeline.svg" width="100%" alt="Timeline: B.Tech 2016, Accenture 2020, M.Sc. FU Berlin 2024, Robert Koch Institute 2026, Seqera certificates Nov 2026, M.Sc. expected Sep 2027"/>

## `06` &nbsp;Commits, eaten by a snake 🐍

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BenedictL/BenedictL/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/BenedictL/BenedictL/output/snake.svg"/>
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/BenedictL/BenedictL/output/snake.svg" width="100%"/>
</picture>

<br/><br/>

<a href="mailto:benedict.lourdu@gmail.com"><img src="assets/footer.svg" width="100%" alt="Open to Werkstudent roles in computational biology, bioinformatics engineering, data and ML"/></a>

<div align="center">
<sub>Every graphic here is a hand-built, self-hosted SVG, so nothing depends on third-party stats servers. 🇩🇪 <i>Ich lerne jeden Tag Deutsch.</i></sub>
</div>


I'm a bioinformatician who came in through infrastructure. Four years of **Azure cloud engineering at Accenture** taught me how production systems fail; now I bring that discipline to genomics.

Today I'm a **Werkstudent in the Genomic Epidemiology (GE) team at the Robert Koch Institute**, alongside my **M.Sc. Bioinformatics at Freie Universität Berlin** (graduating Sep 2027).

**Where I'm heading**

- 🧬 **Clinical genomics & rare disease**: reading coding and non-coding variants together, not in isolation
- 🔬 **Proteomics & multi-omics** as extra evidence layers on top of the genome
- 📐 **ML × statistics**: models I can actually defend
- ⚙️ **Reproducible workflows** (Nextflow, Snakemake, containers) as the backbone of all of it

## `02` &nbsp;Featured work

<p align="center">
  <a href="https://github.com/BenedictL/SnakeLLM"><img src="assets/card-snakellm.svg" width="49%" alt="SnakeLLM"/></a>
  <a href="https://github.com/BenedictL/nf-variant-calling"><img src="assets/card-nf-variant-calling.svg" width="49%" alt="nf-variant-calling"/></a>
  <a href="https://github.com/BenedictL/VariantMind"><img src="assets/card-variantmind.svg" width="49%" alt="VariantMind"/></a>
  <a href="https://github.com/BenedictL/HelixEvidence"><img src="assets/card-helixevidence.svg" width="49%" alt="HelixEvidence"/></a>
  <a href="https://github.com/BenedictL/adenovirus-genome-pipeline"><img src="assets/card-adenovirus.svg" width="49%" alt="Adenovirus genome pipeline"/></a>
  <a href="https://github.com/BenedictL/linux-observability-stack"><img src="assets/card-observability.svg" width="49%" alt="Linux observability stack"/></a>
</p>

## `03` &nbsp;Under the hood

**[nf-variant-calling](https://github.com/BenedictL/nf-variant-calling)**: a Nextflow DSL2 pipeline I built stage by stage after the Seqera training. Every process has a `stub:` block, so the whole DAG can be checked in seconds; nf-test covers the full pipeline, single-end FASTP and the variant filter, and CI runs on every push.

<a href="https://github.com/BenedictL/nf-variant-calling"><img src="assets/pipeline.svg" width="100%" alt="nf-variant-calling DAG: samplesheet to FASTP, BWA-MEM, samtools, bcftools, SnpEff, with FastQC and MultiQC reporting"/></a>

**[SnakeLLM](https://github.com/BenedictL/SnakeLLM)**: can an LLM write a Snakemake pipeline you'd actually run? A *Plan* RAG picks the tools and their order, an *Execute* RAG grounds each one in a pinned BioContainers image, and the result is a pydantic-validated spec rendered to a Snakefile that must pass `snakemake --dry-run`. A benchmark harness compares models and RAG conditions; a QLoRA fine-tune of Qwen2.5-Coder-7B is the next arm.

<a href="https://github.com/BenedictL/SnakeLLM"><img src="assets/snakellm.svg" width="100%" alt="SnakeLLM architecture: prompt, Plan RAG and Execute RAG, LLM, PipelineSpec, Snakefile"/></a>

<details>
<summary><b>More on my GitHub</b></summary>
<br/>

| Repo | What it is |
|---|---|
| [bioinformatics-bootcamp](https://github.com/BenedictL/bioinformatics-bootcamp) | Fundamentals from scratch: shell one-liners, a FASTQ parser, null and overdispersion simulations, Benjamini–Hochberg, Needleman–Wunsch alignment |
| [adenovirus-genome-pipeline](https://github.com/BenedictL/adenovirus-genome-pipeline) | Snakemake: fastp → SPAdes → RagTag → MAFFT → IQ-TREE 2, with per-rule conda envs |
| [linux-observability-stack](https://github.com/BenedictL/linux-observability-stack) | Prometheus · Grafana · Netdata · cAdvisor in one compose file |

</details>

## `04` &nbsp;Toolbox

<img src="assets/stack.svg" width="100%" alt="Tech stack: Python, R, Bash, PowerShell, SQL, Nextflow, Snakemake, Azure, Google Cloud, Docker, PyTorch, Hugging Face, GATK, bcftools and more"/>

## `05` &nbsp;Journey

<img src="assets/timeline.svg" width="100%" alt="Timeline: B.Tech 2016, Accenture 2020, M.Sc. FU Berlin 2024, Robert Koch Institute 2026, Seqera certificates Nov 2026, M.Sc. expected Sep 2027"/>

## `06` &nbsp;Commits, eaten by a snake 🐍

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BenedictL/BenedictL/output/snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/BenedictL/BenedictL/output/snake.svg"/>
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/BenedictL/BenedictL/output/snake.svg" width="100%"/>
</picture>

<br/><br/>

<a href="mailto:benedict.lourdu@gmail.com"><img src="assets/footer.svg" width="100%" alt="Open to Werkstudent roles in computational biology, bioinformatics engineering, data and ML"/></a>

<div align="center">
<sub>Every graphic here is a hand-built, self-hosted SVG, so nothing depends on third-party stats servers. 🇩🇪 <i>Ich lerne jeden Tag Deutsch.</i></sub>
</div>
