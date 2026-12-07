---
title: "Lab Newsletter — December 7, 2026: Audit the Agent, Not the Abstract"
summary: "Today in AI for life science: Jeff Dean's Discovery Loop raises $1.2B to automate the research loop, Stanford's DiscoveryAgent pairs AI scientists with audit agents, Google brings verifiable science agents to NeurIPS, Ai2 opens a 4B deep-research agent, and BioEngine learns that 'skipped' is not 'passed'."
date: '2026-12-07T05:08:15Z'
lastmod: '2026-12-07T05:08:15Z'
draft: false
featured: false

image:
  caption: "Reading the agent's notebook with a magnifying glass: this week, the evidence trail became a design feature"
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

Yesterday's issue was about pieces of the AI-for-science stack becoming things you can download or buy. Today's thread is the question that comes right after: once agents run the research, **how do you check what they did?** This week, money, papers and conference demos all gave the same answer: build the evidence trail into the system from the start. A note on method: our X sweep is still down (the API account is out of credits), so this issue was built from first-party pages, preprints and GitHub only.

### Discovery Loop: $1.2 billion to automate the research loop

On December 2, former Google chief scientist **Jeff Dean** announced that his new company, [**Discovery Loop**](https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/), had raised a **$1.2 billion seed round** co-led by Radical Ventures and Khosla Ventures, with Lightspeed, Kleiner Perkins, Doerr Capital, Alphabet and more than 200 angels. The co-founders are Sanjay Ghemawat, Quoc Le and Oriol Vinyals. The company is a public benefit corporation with 43 people. It built its own version control, distributed file system and cluster scheduler, so that agents can "automatically improve our systems based on the resulting observations." Dean claims the team is "at least 10x as productive per person as what we have seen elsewhere". TechCrunch notes that this is unverified and that no product details were disclosed.

**Strategy radar.** One of the largest seed rounds on record is now a bet that *the experimental loop itself*, not any single model, is the thing to automate. Notice how much of that seed goes to plumbing: versioning, file systems, scheduling. That matches what we keep learning with [Hypha](/project/hypha/) and [BioEngine](/project/bioengine/): an autonomous loop is only as good as the infrastructure that records what it ran.

### DiscoveryAgent: AI scientists with auditors attached

[**DiscoveryAgent**](https://arxiv.org/abs/2611.21950) (arXiv, November 16; Owen Queen, Emma Dann, Jonathan Pritchard, Risa Wechsler, James Zou and colleagues at Stanford and partner institutions) runs autonomous research in rounds. Between rounds, a scientist selects, refines or replaces the hypotheses. Separate **audit agents** sit outside the research stream and question its checkpointed records, code and logs to trace claims and reproduce analyses. The headline oversight result: **scientists working with audit agents found 14x more valid errors than scientists reviewing manually**, and the audit agents alone caught errors more often than earlier AI-scientist agents. With scientist steering, the system also built a protein variant-effect predictor that **only one of 106 ProteinGym baselines beat**, and one case study turned up candidate CD4+ T-cell "relay genes" enriched for autoimmune-disease associations.

This continues yesterday's *Society of AI Scientists* lesson, now as architecture: if every round is checkpointed, auditing becomes a cheap, repeatable job for an agent instead of a heroic one for a reviewer. It is the design we want for [Autonomous Research Agents](/project/autonomous-research-agents/) and for experiment logs on [REEF](/project/reef-imaging-farm/).

### Google at NeurIPS: science agents that cite their evidence

NeurIPS is under way in Sydney, and Google's [booth schedule](https://research.google/conferences-and-events/google-at-neurips-2026-sydney/) reads like a science-agent roadmap:

- **Today (Dec 7):** [*Antigravity for Science*](https://antigravity.google/use-cases/science/), an agentic workbench whose Science plugin connects agents to more than 30 life-science databases (UniProt, PubChem, ChEMBL, the AlphaFold Database, AlphaGenome). The skills are open source on [GitHub](https://github.com/google-deepmind/science-skills) (Apache 2.0), and Google is offering 10,000 scientists free top-tier access through an application form.
- **Dec 8:** an *AutoResearch* demo of systems that take a research question "through experiments to a new paper with a verified codebase," with "every claim traced to its evidence". It builds on Google's [**Science One / Chain-of-Evidence**](https://research.google/blog/science-one-framework-a-verifiable-autonomous-research-framework-via-chain-of-evidence/) framework from July. In that work, baseline AI-scientist systems "hallucinate up to 21% of their references", while Science One reported zero phantom references and scores that could be re-run and checked. Google calls it an experimental prototype, not a released tool.
- **Dec 9:** a talk on [CellGemma](/post/newsletter-2026-12-06/), the open virtual-cell model we covered yesterday.
- **Dec 12:** the workshop [*AI for Science: Verification in the Age of AI Scientists*](https://ai4sciencecommunity.github.io/neurips26.html), on the same theme.

Also at NeurIPS, Texas A&M's [**PertReason**](https://phys.org/news/2026-11-ai-virtual-cell-technology-reveal.html) is a virtual-cell model trained to reason through biological pathways when it predicts responses to genetic and drug perturbations. Its companion benchmark, PertReasonQA, scores *how* a model reached its answer, so it can catch the right answer given for the wrong reason. The press release reports no performance numbers, so we'll wait for the paper.

### DR Tulu 2: an open deep-research agent trained without the live web

On December 1, Ai2 released [**DR Tulu 2**](https://allenai.org/blog/dr-tulu2), a **4B-parameter** agent that searches, reads and writes cited reports. It was trained purely with reinforcement learning in simulated search environments built by its new DR-Anything framework. Weights ([Hugging Face](https://huggingface.co/allenai/DR-Tulu2-4B)) and code ([GitHub](https://github.com/allenai/dr-tulu2)) are Apache 2.0. Ai2 reports state-of-the-art results among open deep-research agents on **9 of 10 benchmarks**, within 0.9 points of a model with nearly 100x the parameters, and **no sim-to-real gap** when moved onto the live web. Simulation cut search costs per training run from **$4,548 to $17.52**, and as few as 100 questions were enough to adapt it to a new domain.

A small, open, cheaply adaptable literature agent is exactly the kind of component a lab can host itself, for example a domain-tuned reader for the [Research Navigator](/project/eubio-navigator/) or a citation-checker running next to our own agents, with no paid search API in the training loop.

### From the lab: BioEngine learns that "skipped" is not "passed"

A busy night on [BioEngine](https://github.com/aicell-lab/bioengine), with the same theme at small scale. A new package-testing script ([#497](https://github.com/aicell-lab/bioengine/pull/497)) closes a quiet loophole. A model whose inference check was *skipped* still reported `status: passed` and could clear the model-runner's runnability bar on that alone. That applied to every micro-SAM model in the zoo, so a gate reading `status` alone could approve a package nobody had ever run. The script now requires both. Elsewhere, the annotation broker can import images made of remote PNG, JPEG or TIFF files (such as a five-channel Cell Painting field) **without copying them**, and it refuses with a reason when a server or file can't work ([#500](https://github.com/aicell-lab/bioengine/pull/500)). Two fine-tuning fixes landed ([#499](https://github.com/aicell-lab/bioengine/pull/499)): Cellpose fine-tunes at the default 5 epochs never actually reached their configured learning rate, and micro-SAM training could fail on crops that contained no object. Both are now fixed. Finally, a site can now **serve models while refusing to train them** ([#496](https://github.com/aicell-lab/bioengine/pull/496)). Each of these changes swaps a quiet green light for an honest answer, which is what agents calling the [BioImage Model Zoo](/project/bioimage-model-zoo/) need.

**Why it matters for the lab:** the field is converging on a simple rule: an agent's claim is only as good as the record behind it. Discovery Loop is funding the loop, DiscoveryAgent and Science One are building in the auditor, and our own job is to make the infrastructure (Hypha, BioEngine, REEF) keep that record by default.

*Sources for this issue are linked inline above. X/Twitter monitoring was unavailable for this issue (API out of credits).*
