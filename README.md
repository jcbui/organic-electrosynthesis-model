# Reaction engineering for electrified organic synthesis — model, data and figure generators

This repository holds the transport and thermal model, the page-verified reaction set it runs on,
and the figure generators behind the Perspective *Reaction engineering for electrified organic
synthesis* (J. C. Bui, A. X. Lam, J. Rein, K. Leung, C. W. Coley, K. F. Jensen), submitted to
*Reaction Chemistry & Engineering*.

Everything here is computed. Nothing in the published figures is a typed literal: each median,
threshold count and ceiling in the paper is produced by the code in `model/`, and the repository
carries the gates that assert the documents and the model agree.

## What the model computes

Fifty literature electrosyntheses, each with its concentrations read off the page of its own
exemplar, are solved for the **mass-transport ceiling** `i_lim` in seven reactor archetypes. Three
layers, run in order:

| stage | what it solves | entry point |
|---|---|---|
| 0 | Fick film, migration-free | `model/julia/run_tier0.jl` |
| 1 | Nernst–Planck with migration, 50 × 7 cells | `model/julia/run_all50_np.jl` |
| 2 | EC′ (mediator or catalyst regenerated in the film) | `model/julia/run_mediated.jl`, `run_catalyst_sourced.jl` |

The three layers are merged by `model/data/build_merged_matrix.py` into
`model/julia/tier0_ec_matrix.csv`, the published matrix:

| architecture | film δ | median `i_lim` (mA cm⁻²) | ≥ 25 | ≥ 50 |
|---|---|---|---|---|
| unstirred batch | 228 µm (derived, free convection) | 8.6 | 12/50 | 9/50 |
| stirred batch | 200 µm (measured) | 9.7 | 14/50 | 12/50 |
| recirculating flow | 106.9 µm (measured) | 17.4 | 19/50 | 12/50 |
| ANEC, angled inlet | 36.2 µm (measured) | 44.5 | 28/50 | 23/50 |
| microfluidic, 25 µm gap | 12.5 µm (half-gap, derived) | 108.6 | 34/50 | 32/50 |
| rotating disc, 1600 rpm | Levich | 104.3 | 34/50 | 32/50 |
| rotating cylinder, 3000 rpm | Eisenberg | 122.1 | 34/50 | 32/50 |

A separate lumped energy balance (`model/figs/thermal_model.py`) gives each architecture's
**boil-off ceiling** — the current at which ohmic and kinetic heat raises the electrolyte to its
boiling point — judged against the transport ceiling above.

## Layout

```
model/
  julia/      the solvers (Julia, standard library only) and their CSV outputs
  data/       the reaction set, the parameter provenance registry, and ~110 gates
  figs/       every figure generator and every render
  docs/       the provenance standard and the internal audit record
  results/    JSON artifacts the gates and the documents read
  run_gates.sh    the gate runner
figure1/      the Figure 1 composite (needs the restricted dataset — see below)
```

`model/` is the directory called `Section4_Model/` in the authors' working tree. Docstrings and usage
lines inside the scripts still name it that way, and the dated audit notes in `model/docs/` are left
as they were written; read `cd Section4_Model` as `cd model` throughout.

Two files are worth reading before anything else:

* **`model/docs/PROVENANCE_STANDARD.md`** — the four-state rule every number in the paper obeys:
  **measured** (an external source with a page-level locator), **derived** (a named method from
  inputs that are themselves measured or derived, reproducible from the registry alone),
  **assumption** (no page-anchorable source; must carry a sensitivity and the conclusion that
  depends on it), **schematic** (asserts no magnitude).
* **`model/data/parameters_provenance.csv`** — every parameter the model uses, in one of those four
  states, with its locator or its sensitivity. The Supporting Information's tables are generated
  from this file, so the prose cannot contradict its own tables.

## Requirements

**Julia** — tested on 1.12.5. The solvers import only `LinearAlgebra`, `Printf`, `Statistics`
and `DelimitedFiles`, so there is nothing to install and no `Project.toml`.

**Python** 3.12 with `numpy`, `pandas`, `matplotlib`, `scipy`, `seaborn`, `sympy`, `pillow`,
`openpyxl`, `mpl_fontkit` (Lato and Fira Math), and `pymupdf` for the generators that rasterise
vector artwork. `rdkit` is needed by the gates that rebuild the reaction set and its balanced equations, and `pyarrow` only by
the scripts that read the restricted dataset.

Figures are rendered deterministically but **not across matplotlib versions**: a different
matplotlib redraws the same data to different pixels, so a render that differs only in pixels from
the committed one is an environment difference, not a result. The renders committed here were made
with Python 3.12.2, matplotlib 3.10.8, numpy 1.26.4 and pandas 2.2.2. Figure 1 is pinned separately
(Python 3.13, matplotlib 3.11.1, numpy 2.5.1, pandas 3.0.5, pyarrow 25.0.0) — see
`figure1/README.md`.

## Quickstart

```bash
# Stage 0, the Fick layer — seconds, and reproduces its committed CSV byte-for-byte
cd model/julia && julia run_tier0.jl

# Figures 4 and 5 (reactor architectures by film; the transport ceiling over 50 reactions)
cd model && MPLBACKEND=Agg python figs/make_figs_sec34.py
```

The CSV is byte-reproducing: run it in a clean clone and `git status` stays empty. The figures draw the same
data, but their pixels depend on the fonts installed as well as on matplotlib: with the versions above and the
Lato that `mpl_fontkit` provides, the only difference from the committed renders is the shape of the "µ" in the
labels (about 0.1 % of the pixels). `model/data/check_regenerates.py` asserts that the generated data files equal
what their generators write.

The full Nernst–Planck and EC′ re-solve takes longer (the catalyst rate-constant sweep is ~37 min)
and the analytic audit `model/julia/run_audit.jl` takes ~15 min; it validates the solvers against
closed-form limits and must report **16/16**.

```bash
cd model && ./run_gates.sh          # the fast tier
cd model && ./run_gates.sh --all    # adds the long sensitivity sweeps
```

The gates run under `python3` from your PATH, which needs the Python packages above. To use other interpreters,
set `GATES_PYTHON`, `RDKIT_PYTHON` (one that has RDKit), `FIG_PYTHON` (Python 3.12 with matplotlib 3.10.8, for the
figure gate) or `FIG1_PYTHON` (the pinned Figure 1 environment).

**Not every gate can run from this repository.** 52 of the 127 runs in the fast tier read something that is
not here: the manuscript, the Supporting Information, the source papers, the CAS-derived dataset, the
author-drawn artwork or two folders of per-run solver output (see `EXCLUDED.md`). The runner looks for the input first and prints `SKIP` with the name of what is missing.
Everything that checks the model against itself, against the registry, or against a second code path runs as
shipped, and should pass. `GATES_STRICT=1` turns those skips into failures; it is meant for the authors' full
working tree. The citation gates query Crossref, so they need the
network; if Crossref answers "429 Too Many Requests" they report entries as unresolved, and running them again
later clears it.

## What is deliberately not here

**The Figure 1 dataset.** Figure 1 is built from 25,941 reaction-level records derived from CAS
content accessed through SciFinder under a limited data use agreement that permits publication of
aggregate statistics and the rendered figure but **not the underlying per-record data**. So
`filtered_echem.parquet` and `polarity_redox.parquet` are withheld, together with the classifier and
polarity scorer that produce them. Five scripts read them and will not run without them:

```
figure1/fig_composite.py          figure1/mediated_split.py
model/figs/make_fig_trle.py       model/data/khl_stratification.py
model/data/dataset_current_density.py
```

Each expects the two parquets in a `Figure_1b_Kasie/` directory at the root of this repository.
`figure1/figure1_composite.png` — the rendered figure — **is** here, as is every aggregate statistic
the paper quotes from that dataset. `.gitignore` excludes `Figure_1b_Kasie/` so that dropping the
restricted data in cannot commit it by accident.

**The exemplar PDFs.** The fifty reactions' concentrations are read from the published papers, and
the text caches used to locate those passages are copyrighted. `model/data/reactions_50.csv` carries
each value with its own locator (journal, year, page, table or figure) in its `conc_provenance`
column, so every read is checkable against the paper itself.

**The manuscript and Supporting Information**, and the author-drawn artwork behind Figures 2, 3, 8
and the Figure 6 overlay.

## Citation

Bui, J. C.; Lam, A. X.; Rein, J.; Leung, K.; Coley, C. W.; Jensen, K. F. *Reaction engineering for
electrified organic synthesis.* Submitted to *Reaction Chemistry & Engineering*, 2026. Please cite
the published article once it appears; cite this repository for the code and model.

## License

MIT, for the code and the generated data in this repository — see `LICENSE`. It does not extend to
the withheld CAS-derived dataset, to the published papers the reaction set is read from, or to the
author-drawn artwork.
