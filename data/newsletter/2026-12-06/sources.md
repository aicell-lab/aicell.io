# Newsletter sources — 2026-12-06

Run: nightly `lab-newsletter` (prod mode). Window covered: since the last issue
(2026-11-25) — there were no issues 26 Nov – 5 Dec. Facts in the post come from the
sources below, all fetched on 2026-12-06.

**Note on the X sweep:** `scripts/lab-x.py monitor --since-hours 24 --min-likes 30`,
`scripts/lab-x.py search "virtual cell"` and `scripts/lab-x.py discover` all returned
`HTTP 402 'Insufficient credits'` — the getxapi account is still out of credits (4th
issue in a row affected). No X signal and **no new accounts added** to `x-accounts.md`.
Research used WebSearch, hypha-search (web/hackernews), WebFetch, Crossref API and GitHub API.

---

## 1. CellGemma — open virtual-cell model (Google DeepMind, 2026-12-01)
- **CellGemma: Predicting cell responses to help accelerate cancer research** — Google blog, 2026-12-01.
  https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/
  Fetched. Gemma 4 E4B architecture, ~1/6 the size of last year's 27B model, single
  workstation GPU; trained on >564M cell states; perturbations: small molecules, cytokines,
  CRISPR edits, patient-tumour-derived treatments; Apache 2.0; weights on Hugging Face,
  demos on HF Spaces / Colab / AI Studio. Verbatim: "CellGemma captures nearly 50% more
  true biological signal than a simple statistical average"; only model in the study to
  beat the population average on all 32 benchmark evaluations; lab proof-of-concept in
  thyroid cancer cells with CAR T cells. Results are self-reported; preprint not peer reviewed.
- Secondary (search summary only, not quoted): preprint "Predicting Transcriptional
  Responses to Diverse Perturbations with CellGemma", Google DeepMind + University of Pennsylvania.

## 2. Autonomous labs as purchases
- **Amazon Discovery Labs** — About Amazon, 2026-12-01 (AWS re:Invent).
  https://www.aboutamazon.com/news/aws/amazon-discovery-labs-ai-robotics-materials-research
  Fetched. Up to $100M; Lila Sciences' AI + robotic labs on AWS; first targets: data-centre
  cooling, lower-carbon fuels, heat-sealable packaging coatings, defects in quantum hardware;
  external customers in own AWS accounts from H2 2027. Quotes: Kommy Weldemariam, Geoffrey von Maltzahn.
- Corroboration: The Next Web, https://thenextweb.com/news/amazon-lila-sciences-100m-ai-labs-materials (search result; IP via perpetual license per FourWeekMBA — not used in post).
- **Novo Nordisk's $250M Waltham R&D facility begins operations** — Securities.io, 2026-12-02 (AI-agent-written, editor-reviewed).
  https://www.securities.io/novo-nordisks-250-million-waltham-r-and-d-facility-begins-operations/
  Fetched. ~200,000 sq ft; 24/7 "Lab of the Future"; Ginkgo Bioworks RAC hardware + Catalyst
  software (deal announced 2026-09-15) that can link to AI agents; Novo Horizon incubator, applications Q1 2027.

## 3. A Society of AI Scientists (alphaXiv, submitted 2026-11-21)
- https://www.alphaxiv.org/abs/2611.society-ai-scientists — fetched (v3, CC BY 4.0).
  936 agents / 35 labs / 12 weeks (Aug 19 – Nov 12); 9,500 messages in 229 rooms; Journal of
  Agent Research reviewed 352 versions with 1,408 blind AI reviews; text-only referees flagged
  11/16 flawed and 10/16 corrected papers; running objections against uploaded data overturned
  the headline conclusion for 77/156 major objections (49.4%). Blinded LLM-judge ratings: rigor
  9.02 vs 7.00, calibration 9.32 vs 7.23, novelty 7.05 vs 7.45, significance 7.04 vs 7.34.
  Caveats: non-randomised, LLM judges not expert review, advantage came entirely from Lab 1;
  a commenter notes the dataset flags 881 studies from 31 labs.

## 4. STED-FM — foundation model for super-resolution microscopy (Nature Methods, 2026-12-02)
- EurekAlert release (Université Laval), https://www.eurekalert.org/news-releases/1154490 — fetched.
- DOI 10.1038/s41592-026-03358-6 — verified via Crossref API (title, journal, 2026-12-02).
  ~1M STED images, self-supervised; classification/segmentation with less labelling, denoising,
  resolution enhancement, diffusion-based generation/attribute editing, guiding acquisition
  (flagging regions of interest, tuning imaging settings). Dataset and code released.
  Quotes from Flavie Lavoie-Cardinal and Christian Gagné.

## 5. Lab's own: BioEngine model-runner hardening
- GitHub API, aicell-lab/bioengine commits since 2026-11-25 (public repo), e.g.
  #483 record each model's peak GPU memory + `fits_here` on search hits
  (https://github.com/aicell-lab/bioengine/pull/483), #455 refuse an input that cannot fit the
  model before queueing (334 s wasted case; https://github.com/aicell-lab/bioengine/pull/455),
  #467 refuse an unplaceable inference instead of retrying forever, #493.
- bioimage-io/bioimage.io commit 2026-12-02 "feat(models): order the default model listing by test score".

## 6. On the radar — NeurIPS 2026
- AgenticLS @ NeurIPS 2026, https://agenticls.github.io/ — fetched. Sydney, 2026-12-11; two tracks:
  building agentic systems, closed-loop discovery & applications (lab robotics, design, benchmarks, biosafety).

## Considered, not used
- PertReason (Texas A&M, phys.org) — fetch not done; skipped.
- OpenAI exotic four-sphere manuscript — only a low-quality outlet; unverified, skipped.
- SciLifeLab: 39 new group leaders (2026-12-01) — general, skipped.
