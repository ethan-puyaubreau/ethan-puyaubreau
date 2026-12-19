# Ethan Puyaubreau

Software engineer specialized in high-performance computing. I contribute to open source HPC projects, publish my own tools, and run a homelab.

## Open source contributions

- **[Kokkos Tools](https://github.com/kokkos/kokkos-tools/pulls?q=is%3Apr+author%3Aethan-puyaubreau)**: started the energy profiler's sampling daemon ([#300](https://github.com/kokkos/kokkos-tools/pull/300)), plus build fixes ([#293](https://github.com/kokkos/kokkos-tools/pull/293), [#349](https://github.com/kokkos/kokkos-tools/pull/349)). The NVML ([#301](https://github.com/kokkos/kokkos-tools/pull/301)) and Variorum ([#302](https://github.com/kokkos/kokkos-tools/pull/302)) connectors are still open. This work began at Oak Ridge National Laboratory and was presented in a [poster at SMC 2025](https://ethan-puyaubreau.github.io/smc2025-gpu-energy-poster/).
- **[LAMMPS](https://github.com/lammps/lammps/pull/4624)**: fixed the GPU architecture in the CUDA preset for Kokkos
- **[data-oriented-solver](https://github.com/archsys-solvers/data-oriented-solver/pull/4)**: n-body benchmark of the AoS, SoA and AoSoA particle layouts

## My projects

- **[energy-dashboard-for-kokkos](https://github.com/ethan-puyaubreau/energy-dashboard-for-kokkos)**: GPU energy per Kokkos region and kernel (Rust)
- **[heapline](https://github.com/ethan-puyaubreau/heapline)**: heap usage of a Linux program, without recompiling it (C++)
- **[proxmox-ops-mcp](https://github.com/ethan-puyaubreau/proxmox-ops-mcp)**: lets an AI assistant operate a Proxmox cluster, with human approval for destructive commands

## Homelab

A [5-node Proxmox cluster](https://ethan-puyaubreau.github.io/cluster) I have run alone since 2020: about twenty services for around 60 regular users, with its own Git forge, CI/CD and monitoring.

---

Background, write-ups and other projects: **[ethan-puyaubreau.github.io](https://ethan-puyaubreau.github.io)**. Open to research software engineering roles.

[LinkedIn](https://www.linkedin.com/in/ethan-puyaubreau/) · [Google Scholar](https://scholar.google.com/citations?user=VH9ZyxYAAAAJ) · [ORCID](https://orcid.org/0009-0003-1770-8830) · [Email](mailto:ethan.puyaubreau@gmail.com)
