# Wavefunction lab

An interactive quantum mechanics lab that runs entirely in the browser. It solves the time-dependent Schrödinger equation in real time and shows the wavefunction in 3D: Re ψ and Im ψ trace a spiral around the x axis, with |ψ|² drawn as a ribbon coloured by phase.

**Live demo:** https://8kk24g7bgc-coder.github.io/wavefunction-lab/



https://github.com/user-attachments/assets/f5887783-0dcc-485a-9284-8718894a6c59




![Wavefunction lab, interference experiment](screenshot.png)

## Experiments

| # | Experiment | What it shows |
|---|---|---|
| 1 | Wavefunction | A free Gaussian packet: drift, spreading and phase winding |
| 2 | Potential wells | Eigenstates and two-level superpositions in the infinite well, harmonic oscillator and finite well |
| 3 | Tunneling | A packet splitting at a rectangular barrier, compared with the plane-wave transmission formula |
| 4 | Interference | Two coherent packets with adjustable amplitude ratio and relative phase |
| 5 | Measurement | Born-rule sampling, histogram, interval probabilities and a χ² test, with optional collapse |
| 6 | Decoherence | Lindblad position dephasing via quantum trajectories: fringes and off-diagonal ρ(x, x′) fade, purity drops |
| 7 | Two particles | ψ(x₁, x₂) for distinguishable particles, bosons or fermions; collisions generate entanglement (Rényi-2 entropy) |
| 8 | Spin chain | XXZ chain with disorder, dephasing and spin loss; half-chain entropy, purity and Néel imbalance |

Experiments 6–8 extend the single-particle basics to open and many-body quantum systems.

## Features

- Rotatable 3D view with Perspective, Front (x–Re), Top (x–Im) and End (Re–Im) cameras
- Display modes: Combined, |ψ|², Re ψ, Im ψ, Phase
- Density history surface |ψ|²(x, t)
- Inspector panel with governing equations, definitions and live diagnostics (norm, ⟨x⟩, σₓ, ⟨p⟩, ⟨T⟩, ⟨V⟩, ⟨E⟩ and experiment-specific values)
- Learn panel explaining what to look for in each experiment
- Export of time series and the current state as CSV, and run parameters as JSON; reload a JSON file to reproduce a run

## Numerical methods

| Problem | Method |
|---|---|
| 1D single particle | Crank–Nicolson (second order, norm-preserving), hard walls |
| Eigenstates | Bisection on the Sturm sequence + inverse iteration on the discretized Hamiltonian |
| Two particles | Split-operator FFT on a 128 × 128 grid, absorbing edges |
| Decoherence | Stochastic unravelling of −(γ/2)[x,[x,ρ]] with random momentum kicks |
| Spin chain | Second-order Trotter splitting; dephasing as random σᶻ phase kicks, loss as quantum jumps with σ⁻ |

Units are dimensionless with ħ = 1.

## Running it

Open `index.html` in any modern browser. No installation or build step. An internet connection is needed to load three.js (3D view) and MathJax (equations) from public CDNs.

## Author

Mircea Alexandru Hartmann. Built with the help of Claude (Anthropic).

## License

MIT, see [LICENSE](LICENSE).
