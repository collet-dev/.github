<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="collet-logo-dark.svg">
    <img src="collet-logo.svg" alt="Collet" height="44">
  </picture>
</p>

**Precision terminal instruments on one true axis.** Collet is a tightly curated, distro-agnostic Rust monorepo of daily terminal tools for **Linux x86\_64 and WSL2**, engineered with pure reducers, [Tauten](https://tauten-dev.github.io/) architectural boundaries, and Lean 4 formal verification where algorithms and invariants matter.

We do not rewrite POSIX coreutils or world-class engines like `ripgrep`, `eza`, `fd`, `jq`, or `tmux`. A tool enters Collet only when existing options are stagnant, bloated, or fragmented—and when a lean, formally verified native implementation is meaningfully faster and calmer to live with.

[**Website & Tier 1 Mocks →**](https://collet-dev.github.io/) · [Monorepo](https://github.com/collet-dev/collet) · [Admission Charter](https://github.com/collet-dev/collet/blob/main/docs/tier-1-admission.md)

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="collet-architecture.dark.svg">
    <img src="collet-architecture.light.svg" alt="Collet Tier 1 architecture: gauge (htop replacement), seam (hunk diff reviewer and pager replacement), and stride (starship, atuin, and flyline shell companion) sitting on one shared pure Rust core verified with Tauten and Lean 4.">
  </picture>
</p>

<sub>Drawn with <a href="https://tympan-dev.github.io/">Tympan</a> from <a href="collet-architecture.toml">collet-architecture.toml</a> (0 errors, 0 warnings). Collet is in its design and formalization phase in <a href="https://github.com/collet-dev/collet">collet-dev/collet</a>.</sub>
