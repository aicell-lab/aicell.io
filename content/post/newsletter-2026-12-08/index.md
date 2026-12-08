---
title: "Lab Newsletter — December 8, 2026: Transfer Before You Train"
summary: "Today in AI for life science: the Virtual Cell Challenge is won by careful statistical transfer, not one giant model; Nature Methods names genome-scale perturbation its Method of the Year; a NeurIPS poster argues scale alone can't solve biology; physics and cryo-ET meet in cell-scale membrane models; and BioEngine makes fine-tuned micro-SAM models keepable."
date: '2026-12-08T05:20:54Z'
lastmod: '2026-12-08T05:20:54Z'
draft: false
featured: false

image:
  caption: "Measured responses carried carefully from one cell to the next: this week's virtual-cell lesson"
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

Two issues in a row we've written about virtual-cell models you can download. Today we look at the results, and they are humbling. The best way to predict a cell's response this year was to **carry over what has already been measured, carefully**, not to scale up one model. The same message comes from a competition leaderboard, a journal's Method of the Year and a NeurIPS poster. A note on method: our X sweep is still down (the API account is out of credits), so this issue was built from first-party pages, journals, Crossref and GitHub only.

### Virtual Cell Challenge 2026: modular pipelines beat end-to-end models

Arc Institute has published its [**wrap-up of the 2026 Virtual Cell Challenge**](https://arcinstitute.org/news/virtual-cell-challenge-2026-wrap-up). Teams got only *unperturbed* control cells from six cell lines and had to predict the transcriptional response to 300 CRISPRi knockdowns. Three lines (AC16, MOLM13, U-87MG) decided the final ranking. 1,469 teams took part and 805 submitted a final entry.

- **1st: Illumina's BioInsight AI Lab (0.4399, $100K).** Their pipeline combines random-effects meta-analysis, an SVD and ridge correction, and cell synthesis. It was built on Illumina's Billion Cell Atlas, with tuning help from "LLM-based research agents running on eight NVIDIA H200 GPUs."
- **2nd: FlowState (0.3348),** an independent team that trained on **public data only**.
- **3rd: Xaira's X-team (0.3263).** It used its X-Cell diffusion model "to select and scale measured effects rather than to generate cells directly."

Arc's lessons are worth reading in full. All three podium teams built *modular* pipelines (estimate effects, adapt them to the new cell line, generate cells), and none used a single end-to-end model. Simply carrying over responses measured in other lines already captures much of the signal. Reference data and "how carefully it is transferred to a new context matter at least as much as model architecture." Arc is also frank about the limits. The 0.44 score "does not represent accuracy". Models recover roughly what a cross-line average would predict and miss what is specific to each line. They also call far too many genes differentially expressed: 122 to 4,200 in predictions, against a median of 22 to 44 in the measurements. Nearly all "unseen" targets had public data in other lines, so "zero-shot" is a generous label. The challenge returns next summer.

**Strategy radar.** The winning recipe here is an agent-tuned statistical pipeline with a strong baseline at its core, not a frontier model. That is good news for academic labs, and it shows how we should judge the [Human Cell Simulator](/project/human-cell-simulator/): against the cross-line average first, and only then against other models.

### Method of the Year: genome-scale cell perturbation

*Nature Methods* has named [**genome-scale cell perturbation**](https://www.nature.com/articles/s41592-026-03414-1) its Method of the Year 2026 (December issue). The editors say the scale of today's perturbation screens comes at a good moment, because these datasets are well suited as training data for AI. In the accompanying Comment, [**"Simulating the cell: from prediction to planning"**](https://www.nature.com/articles/s41592-026-03359-5), EPFL's **Charlotte Bunne** describes an AI virtual cell as a model that infers "cellular state" and predicts "how successive interventions would change it." Building one, she argues, means "learning state and dynamics together," "combining evidence across modalities and scales," and "guiding experiments towards the measurements needed to improve simulation and planning." Her data wish list includes paired multimodal measurements (omics, imaging, spatial), time courses, and *sequences* of perturbations, not just single ones. (Bunne discloses advisory roles at Recursion and Rivercell.)

That last point, a model that decides which measurement it needs next, is exactly the loop that the [self-driving microscope](/project/self-driving-microscope/) and [REEF](/project/reef-imaging-farm/) are built to close. Imaging is on her list of modalities, so a microscope that answers the model's questions is part of the job, not an add-on.

### "Bigger Isn't Better": a NeurIPS case against scale alone

Tonight in Sydney (Dec 8, 17:00 AEDT), **Kathryne Metcalf, Lorin Crawford, Mary L. Gray, Kevin K. Yang and Alex X. Lu** present the poster [*Bigger Isn't Better: Why the Indiscriminate Scaling of Foundation Models Can't Solve Biology*](https://neurips.cc/virtual/2026/loc/sydney/poster/140123). They argue that off-the-shelf datasets, architectures and benchmarks, combined with pressure to publish, have pushed protein, genomics and single-cell modelling "to prioritize scale, visibility, and convenience over progress." Their remedy is to fix the data and the incentives, and to aim for "theory-driven, fit-for-purpose models", with AlphaFold as the example to learn from. Read next to the Arc results, the timing is hard to miss.

### HMFF: physics fills in what cryo-ET can't see

From EMBL and collaborators, [**HMFF**](https://doi.org/10.1038/s41592-026-03248-x) (Maurer, Siggel, Jensen, Mahamid, Kosinski, Pezeshkian; *Nature Methods*, Dec 1) fits a physics-based membrane simulation to 3D electron-microscopy data. The images steer the shape, and the physics keeps the membrane realistic and fills in regions the data miss. It has been applied to *Mycoplasma pneumoniae*, to organelles (nucleus, Golgi, mitochondria) and to the influenza envelope, and the workflow is free in the group's Mosaic software. First author Valentin Maurer says it was "the first time the simulation pointed us to something in the data we had overlooked." It does not yet scale to a whole eukaryotic cell. The long-term goal, says Jan Kosinski, is "a time-resolved simulation of the infected cell." ([EMBL story via Phys.org](https://phys.org/news/2026-12-simulations-cellular-membranes-virtual-cell.html))

It's a useful counterpoint to the purely statistical models above. Here, prior physical knowledge does the work that more data would otherwise have to do, and the model points back at the images.

### Coming up: AgenticLS at NeurIPS (Dec 11)

On Friday, the workshop [**Agentic AI for Biological Discovery (AgenticLS)**](https://agenticls.github.io/) brings together agents, lab automation and biology. Speakers include Jure Leskovec (Stanford), Joy Jiao (OpenAI), Michelle Lee (Medra AI) on robotic closed-loop biology, Le Cong (Stanford) and Will Hua (Aureka). A panel on generalist versus specialist agents adds Eli Carrami (Isomorphic Labs) and Tommaso Biancalani (Lila Sciences). It is close to our [Agent-Lens](/project/agent-lens/) and [Autonomous Research Agents](/project/autonomous-research-agents/) work, and worth following for anyone in lab automation, including Hanzhao Zhang and Songtao Cheng.

### From the lab: BioEngine makes fine-tuning keepable

Last night's [BioEngine](https://github.com/aicell-lab/bioengine) merges closed gaps where fine-tuning *looked* successful but wasn't:

- **Building a shareable package from a fine-tuned micro-SAM model failed at every image size**, and only after training had finished, so the fine-tuned model couldn't be shared. The fix pins the bioimageio stack to working versions ([#532](https://github.com/aicell-lab/bioengine/pull/532)).
- **Browser annotation now uses the fine-tuned decoder** that matches the fine-tuned encoder, instead of silently mixing in the original one ([#513](https://github.com/aicell-lab/bioengine/pull/513)).
- **An unreadable image source is now refused by name**, instead of failing four layers down with an unrelated error ([#526](https://github.com/aicell-lab/bioengine/pull/526)).
- On the infrastructure side, packages now **never include `.git`, `.env` or bytecode**, because a published artifact version can't be changed afterwards ([#537](https://github.com/aicell-lab/bioengine/pull/537)). A loop where SLURM kept re-requesting a GPU nobody used has been broken ([#531](https://github.com/aicell-lab/bioengine/pull/531)), and two tests that could never fail can now catch the failure they were written for ([#544](https://github.com/aicell-lab/bioengine/pull/544)).

**Why it matters for the lab:** this week the lesson is to trust measurements more than scale. Carry measured effects over carefully, add physics where you have it, and let the model choose the next experiment. The infrastructure we build should make that loop cheap: BioEngine for models people can keep, and REEF and the self-driving microscope for the next measurement.

*Sources for this issue are linked inline above. X/Twitter monitoring was unavailable for this issue (API out of credits).*
