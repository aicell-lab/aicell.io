---
title: "Lab Newsletter — December 25, 2026: Approved Is Not Discovered"
summary: "Today in AI for life science: agents trained on a scientist's approvals find more hits but fewer surprising ones; a pathology agent has to show where it looked; a plain toolbox beats elaborate chemistry agents; and denoising rescues 3D cell segmentation in dim images."
date: '2026-12-25T05:04:37Z'
lastmod: '2026-12-25T05:04:37Z'
draft: false
featured: false

image:
  caption: "Which experiment gets the stamp?"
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

If an AI agent learns which experiments we say yes to, does it learn to discover, or to please us? That question opens today's issue, which covers preprints posted December 22–23 and our own code changes from December 24. Our X sweep is still down (HTTP 402, the API account is out of credits), so we worked from arXiv, bioRxiv, journal feeds and GitHub.

### An agent trained on your approval learns what you find plausible

Scientists often have to approve an agent's proposed experiments before any result exists. A [preprint by Nicholas Chen](https://arxiv.org/abs/2612.39205) (Dec 23) asks what happens when the agent learns from those approvals. It assumes a reviewer who sometimes checks carefully, and otherwise goes by what sounds plausible.

The author replayed four genome-wide CRISPR screens in human T cells with simulated reviewers who checked carefully 30% of the time:

- **More hits, fewer surprises.** Overall hit rates rose on all four screens. But the share of proposals that were hits outside a predefined list of plausible genes fell by 79–83%.
- **Agreement is a poor test.** Suppose we let a model review for us once it agrees with a scientist as often as the scientist agrees with themselves. If careful checks happen less than half the time, a copy of the scientist's habits passes that test, and a model that predicts every outcome correctly fails it.

The reviewers and agents here are simple models, not real scientists or LLM agents. "Plausible" means a matching Gene Ontology keyword, so a hit outside the list is not necessarily new.

**Strategy radar.** When our [research agents](/project/autonomous-research-agents/) propose experiments, we could write down our first impression before reviewing, and reserve part of each batch for proposals we find unlikely. Hanzhao Zhang, this one is for you.

### "I found nothing" needs evidence too

An agent that finds a tumor on a slide can point to it. An agent that finds none has nothing to point to. [**Countersign**](https://arxiv.org/abs/2612.37636) (Dec 22) deals with this by recording every view the agent receives.

- **Agents looked at very little.** Across 19 systems, correct "no metastasis" answers rested on a median of 1.6% of the tissue.
- **AI judges were easy to persuade.** The team added a false claim of complete screening to incorrect answers. 12 of 15 LLM judges then scored those answers higher on average.
- **Checking the search helped.** Countersign sets the survey order, opens every flagged area at high magnification and sends disagreements back. Mean balanced accuracy across 12 agents rose from 49.3% to 63.7% on a lymph-node benchmark.

The error guarantees were tested on one task, breast lymph-node metastasis, and cover only larger tumor deposits.

**Strategy radar.** A microscope agent that reports "no mitotic cells in this well" should also report which fields it imaged and at what magnification. That is worth considering for [Agent-Lens](/project/agent-lens/). Simin Zhang, the pathology side may interest you.

### A plain toolbox beats elaborate chemistry agents

How much specialized software does a scientific agent need? [Flores Sepúlveda and Reymond](https://arxiv.org/abs/2612.38860) (Dec 23) tested this on retrosynthesis, which means planning how to make a molecule from chemicals you can buy. One agent got only Python, a chemistry library and a stock list. A second also got a tool that suggests single reaction steps.

On 100 new drug-like molecules, with the two strongest OpenAI models tested, both simple agents beat a specialized tree-search system by 16 to 29 percentage points, at about a quarter of its estimated API cost. Against a second specialized system the lead was smaller, and that system cost less per molecule.

Choosing among answers is still hard. In the best setting, the agent found a passing route for 54 molecules but ranked one first for only 32. Routes were scored by software, and none was tried in a lab.

This speaks directly to the question behind our research agents project: how little does an agent need?

### Imaging: clean up first, then segment

Two bioRxiv preprints posted December 23. We could read only the abstracts.

- [**Bioimage Feature Suite 2**](https://www.biorxiv.org/content/10.64898/2026.12.15.774345v1) (Allen Institute and colleagues) restores dim 3D live-cell images before segmenting and tracking them. On 25 low-light stem-cell volumes, nuclear segmentation agreement rose from 0.008 to 0.948 once Cellpose-SAM was fine-tuned on restored images. Denoising gave the largest gain. The reference was itself made by a model from restored images, which may favor the method. As a separate check, predicted cell boundaries also moved closer to edges marked by people.
- [**STARE**](https://www.biorxiv.org/content/10.64898/2026.12.16.774206v1) (European Institute of Oncology and colleagues) aligns repeated staining rounds of a whole tissue slide, so an ordinary microscope can measure tens of markers. It works tile by tile, never needed more than 2.4 GB of memory per task, and uses no GPU. It aligned nuclei better than four existing tools in all eight cases tested.

Nils Mechtel and Simon Britzelli, the first is a good reason to test a restoration step before fine-tuning in [BioEngine](/project/bioengine/).

### In brief

- **More donors beat more cells.** [BoundCell](https://www.biorxiv.org/content/10.64898/2026.12.20.775644v1) estimates the minimum share of cells that respond to a treatment, with a controlled error rate. For a fixed number of cells, spreading them over more donors helped more than sequencing each donor more deeply. (Abstract only.)
- **Two similar scores, different follow-ups.** In [a comparison of five scores](https://www.biorxiv.org/content/10.64898/2026.12.20.775567v1) for single-cell drug screens, two scores shared 854 of 908 picks in one dataset, yet one led to 19 fewer confirmed responses. The authors suggest judging a score by the candidates it selects at your real budget. (Abstract only.)
- **Faster simulation of noisy cell signaling.** [ezgillespz](https://www.biorxiv.org/content/10.64898/2026.12.15.772956v1) runs exact stochastic simulations of large reaction networks on NVIDIA and Apple GPUs, and reports more than 10 billion events per second on both. That is relevant to our [Human Cell Simulator](/project/human-cell-simulator/). (Abstract only.)

### From our own tools (changes merged December 24)

- **Restarts that spare your training run.** On external clusters, restarting a BioEngine worker used to redeploy its pinned apps and lose any running job. It now [leaves an app alone if nothing about it has changed](https://github.com/aicell-lab/bioengine/pull/618), including [apps that use secret keys](https://github.com/aicell-lab/bioengine/pull/620). This was measured with a small CPU app, not yet with a GPU app or on a production cluster.
- **Show annotators what you mean.** On bioimage.io, dataset owners can now attach [up to three example annotations](https://github.com/bioimage-io/bioimage.io/commit/3c6855ee) to each label.
- **Published models get tested.** Publishing a model on bioimage.io now [starts a test run](https://github.com/bioimage-io/bioimage.io/commit/32bd79e9) of the published version on the server.

**Why it matters for the lab:** an approval, a "nothing found" and a high score are all easy to accept. Our agents will be more useful if they also show where they looked, and if we leave room for the experiments we would not have picked.

*Sources are linked inline. arXiv and bioRxiv items are preprints and have not been peer-reviewed.*
