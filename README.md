# 37 - Kitaev Chain

## Overview
**Kitaev Chain topological superconductor analysis and visualization**. Studies the 1D Kitaev model — a paradigmatic model of a topological superconductor — with a focus on bulk band structure, topological phase transitions, Majorana zero-energy edge modes, and animated phase transition dynamics.

## Files
| File | Description |
|------|-------------|
| `kitaev_visuals.py` | Static figure generator (~9.5 KB) |
| `kitaev_open_closed_animations.py` | Animated phase transition visualizations (~11 KB) |
| `kitaev_notes.tex` / `.pdf` | Theoretical notes |
| `topological_phases.tex` / `.pdf` | Full paper on topological phases (~46 KB / ~371 KB) |
| `open_closed_animations/` | Animation output subdirectory |

## Output Figures
| File | Description |
|------|-------------|
| `01_bulk_dispersion.png` | Bulk BdG bands E(k) in trivial vs topological parameter choices |
| `02_open_chain_spectrum_vs_mu.png` | Open-chain eigenvalue spectrum vs. chemical potential μ. Near-zero modes appear for |μ| < 2t |
| `03_edge_mode_localization.png` | Spatial weight of smallest-energy mode in topological vs trivial regimes |
| `04_majorana_pairing_transition.gif` | Pairing pattern animation from on-site (trivial) to inter-site (topological), highlighting unpaired edge Majoranas |
| `05_gap_closing_and_zero_mode_splitting.gif` | Animated μ sweep showing bulk gap closing near phase boundaries and finite-size splitting of zero modes |

## Physics

### Kitaev Chain Hamiltonian
```
H = -μ Σ_i c†_i c_i - t Σ_i (c†_i c_{i+1} + h.c.) + Δ Σ_i (c_i c_{i+1} + h.c.)
```
| Parameter | Meaning |
|-----------|---------|
| `μ` | Chemical potential |
| `t` | Nearest-neighbor hopping |
| `Δ` | p-wave superconducting pairing |

### Topological Phase Diagram
| Condition | Phase |
|-----------|-------|
| `|μ| > 2t` | Trivial — no edge modes |
| `|μ| < 2t` | **Topological** — unpaired Majorana zero modes at both ends |
| `|μ| = 2t` | Critical — bulk gap closes, topological transition |

### Majorana Zero Modes
- Zero-energy modes localized at the chain ends
- Protected by particle-hole symmetry
- Energy splitting decays exponentially with system size
- Robust against local perturbations (topological protection)

## Dependencies
- `numpy`
- `scipy`
- `matplotlib`

## Usage
```bash
python kitaev_visuals.py
python kitaev_open_closed_animations.py
```
