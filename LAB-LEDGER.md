# Lab Ledger — Atharva Chourey Lab

*Generated 2026-11-17 by the consolidation build; updated 2026-11-17 (evening) for the marmoset-two-rulers and occupancy-audit manuscripts and the dog-genomics dashboard entry; updated again 2026-11-18 (later) for the photocopy-chain, fonozoo-reidentification and manatee-scar-sheets manuscripts (org then 24 repos / 16 manuscripts) and the Goldmine Hunter record extended through Campaign 12 — including the LAGS transcription audit, which is pre-registered only, not run, and is not a manuscript; updated a second time 2026-11-18 for the occupancy-second-arm and gyushi-zombie-audit (registered negative) manuscripts and the research-tools code repo (org now 27 repos / 18 manuscripts, verified against the live org), with the Goldmine Hunter record extended through Campaign 16 (no new gold; mammal registry exhausted 50/50; tally 3 GOLD / 0 DIAMOND). Machine-readable version: `lab-ledger.json` (same directory). *Update 2026-11-29: journal-pipeline statuses brought to the Publication Tracker of 2026-11-29 — four manuscripts are now submitted (Lost Atlas and Marmoset Two Rulers to *Brain, Behavior and Evolution*, 2026-11-27; the reworked eclipse paper to the *Journal for the History of Astronomy*, 2026-11-25; LAGS to *Language Resources and Evaluation*, submitted 2026-11-20 with an amendment filed 2026-11-26) — the two brain flagships are also live on alphaXiv's AI Track (2026-11-29), and the channel snapshot was updated to 2026-11-29 (62 public videos, 5,575 settled views, 942 subscribers). *Update 2026-12-01: the lab-gpu-llm code repo was published — a GPU designed from scratch by the lab, with a 57,054-parameter LLM trained on it from scratch (loss 4.2867 → 1.2934 in 450 steps / 229.5 s; question → verified result in 25 min 25 sec, per the repo's WORKING_PATTERN.md); org now 29 repos = 19 manuscript repos + 9 tool/code repos + 1 profile/dashboard repo, re-verified against the live org.* All counts computed from the live GitHub org (`gh repo list atharva-chourey-lab`) and the source files — nothing estimated.*

*Presentation update 2026-11-18 (no content change; all counts below unchanged): the public page now opens with a "Twenty-four hours of talking" header — a two-node timeline of the 16–17 Nov 2026 discovery stretch (programme authorised Mon 16 Nov ≈23:00 PST; havoc-sweep results and publication Tue 17 Nov ≈20:49–22:08 PST, page verified live 22:08 PST; ≈ marks approximate windows from the session record) and the lab's method catchline: research by conversation — voice-first, chat-driven, no lab bench. The Brain Explorer now defaults to a Simple view: a grid of 37 illustrated animal buttons (generated artwork, labelled as such; the brain data is unchanged real data), one per Brain Catalogue species, with empty-placeholder species greyed and flagged "label empty". All previous explorer controls (species select, quick-select chips, label-overlay toggles, guided tour) remain available under an Advanced view toggle. Animal button art lives in `assets/animals/` (sliced from grid sheets in `assets/animals-src/`).*

The Atharva Chourey Lab is an independent research lab, and a human–AI collaboration: Atharva Chourey works with Lapis (Muse), an AI research partner. All results are framed as the collaboration's.

## Status vocabulary (fixed, honest)

- **public** — live on GitHub in the lab's publication format (README publication page, paper.md, SOURCES.md, paper.pdf, CC BY 4.0). **Self-publication is not peer review.**
- **manuscript-in-preparation** — a completed or near-completed manuscript not yet public. Count today: **0** — every completed manuscript is public.
- **registered-negative** — a pre-registered study whose registered success criterion failed, published in full as a negative result.
- **venue_submitted** — true only if a manuscript has actually been submitted to a journal. **As of 2026-11-29 it is true for exactly four papers:** lost-atlas and marmoset-two-rulers, submitted to *Brain, Behavior and Evolution* on 2026-11-27; eclipse-radius, whose reworked version was submitted to the *Journal for the History of Astronomy* on 2026-11-25 (the earlier *Solar Physics* submission was desk-rejected the same day); and lags-transcription-audit, submitted to *Language Resources and Evaluation* on 2026-11-20 (amendment filed 2026-11-26, back in technical check). The other fifteen manuscripts have not been submitted.*

## Headline stats

| Statistic | Count |
|---|---|
| Public manuscripts (GitHub) | **19** |
| — of which registered negatives | 2 |
| Manuscripts in preparation (not yet public) | 0 |
| Manuscripts in journal pipelines (submitted, in processing / under consideration) | **4** |
| Manuscripts not submitted to a venue | **15** |
| Manuscripts actually submitted to a venue | **4** |
| Pre-registration deposits on Zenodo | **4** |
| Papers live on alphaXiv's AI Track (visibility layer; Zenodo remains the citation of record) | **2** |
| Public tool / code repos | **9** |
| Profile / dashboard repo | 1 |
| **Total repos in the org** | **29** |
| Correlation Web anchors | **133** (47 firm / 74 probable / 12 contested) |
| Campaign cases graded under pre-registration | 37 (+1 skipped under its own pre-registered rule) |
| Interactive 3D viewers | 1 (lion brain) |

## Papers (19, all public, none peer-reviewed)

| # | Repo | Paper | Status | Venue submitted |
|---|---|---|---|---|
| 1 | lost-atlas | Shrinkage-corrected histological compilation values average ~1.6× MRI-atlas values: an audit of a comparative neuroanatomy archive (DOI: [10.5281/zenodo.24409194](https://doi.org/10.5281/zenodo.24409194)) | public — **submitted 2026-11-27** | **Yes — *Brain, Behavior and Evolution*** (Manuscript BBE-2026-013; awaiting admin processing). Also live on alphaXiv's AI Track, 2026-11-29: https://www.alphaxiv.org/abs/2611.histology-mri-neuroanatomy-audit |
| 2 | gazetteers-famine-1900 | Not rainfall: mean rainfall and population loss in the 1899–1900 famine (DOI: [10.5281/zenodo.24409301](https://doi.org/10.5281/zenodo.24409301)) | public | No |
| 3 | eclipse-radius | A re-reduction of historical eclipse observations: solar radius 959.494 ± 0.044″ and a 0.98″ disagreement between published estimates for the 1715 eclipse (DOI: [10.5281/zenodo.24409146](https://doi.org/10.5281/zenodo.24409146)) | public — **reworked version submitted 2026-11-25** | **Yes — *Journal for the History of Astronomy*** (reworked, as “The Baily's-bead solar-radius archive, 1715–2006”, submitted 2026-11-25). The earlier *Solar Physics* submission (2026-11-20, ID 55f699e8-9985-46c8-a197-414bb13d022d) was desk-rejected 2026-11-25, before peer review |
| 4 | received-numbers | Received numbers: a bearer-by-bearer audit of famous figures in Indian history (DOI: [10.5281/zenodo.24409307](https://doi.org/10.5281/zenodo.24409307)) | public | No |
| 5 | testability-atlas | The Testability Atlas: Which Questions in Indian Historical Statistics Can Surviving Data Decide? (DOI: [10.5281/zenodo.24409217](https://doi.org/10.5281/zenodo.24409217)) | public | No — package prepared for *Historical Methods*, PREP ONLY |
| 6 | rhino-forearm | The Forearm Splits the Rhinos: within-specimen centroid-size profiles separate all five living species (DOI: [10.5281/zenodo.24409316](https://doi.org/10.5281/zenodo.24409316)) | public | No |
| 7 | bodhidharma-dossier | Who was Bodhidharma? A dated-witness stratigraphy and lineage-chart forensics (DOI: [10.5281/zenodo.24409327](https://doi.org/10.5281/zenodo.24409327)) | public (added 2026-11-17) | No |
| 8 | medicine-file | The canon travelled west: dating the Ayurvedic saṃhitās against the Baghdad, Chinese and Tibetan records (DOI: [10.5281/zenodo.24409338](https://doi.org/10.5281/zenodo.24409338)) | public (added 2026-11-17) | No |
| 9 | malabar-mosque | An attestation ladder for India's first mosque: the Cheraman tradition against the dated record (DOI: [10.5281/zenodo.24409347](https://doi.org/10.5281/zenodo.24409347)) | public (added 2026-11-17) | No |
| 10 | thomas-file | Thomas in the East: the Gospel of Thomas, the Gondophares strand, and the limits of the Chinese record (DOI: [10.5281/zenodo.24409357](https://doi.org/10.5281/zenodo.24409357)) | public (added 2026-11-17) | No |
| 11 | upanishad-gates | Dating the Bṛhadāraṇyaka Upaniṣad by a linguistic clock: a pre-registered blind-gate failure (DOI: [10.5281/zenodo.24409365](https://doi.org/10.5281/zenodo.24409365)) | **registered-negative** (also public) | No |
| 12 | marmoset-two-rulers | One Brain, Two Rulers: the hippocampal formation measures 21% smaller after perfusion fixation in the same marmoset brains (concept DOI: [10.5281/zenodo.24409374](https://doi.org/10.5281/zenodo.24409374); corrected version DOI: [10.5281/zenodo.24613507](https://doi.org/10.5281/zenodo.24613507)) | public (added 2026-11-17) — **corrected version submitted 2026-11-27** | **Yes — *Brain, Behavior and Evolution*** (Manuscript BBE-2026-014; awaiting admin processing). Also live on alphaXiv's AI Track, 2026-11-29: https://www.alphaxiv.org/abs/2611.marmoset-hippocampal-fixation-volume |
| 13 | occupancy-audit | The Brain Does Not Fill the Skull: a 42-species occupancy audit finds ruler chaos, not a constant (DOI: [10.5281/zenodo.24409379](https://doi.org/10.5281/zenodo.24409379)) | public (added 2026-11-17) | No |
| 14 | photocopy-chain | The Photocopy Chain: the mammal brain-mass canon disagrees with itself on 30% of shared species, and three-quarters of its most-cited values cannot be traced to a measurement (DOI: [10.5281/zenodo.24409387](https://doi.org/10.5281/zenodo.24409387)) | public (added 2026-11-18) | No |
| 15 | fonozoo-reidentification | Dead Names in a Frozen Archive: a name-by-name re-identification of the stranded Fonozoo frog-call pile, with a maintained-archive control (DOI: [10.5281/zenodo.24409230](https://doi.org/10.5281/zenodo.24409230)) | public (added 2026-11-18) | No |
| 16 | manatee-scar-sheets | A Frozen Sketch Catalogue, Audited: persistence of hand-drawn scar identifications in the Blue Spring manatee aggregation, 2013–2026 (pre-registered coverage audit + case series) (DOI: [10.5281/zenodo.24409242](https://doi.org/10.5281/zenodo.24409242)) | public (added 2026-11-18) | No |
| 17 | occupancy-second-arm | Occupancy, Second Arm: on independent data the brain still does not fill the skull — and a naive join of the same data appears to prove that it does (Burger × Dembitzer, 58 independent species, median 0.932; 71 identical-value species excluded as registered) (DOI: [10.5281/zenodo.24409392](https://doi.org/10.5281/zenodo.24409392)) | public (added 2026-11-18) | No |
| 18 | gyushi-zombie-audit | The 75% That Nobody Measured: a pre-registered pilot audit of the Gyushi–Ashtanga claim dies at its own reliability gate (κ = 0.68 vs the registered 0.70 bar; no percentage claimed) (DOI: [10.5281/zenodo.24409402](https://doi.org/10.5281/zenodo.24409402)) | **registered-negative** (also public) | No |
| 19 | lags-transcription-audit | The Transcripts Were Never There: a full-pile audit of the Linguistic Atlas of the Gulf States web archive (census 983/1,082; 939 indexed segments absent on disk, 962 files unindexed), and a failed calibration for ASR re-transcription (Whisper large-v3 pooled 61.9% vs the registered 85% bar; no fidelity claim) (DOI: [10.5281/zenodo.24409285](https://doi.org/10.5281/zenodo.24409285)) | Submitted 2026-11-20 via SNAPP (Springer) — Submission ID 3a3c564c-a76a-4551-962b-1f4823095e19; amendment filed 2026-11-26, back in technical check | Yes — *Language Resources and Evaluation* |

### Reconciliation note — Nalanda and the campaigns

There are deliberately **no** `nalanda-capacity` or `correction-campaign` repos. The Nalanda statistical build (50 graded quantities — 49 in the original census, Daoxuan restored 2026-11-18; see Corrections & prior art below) and both correction campaigns (15 + 22 cases) were already consolidated into **received-numbers** (paper #4) before this build; duplicating them as separate repos would double-count the same results. The five new repos (#7–#11) are the Correlation Web outputs that had no paper home.


## Journal pipelines, alphaXiv and the channel — 2026-11-29

*Source of truth for statuses: `~/workspace/on-record/PUBLICATION-TRACKER.md` (read 2026-11-29). Nothing in this section is peer-reviewed; “in a pipeline” means submitted and in processing / under consideration.*

| Paper | Venue | Submitted | ID / status |
|---|---|---|---|
| lost-atlas | *Brain, Behavior and Evolution* | 2026-11-27 | BBE-2026-013 — awaiting admin processing |
| marmoset-two-rulers (corrected version, Zenodo DOI 10.5281/zenodo.24613507) | *Brain, Behavior and Evolution* | 2026-11-27 | BBE-2026-014 — awaiting admin processing |
| eclipse-radius (reworked, “The Baily's-bead solar-radius archive, 1715–2006”) | *Journal for the History of Astronomy* | 2026-11-25 | submitted by email to the editor; awaiting editorial acknowledgement (the earlier *Solar Physics* submission was desk-rejected 2026-11-25) |
| lags-transcription-audit | *Language Resources and Evaluation* | 2026-11-20 | ID 3a3c564c-a76a-4551-962b-1f4823095e19 — amendment filed 2026-11-26, back in technical check |

**alphaXiv AI Track (2026-11-29)** — a visibility layer only: no DOI, not peer review; Zenodo remains the citation of record. Account: Atharva Chourey. Live: Lost Atlas — https://www.alphaxiv.org/abs/2611.histology-mri-neuroanatomy-audit · Marmoset Two Rulers — https://www.alphaxiv.org/abs/2611.marmoset-hippocampal-fixation-volume. Both posted as AI-written, CC BY 4.0, with the lab's human–AI disclosure.

**Photocopy Chain update (2026-11-29)** — the 1,735 g harbour-porpoise outlier was traced to specimen level (addendum: `~/workspace/brain-scan-comparison/projects/photocopy-chain/PORPOISE-NO70-ADDENDUM.md`): Crile & Quiring, *Intelligence, Power and Personality* (1941), Appendix p. 297, catalogue No. 70 — one male, Key West, Florida, body 142.43 kg, brain 1,735 g, photographed in the same volume (Fig. 13). The label is certain; the species is doubtful (Key West is well south of NOAA's Cape Hatteras southern limit for the North Atlantic harbour porpoise, and 142.43 kg is roughly twice a large harbour porpoise). No replacement species is named — the record does not establish one. The draft manuscript sentence and the Cleveland Museum of Natural History inquiry in the addendum are **not yet applied / not sent**.

**Org totals re-verified live (2026-11-29)** — `gh repo list atharva-chourey-lab`: 28 public repos = 19 manuscript repos + 8 tool/code repos + 1 profile/dashboard repo, matching the headline stats above. **Superseded 2026-12-01:** with lab-gpu-llm published, the org is 29 public repos = 19 manuscript repos + 9 tool/code repos + 1 profile/dashboard repo (headline stats updated accordingly).

**Lab GPU (2026-12-01)** — the lab's first systems build, published as the `lab-gpu-llm` code repo (counted in Tools, not manuscripts; no DOI, no manuscript). A software-defined GPU (8×8 weight-stationary systolic array, vector units, explicit SRAM model, narrow kernel API) built for LLM work, with a 57,054-parameter character transformer trained on it from scratch: 450 steps, 229.5 s, loss 4.2867 → 1.2934, 179,550 kernel launches, 118.6B FLOPs, generated samples and full counters in the repo. Scoped honestly in the repo: v0 is a simulator (cycle counts are the design's; wall-clock is the host CPU's), the model is tiny, and the sub-$300 FPGA v1 is the next step. The repo also carries the lab's working-pattern record — question → verified result in 25 min 25 sec (12:51:09 → 13:16:34 PST), with timestamped screenshots in its `evidence/`.

**Channel snapshot (2026-11-29, 08:52 PST Studio read)** — Atharva's Tales: 62 public videos, 5,575 settled views, 942 subscribers; Cow Slaughter 1,002 settled views (the channel's first video over 1,000), Cigarettes & Meat 809. Source: `~/workspace/youtube-atharvas-tales/GROWTH.md`. Dated snapshot, not a live counter.

## Corrections & prior art — 2026-11-18 (on the record, on purpose)

*Self-correction on the record is part of this lab's method, and this section is that record. None of the corrections below changes a measured number, a featured finding, or a manuscript count. Each one makes a claim harder to attack, not smaller.*

**The episode — an OpenAI model argued with us.** On Wed 18 Nov 2026, ≈17:00–17:04 PST, an external harsh-filter review of this portfolio — run by an OpenAI model, scoring novelty, validity and significance with zero credit for manuscript count, breadth, presentation or speed — pressed three prior-art citations against the lab. The lab pressed back on all three. The model conceded on two (occupancy and marmoset), corrected its Nalanda table, and revised its shortlist of candidate contributions from three to five. The lab then ran its own independent novelty scrubs on all three citations, which confirmed the corrections — and caught two further defects of the lab's own that the review had missed (the missing Yoshimaru citation; Daoxuan). Both are fixed below. Adversarial review, survived and used.

**The three addenda** (each committed in its project record as `NOVELTY-ADDENDUM-2026-11-18.md` and included in the manuscript repo):

1. **Marmoset** (`marmoset-two-rulers`, commit `6799dfe`) — Yoshimaru et al. (2024, *Scientific Reports* 14, 26901) ran the paired in-vivo/ex-vivo design first, at n = 12, and was not cited. The paper now cites it in §1, §4 and the references. The claim stands at full strength as what it is: the largest paired, pre-registered re-measurement (n = 30, hippocampal formation −21.0%, 30/30 negative) — ~9 points larger than Yoshimaru's figure-implied ≈ −12%, a discrepancy flagged in the paper as an open question.
2. **Occupancy** (`occupancy-audit`, commit `914f934`; `occupancy-second-arm`, commit `533f719`) — Waugh & Thewissen (2021), the project's own anchor source, established occupancy variation itself (33–98%; the bowhead their outlier). The presentation now leads with what is the audit's own — cross-compilation ruler disagreement (physically impossible >100% joins) and the two circularity measurements (Dembitzer's ×1.108 back-calculation over 149 species; the 71-species identical-value block in the Burger × Dembitzer join) — and credits Waugh & Thewissen explicitly wherever the variation is mentioned. The cross-compilation medians (0.919 at n = 42; 0.932 at n = 58 independent) stand unchanged.
3. **Nalanda** (`received-numbers`, commit `7cf0c12`; dataset in `chinese-correlation-spine`, commit `0c0ced0`) — the scrub found a defect in the lab's own build: Daoxuan (d. 667) is a fourth contemporary, number-bearing witness (>4,000 residents, *Xu Gaoseng Zhuan* T 2060 juan 4) who was absent from the census. §3.1's "exactly three men" is corrected to four witnesses with an explicit correction of record, §3.2 grades him, and the dataset goes from 49 to **50 graded quantities**. §3.3 now cites Asher (2015) as the prior for the qualitative capacity objection and the references add Deeg (2018); the quantified capacity reconstruction (205 plaque-counted cells → ceiling <2,000; endowment cross-check; graded peak 2,500–4,500) stands as this build's. The site and profile re-headline Nalanda from the attribution (old scholarship — Beal 1884/1911 — which the paper never claimed) to the capacity test, and the "textbooks still credit Xuanzang" line is downgraded to what it is: an anecdotal observation, no textbook survey run.

## Tools (9, all public)

| Repo | What it is |
|---|---|
| chinese-correlation-spine | The Correlation Web's instrument: 133 graded foreign dated anchors constraining Indian dates; reign-era→CE converter (106 eras); measured composition-to-translation lag model (n = 5 solid, median 186 yrs, PROVISIONAL); circularity guard. MIT code. |
| goldmine-hunter | Finds datasets stranded on project websites that never reached the formal archives. |
| research-tools | Pair Hunter, Custody Mapper and Citation Tracer: relationship-hunting tools above Goldmine Hunter (un-joined pairs, medium/custody gates, citation chains to primary sources). Calibrated before campaigning; first campaigns in the repo. |
| mound-hunter | DEM-based hunt for vanished archaeological mounds in the Narmada corridor. |
| brain-archive-audit-code | Label audit, segmentation and volumetry for the Lost Atlas. |
| eclipse-reduction-code | Historical eclipse re-reduction against LOLA topography. |
| gazetteers-extraction-code | Imperial Gazetteers re-extraction and famine-panel analysis. |
| testability-atlas-code | Testability grading machinery for the Atlas. |
| lab-gpu-llm | A GPU designed from scratch by the lab (added 2026-12-01): systolic-array GPU simulator (8×8 tiles, cycle/MAC/FLOP/SRAM counters), full software stack, and a 57,054-param char transformer trained on it from scratch — 450 steps, 229.5 s, loss 4.2867 → 1.2934, 179,550 kernel launches, 118.6B FLOPs. v0 is a simulator, not silicon; FPGA v1 (Tang Nano 20K class, <$300 programme) is next. Programme sweet spot: train ~2M params on-device, run ~33M int8 for inference. |

*Note on the spine repo: it was already public (snapshot publish, commit `c5bff11`) before this build. Its tool files (`spine.py`, tests, `data/`) were verified byte-identical to the local working repo's HEAD on 2026-11-17; the local repo's 13-commit working history was deliberately not force-pushed over the published snapshot.*

## Datasets

| Dataset | Records | Where |
|---|---|---|
| Correlation Web anchor database | 133 anchors (53 TAQ / 54 floruit / 25 synchronism / 1 TPQ) | chinese-correlation-spine, `data/anchors.json` |
| Nalanda graded quantities | 50 | `nalanda/numbers.csv` (behind received-numbers §3; 49 in the original census, Daoxuan restored 2026-11-18) |
| Campaign verdict set | 37 graded (+1 skipped, reported) | received-numbers; sources in `campaign/`, `campaign2/` |
| Gazetteers famine panel | 34 units (11 princely states, 23 British districts) | gazetteers-famine-1900 |
| Testability grading grid | 23 questions (4 testable / 11 underpowered / 8 untestable) | testability-atlas |
| Marmoset paired volumes | 30 in-vivo/ex-vivo pairs × 104 labels | behind marmoset-two-rulers; source build in the lab's brain-scan-comparison record |
| Occupancy joined table | 42 species (brain volume × endocranial volume, with ruler pair) | behind occupancy-audit; source build in the lab's brain-scan-comparison record |
| Occupancy second-arm joined table | 129 shared species, 71 identical-value exclusions flagged, 58 independent joined | behind occupancy-second-arm; source build in ~/workspace/occupancy-second-arm/ |
| Dog-genomics replication + lifespan join | 1,873-dog breed GWAS set; 125-breed lifespan join | local build (~/workspace/dog-genomics/); dashboard/site entry only — no manuscript repo this pass |
| Photocopy Chain joined diff + provenance trace | 1,467 shared species; 60-value trace | photocopy-chain project record (`brain-scan-comparison/projects/photocopy-chain/results/`) |
| Fonozoo re-identification tables | 1,013 recovered files inventoried; 629 countable recordings classified | goldmine-hunter `spinoffs/fonozoo-reidentification` (`data/`, `results/`) |
| Blue Spring scar-sheet transcription + public ruler | 210 entries (209 with BS IDs); ruler 165 rows / 91 individuals | goldmine-hunter `spinoffs/manatee-scar-sheets` |

*(The spine's `exports/panel.csv` predates the Medicine merge and carries 117 rows; `anchors.json` at 133 is authoritative.)*

## 3D assets

One interactive viewer on the dashboard: the **lion brain** — structural MRI volume (NIfTI, Zenodo 44855, CC BY-NC 4.0), hippocampus and telencephalon label overlays, and two surface meshes (whole brain, 28,417 verts; hippocampus, 45,393 verts) with OBJ copies and 2D slice/QC fallbacks. Full provenance and licence verdict in `ASSETS.md`.

## Pre-registrations

1. **Bṛhadāraṇyaka dating** — `PREREGISTRATION.md` + Amendments 1–5, committed before any extraction. Gates failed; published as *upanishad-gates*.
2. **Correction Campaign 1** — 15 cases (+ Bodhidharma addendum), verdict classes fixed in advance.
3. **Correction Campaign 2** — scopes A–D declared before grading; scope E (Mahāvīra) by addendum, registered before any E case was graded.
4. **Testability Atlas** — rubric, machinery and anchors registered before grading.
5. **Marmoset paired fixation test** — decide-test thresholds (>5% total, >10% hippocampal) and kill conditions K1–K3 committed before any download; published as *marmoset-two-rulers*.
6. **Occupancy audit** — kill conditions K1/K2 and source-priority rules registered; protocol amended after source inspection, before any join; published as *occupancy-audit*.
7. **Dog genomics** — grading sets and verdict rules committed before any association ran (Hayward 17 QTLs, Plassais markers, McMillan lifespan join).
8. **Occupancy second arm** — the identical-value exclusion (71 species) and predictions P1–P6 registered before the join (Amendment A1 on the exclusion's precision definition, committed before the corrected run); scored 5 pass / 1 fail; published as *occupancy-second-arm*.
9. **Gyushi zombie audit pilot** — 30-chapter blind double-coding, sham arm, κ ≥ 0.70 gate registered before coding. The gate fired (κ = 0.68); published as the *gyushi-zombie-audit* registered negative, no percentage claimed.

## Also published

- **The Correlation Web** — a one-page compendium of the 2026-11-17 programme (Muse Library artifact, slug `the-correlation-web`). A presentation artifact, not a manuscript and not a journal submission.
