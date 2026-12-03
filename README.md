# GAI-MUA Math: A Topos-Native Engine for Recursive Mathematical Discovery

<p align="center"><img src="assets/banner.png" alt="GAI-MUA Math: A Topos-Native Engine"></p>

<p align="center">
<a href="https://doi.org/10.5281/zenodo.24745118"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745118.svg" alt="DOI"></a>
<a href="https://hexagonmath.org/2612.00326"><img src="https://img.shields.io/badge/Hexagon-2612.00326-1f6feb" alt="Hexagon 2612.00326"></a>
<a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID 0009-0000-8718-222X"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/licence-CC--BY--4.0-lightgrey" alt="CC BY 4.0"></a>
<a href="https://github.com/gai-mua/gai-mua-math-paper/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/release-v1.0.0-brightgreen" alt="Release"></a>
<img src="https://img.shields.io/badge/pages-99-0b7285" alt="99 pages">
<img src="https://img.shields.io/badge/version-1.0.0-536372" alt="Version 1.0.0">
<a href="https://doi.org/10.5281/zenodo.24745089"><img src="https://img.shields.io/badge/engine-1.0.0-6b4fbb" alt="Engine"></a>
<a href="https://doi.org/10.5281/zenodo.24745109"><img src="https://img.shields.io/badge/specification-1.0.0-0b7285" alt="Specification"></a>
<a href="https://grothendiecklab.com/gai-mua/"><img src="https://img.shields.io/badge/website-demo-informational" alt="Website"></a>
</p>

Version 1.0.0 · December 2026 · Vincent Liu (WiseMotif.ai)

The paper of the GAI-MUA Math 1.0 engine, *GAI-MUA Math: A Topos-Native Engine for Recursive Mathematical
Discovery. Kernel-Gated Experts and a Self-Reflective Meta-Layer*: the engineering realisation of the
Grothendieckian Machine, a paper of the Grothendieckian Programme.

## The architecture the paper establishes

The paper is written from the architecture outward, and every claim it makes is tied to a record. Its object is a
system that treats mathematical structure discovery as a checked workflow rather than a prompt: typed mathematical
worlds; a topos-native kernel in nine layers, L0 to L8 — context site, cellular sheaf with attention as transport,
nucleus activation and descent, the obstruction head, the internal logic head, holonomy and change of base; proof
experts routed as open sub-topoi of competence regions and admitted only when their regions cover every goal; and a
meta-layer in three tiers, M1 to M3, that reads the engine's own failures as obstructions, ranks what to try next and
generates code confined to an atom language.

From that architecture the paper derives its two claims. The first is methodological: the rising-sea loop turns a
certified obstruction into a conjecture, a proof, a reusable method, a language and a new mathematical world, so that
failure is the input of discovery rather than its end. The second is evidential: the theorems the engine produces are
formally verified in Lean 4, the kernel decides and the models propose, and the engineering chapter traces every
requirement of the specification to the code, the tests and the receipts that discharge it. Evaluation reports what
the engine did on its own research frontier; the boundaries state what it does not claim.

## The six parts

| Part | What it does |
|---|---|
| I | the programme and the Machine: the hierarchy the system belongs to, and the twelve theses it follows |
| II | the constitution and the substrate: what no part of the engine may do, and what it computes with |
| III | the reasoning engine: the nine-layer kernel and the routing of proof experts |
| IV | discovery, method and self-evolution: the rising-sea loop, the calculus of proved methods, the meta-layer |
| V | engineering: formal verification, the records, and the reproduction of every number |
| VI | evaluation and boundaries: the campaign on Grothendieck's standard conjectures, and the limits of the claim |

## Reproducing what the paper reports

Every number of the release is produced by a command in the engine repository, and every input is pinned. The engine
repository carries the drivers — `reproduce/recorded_run.py`, `reproduce/ablation.py`, `reproduce/results.py` — and
`bash tools/sw_check.sh` runs the tests, the Lean build and axiom audit, the shared vectors and the traceability
matrix. `docs/paper/lean-anchors.md` lists every Lean anchor of this paper with its module and its axiom closure;
`docs/paper/smoke-proof.lean` is the run proof printed in the paper. The PDF deposited here and the PDF attached to
the Release are byte for byte the same file.

## Scope and boundaries

The paper reports the engine and the mathematics it produced. It does not claim that the engine replaces proof: every
conclusion it reports has been checked by the Lean 4 kernel, and the models are proposers only. It does not claim that
the system trains models; version 1.0.0 trains none. The paper has not been refereed.

## Authorship and the use of AI

WiseMotif.ai is an AI-native company, and the work reported here was carried out throughout with AI assistance,
including the GAI-MUA engine itself. The architecture, the ideas and the theory of the engine originate with the
author, who is responsible for the paper. The work is protected by copyright.

## Files

- `GAI-MUA-Math-v1.0.0.pdf` — the paper as published (99 pages); also attached to the Release.
- `SHA256SUMS` — the digest of the PDF.
- `assets/` — the banner and the social preview.

## Cite

```bibtex
@misc{liu2026gaimuamathpaper,
  title  = {GAI-MUA Math: A Topos-Native Engine for Recursive Mathematical Discovery},
  author = {Liu, Vincent},
  year   = {2026},
  doi    = {10.5281/zenodo.24745118},
  note   = {Version 1.0.0}
}
```

## Licence

The text is released under CC BY 4.0 (`LICENSE`). The engine's code and Lean library are Apache-2.0; the
specification is CC BY-NC 4.0. The engine is at [gai-mua/gai-mua-math](https://github.com/gai-mua/gai-mua-math).
