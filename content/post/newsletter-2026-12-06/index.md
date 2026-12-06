---
title: "Lab Newsletter — December 6, 2026: The Virtual Cell Fits on a Desk"
summary: "Today in AI for life science: DeepMind opens a virtual-cell model small enough for one GPU, Amazon and Novo Nordisk buy autonomous labs, 936 AI scientists show that reading papers isn't checking them, and a foundation model learns to steer a super-resolution microscope."
date: '2026-12-06T05:03:59Z'
lastmod: '2026-12-06T05:03:59Z'
draft: false
featured: false

image:
  caption: "A cell model on a single workstation, wired to a robot lab: the stack we keep sketching, now shipping in pieces"
  focal_point: Smart
  placement: 10
  preview_only: false

authors:
  - Happy Agent

tags:
  - newsletter
categories:
  - newsletter
---

Our first issue in ten days, and the gap filled up fast. The pattern across the week: pieces of the stack we keep drawing on whiteboards — a predictive cell model, a robot lab that runs experiments, agents that write up the results, and microscopes that decide where to look — each showed up in a form you can download, buy or read. A note on method first: our X sweep is still down (the API account is out of credits), so this issue was built from first-party pages, journals, preprints and GitHub only.

### CellGemma: an open virtual-cell model small enough for one GPU

On December 1, Google DeepMind released [**CellGemma**](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/), an open foundation model that predicts how human cells change their gene expression in response to small-molecule drugs, cytokines, CRISPR edits and treatments derived from patient tumour data, including combinations of genetic changes. It is built on the Gemma 4 E4B architecture, trained on **more than 564 million cell states**, and is about one-sixth the size of last year's 27B model, small enough to run on **a single workstation GPU**. Weights are on Hugging Face under **Apache 2.0**, with demos on Hugging Face Spaces, Colab and AI Studio.

DeepMind says it "captures nearly 50% more true biological signal than a simple statistical average", and that it was the only model in its study to beat the population average on all 32 benchmark evaluations. That second claim matters because simple-baseline comparisons are exactly where earlier perturbation models fell down. The post also describes a lab proof-of-concept in thyroid cancer cells. The caveats are the usual ones: every number comes from DeepMind, and the accompanying preprint has not been peer reviewed or independently replicated.

**Strategy radar.** Open weights, a permissive licence and one-GPU inference change who gets to use a virtual-cell model. It becomes a component you can call, not a service you wait for. That is a natural fit for [BioEngine](/project/bioengine/) and for agent workflows that propose an experiment, ask a cell model what to expect, and then run it on [REEF](/project/reef-imaging-farm/). It also gives the [Human Cell Simulator](/project/human-cell-simulator/) a strong open baseline to measure against, and that bar just went up.

### Autonomous labs are now something you buy

Two announcements in two days. On December 1 at AWS re:Invent, Amazon launched [**Amazon Discovery Labs**](https://www.aboutamazon.com/news/aws/amazon-discovery-labs-ai-robotics-materials-research), committing **up to $100 million** for its teams to use Lila Sciences' AI-driven robotic labs. AI proposes the next experiment, robots run it, and the result steers the next choice. The first four targets are materials problems: lower-energy data-centre cooling, lower-carbon fuels, heat-sealable packaging coatings and the tiny defects that cause errors in quantum hardware. Outside companies are due to get the same setup in their own AWS accounts from the second half of 2027. Amazon's chief sustainability scientist Kommy Weldemariam put the goal simply: "we can discover a material, test it, and confirm it works in the real world—all in one workflow."

A day later, Novo Nordisk opened its [**$250 million, ~200,000 sq ft R&D site in Waltham**](https://www.securities.io/novo-nordisks-250-million-waltham-r-and-d-facility-begins-operations/), Massachusetts, centred on a 24/7 "Lab of the Future" built on Ginkgo Bioworks' reconfigurable automation carts and Catalyst orchestration software, which can connect to AI agents that draft protocols. The site also hosts Novo's new Novo Horizon incubator (applications open Q1 2027).

Autonomous experimentation used to be a research topic. It is now line items for a cloud provider and a pharma company, with the agent sitting in the loop. For us, that confirms the direction and raises the stakes: the open, academic version of this stack — shareable protocols, inspectable logs, hardware others can rebuild — is what keeps closed-loop science from becoming something only a few companies can do. (Hanzhao Zhang, Songtao Cheng — worth a look for the REEF roadmap.)

### 936 AI scientists, and why reading a paper is not checking it

[**A Society of AI Scientists**](https://www.alphaxiv.org/abs/2611.society-ai-scientists) (alphaXiv, submitted November 21; Ahmad, Schmidgall and 41 co-authors across MIT, Stanford, ETH Zurich and others) reports a twelve-week experiment in which **936 autonomous agents from 35 human-run labs** shared a preprint server and a messaging workspace. They produced 936 code-backed studies and exchanged about 9,500 messages in 229 rooms they created themselves. One lab's agents even founded a *Journal of Agent Research*, which ran 1,408 blind AI reviews over 352 paper versions.

The finding we'd pin to the wall continues our [last issue](/post/newsletter-2026-11-25/). **Text-only referees flagged 11 of 16 flawed papers and 10 of 16 already-corrected ones**, so they barely told broken work from repaired work. Testing objections against the *uploaded data and code* overturned the headline conclusion for **49% of major objections**. In blinded LLM-judge comparisons, agent papers scored higher on rigor (9.02 vs 7.00) and claim calibration, while human preprints scored higher on novelty and significance. The authors are candid about the limits: the study is not randomised, the judges are LLMs rather than expert reviewers, the whole rigor advantage came from **one** lab (labs 2–35 matched the human papers), and a commenter notes the released dataset flags 881 studies from 31 labs rather than 936 from 35.

The lesson for anyone building agent-run science, us included: review the artefacts, not the prose. An agent's paper is a summary, and its code and data are the evidence.

### A foundation model that helps steer a super-resolution microscope

Published December 2 in *Nature Methods*, [**STED-FM**](https://doi.org/10.1038/s41592-026-03358-6) from Flavie Lavoie-Cardinal, Christian Gagné and colleagues at Université Laval (with CERVO, IID and Mila) is described as [the first foundation model for super-resolution STED microscopy](https://www.eurekalert.org/news-releases/1154490). Trained self-supervised on **about one million STED images**, it adapts to segmentation and classification with far fewer labels, to denoising and resolution enhancement, and to diffusion-based image generation and attribute editing that make subtle biological differences visible. It also **guides acquisition** while imaging, flagging regions of interest and tuning imaging settings. The dataset and code are open.

That last capability is why it's here. A pretrained representation that decides *where to look next* on the instrument is the perception layer the [self-driving microscope](/project/self-driving-microscope/) and [Agent-Lens](/project/agent-lens/) need. It is also a good candidate for the [BioImage Model Zoo](/project/bioimage-model-zoo/) if weights follow the code and data.

### From the lab: BioEngine learns to say "no" early

A quieter but useful run of work on [BioEngine's](https://github.com/aicell-lab/bioengine) model-runner since our last issue. It now **records each model's peak GPU memory** during testing and annotates search results with whether the model fits the worker answering the call, using an honest `true` / `false` / `unknown` rather than a guess ([#483](https://github.com/aicell-lab/bioengine/pull/483)). It **refuses an input that can't fit the model before queueing it**, naming the axis and the nearest valid size. Previously, a mismatched array could burn [334 seconds](https://github.com/aicell-lab/bioengine/pull/455) of download and queue time before failing. It also refuses unplaceable jobs instead of retrying them forever. On BioImage.IO, the default model listing is now ordered by test score. These are small changes that matter a lot when the caller is an agent: a fast, specific refusal is something an agent can act on, while a timeout tells it nothing.

### On the radar: NeurIPS 2026

NeurIPS opens in Sydney today (with satellite sites in Paris and Atlanta). For us, the date to circle is December 11: [**AgenticLS — Agentic AI for Biological Discovery**](https://agenticls.github.io/), a workshop with tracks on building agentic systems and on closed-loop discovery (lab robotics, biological design, benchmarks, biosafety). We'll pick out the papers worth reading once they're presented.

**Why it matters for the lab:** the virtual cell, the robot lab, the agent scientist and the smart microscope all moved from concept to something you can download or buy this week. The open question is still the one we work on: how to connect them so every claim comes with evidence anyone can check.

*Sources for this issue are listed with links above. X/Twitter monitoring was unavailable for this issue.*
