# Corpus subject taxonomy

**Version 1 · 2026-10-09 UTC · Category reference**

This is the Engineering Terminal reference for corpus subject categories and source discovery. It retains the existing 15-domain inventory and adds the 13 requested curriculum subject labels, using narrower categories and cross-references where subjects overlap. These are discovery categories, not a claim that every category already contains acquired, reviewed, or admitted sources.

The subject names were selected by the user. The organization, scope notes, and cross-mappings below are assistant-generated taxonomy documentation for those names. This document changes no operational mandate, source-admission permission, or engineering task scope.

## Existing discovery domains

1. Digital signal processing
2. Computational science and engineering
3. Data structures and algorithms
4. Data storage and retrieval
5. Systems security
6. Scientific computing
7. Scientific programming
8. Programming languages
9. Operating systems
10. Real-time operating systems
11. GraphRAG
12. Graph operating systems
13. Graph manifolds
14. Data compression
15. Invariants

Keep graph operating systems explicitly exploratory. Within graph manifolds, distinguish discrete graphs, manifold geometry, and manifold learning. An overlap or cross-reference does not assert equivalence between fields.

## Curriculum subject categories

| Subject | Taxonomy treatment | Relationship to the existing inventory | Classification boundary |
|---|---|---|---|
| Simulation | Cross-cutting subject category | Cross-reference Computational science and engineering and Scientific computing. | Numerical, discrete-event, agent-based, and physical-system simulation remain distinguishable methods. Simulation results are not measured observations. |
| Measurement and Representation | Subject category with Measurement and Representation subcategories | Cross-reference Digital signal processing, Scientific computing, GraphRAG, and relevant modelling sources. | Measurement covers quantities, units, calibration, uncertainty, sensing, and metrology; representation covers data, semantic, geometric, and visual models. Do not equate a representation with a physical measurement. |
| Physical Sciences | Broad subject category | Cross-reference Computational science and engineering, Scientific computing, and Invariants where a source actually supports them. | Use specific subcategories such as physics, chemistry, and materials science; avoid classifying every engineering source as physical-science evidence. |
| Computational Arts | Distinct subject category | Cross-reference Programming languages, Scientific programming, Algorithms, Signal Processing, and Simulation where relevant. | Creative coding, computational media, generative art, audio, and interactive systems; artistic methods or interpretations are not automatically scientific validation. |
| Signal Processing | Broader subject heading | Retain Digital signal processing as the existing narrower category, cross-linked from this heading. | Includes analog and digital signal processing. DSP is not a duplicate corpus. |
| Mechatronic Systems | Distinct interdisciplinary subject category | Cross-reference Computational science and engineering, Digital signal processing, Real-time operating systems, and Feedback Systems. | Integrates mechanical systems, electronics, sensing, actuation, embedded computation, and control. Individual component papers need not receive this tag unless integration is relevant. |
| Feedback Systems | Subject category | Cross-reference Computational science and engineering, Digital signal processing, Real-time operating systems, Invariants, and Mechatronic Systems. | Control, stability, estimation, dynamics, and feedback architectures. Preserve distinctions between engineering feedback and social/cultural uses of cybernetic concepts. |
| Cybernetic Anthropology | Distinct interdisciplinary subject category | Cross-reference Feedback Systems, Measurement and Representation, and relevant human-system studies. | Human, cultural, and sociotechnical investigations of cybernetics; do not collapse into control engineering or infer anthropological evidence from engineering analogies. |
| Neuroeconomics | Distinct interdisciplinary subject category | Cross-reference Mathematical Modelling, Simulation, and Algorithms when directly relevant. | Neuroscience, behaviour, decision-making, valuation, and economics. Not an alias for financial engineering or generic AI decision systems. |
| Mathematical Modelling | Cross-cutting methods category | Cross-reference Computational science and engineering, Scientific computing, Invariants, and the relevant portions of Graph manifolds. | Preserve assumptions, equations, abstractions, and model limits; distinguish model construction from numerical execution and empirical validation. Accept Mathematical Modeling as a spelling alias. |
| Algorithms | Narrower subject label / navigation alias | Resolve to the algorithms portion of Data structures and algorithms. | Preserve Data structures and algorithms as the existing category; use more specific algorithm subcategories without duplicating source records. |
| Databases | Explicit subcategory | Place under Data storage and retrieval; cross-reference Data Engineering and GraphRAG when justified. | Database models, querying, indexing, transactions, and storage engines. Retrieval or GraphRAG papers are not automatically database research. |
| Data Engineering | Cross-cutting subject category | Cross-reference Data storage and retrieval, Databases, Scientific programming, Systems security, and relevant computation pipelines. | Acquisition, ETL/ELT, data modelling, validation, lineage, orchestration, and batch/stream pipelines. Track pipeline design, data quality, and lineage separately from the data being processed. |

## Source identity and classification

- Retain existing domain labels, source identifiers, canonical source locations, and version distinctions.
- Associate multiple subject tags or cross-references with one canonical source record. A paper spanning categories remains one physical paper; category membership does not require a copy in each category.
- Use **Algorithms** for the algorithms portion of **Data structures and algorithms**, **Databases** as a subcategory of **Data storage and retrieval**, and **Digital signal processing** as the narrower digital category under **Signal Processing**. Broader and narrower labels are not interchangeable synonyms.
- Accept **Mathematical Modeling** as a spelling alias of **Mathematical Modelling**. A cross-reference between other categories expresses relevance, not equivalence.
- Classify from actual source subject matter and provenance. Filenames, project names, and analogies alone do not establish subject coverage or scientific evidence.
- Keep distinct source versions and duplicate-review records distinguishable. Apply category tags without creating duplicate source identities.
- A category may be empty or have unreviewed candidates. Keep coverage, source review, and admission status explicit at the source or catalog level; this taxonomy does not report source counts or coverage completeness.

## Scope and provenance

This reference records category scope and discovery relationships only. It does not acquire or transfer papers, reclassify existing collections in bulk, ingest sources, update retrieval indexes, create corpus releases, send material to model providers, or add agent authority. Existing source-admission and rights requirements remain in effect.

The 15 original domain names and the exploratory boundary for graph operating systems are retained from the [existing corpus-scope inventory at commit 1ae14febf66ed194bca46ab950de53cd1e9438b5](https://github.com/notationsystems/Notations-Engineering-Terminal/blob/1ae14febf66ed194bca46ab950de53cd1e9438b5/docs/GROKBOT-MANDATE.md#corpus-scope-15-domains). That historical document remains unchanged. The 13 curriculum subjects were added at the user's request on 2026-10-09 UTC for this private Engineering Terminal repository. No private library URLs or source-document contents are reproduced here.
