# Quantum Algorithms and the Theory of Quantum Computation

- **Date / 日期:** 2026-12-12 (Asia/Shanghai, UTC+8)
- **Field / 学科:** Physics (quantum information theory / quantum computation)
- **Status / 状态:** Open — formal statement, NOT proved
- **License / 许可:** Apache-2.0

> **Honest boundary / 诚实边界:** Being a "candidate for a future Nobel Prize" is a topic-selection judgment based on public prominence and influence. It is NOT a prediction of an award, and it does not represent original research results. This cloud environment has no Lean toolchain and no Mathlib cache; `lake build` is not guaranteed to pass, and `sorry` does not mean a proof has been completed.

## 1. Background / 研究背景

Classical computation rests on bits obeying Boolean logic. In 1982 Richard Feynman observed that nature is not classical and that simulating quantum systems on a classical computer carries an exponential overhead; he proposed that a computer built from quantum elements could simulate quantum physics efficiently (Feynman, *Simulating Physics with Computers*, Int. J. Theor. Phys. 21:467-488, 1982).

David Deutsch (University of Oxford) laid the conceptual foundations of the field. In 1985 he defined the quantum version of the Turing machine, the universal quantum computer, and proved that it could simulate to arbitrary accuracy any physical system obeying the laws of quantum mechanics; he also showed that such a computer is equivalent to a network of a small number of quantum logic gates (Deutsch, *Quantum theory, the Church-Turing principle and the universal quantum computer*, Proc. R. Soc. Lond. A 400:97-117, 1985).

To show that quantum computers could do something uniquely useful, early separation results were needed. Deutsch and Jozsa (1992) gave the first deterministic quantum algorithm with an exponential speed-up over any deterministic classical algorithm for a balanced-versus-constant oracle problem (Deutsch & Jozsa, *Rapid solution of problems by quantum computation*, Proc. R. Soc. Lond. A 439:553-558, 1992). Peter Shor (MIT) then invented the first clearly useful quantum algorithm: polynomial-time prime factorization and discrete logarithms on a quantum computer, built on the quantum Fourier transform, which threatens classical public-key cryptography (Shor, *Polynomial-time algorithms for prime factorization and discrete logarithms on a quantum computer*, SIAM J. Comput. 26(5):1484-1509, 1995; FOCS 1994). Shor also devised early quantum error-correction codes (the nine-qubit code, 1995). Lov Grover gave an optimal quadratic speed-up for unstructured search (Grover, *A fast quantum mechanical algorithm for database search*, STOC 1996; Phys. Rev. Lett. 79:325, 1997).

Recognition (not the Nobel Prize): the 2023 Breakthrough Prize in Fundamental Physics was shared by Charles H. Bennett, Gilles Brassard, David Deutsch and Peter Shor for foundational work in quantum information (BB84 quantum cryptography, quantum teleportation, the universal quantum computer, Shor factoring and quantum error correction).

## 2. Open Problem / 待解命题

The formal statement in `Topic.lean` is a placeholder (`candidateStatement : Prop := True`). The research-level open directions include:

- A rigorous complexity-theoretic classification of which problems admit quantum speed-up, beyond the known examples (Deutsch-Jozsa, Shor, Grover, period-finding) and the black-box query model.
- Fault-tolerant, scalable quantum error correction and the resource cost of running Shor-scale factoring on a realistic device.
- Connections between quantum algorithm theory, quantum measurement/metrology and quantum gravity.

## 3. Expected Contribution / 预期贡献

This repository records the historical and theoretical backbone of quantum algorithm theory: Feynman's simulation proposal, the universal quantum Turing machine, the first exponential speed-up, polynomial-time factoring, quadratic search, and quantum error correction, together with citable primary sources. It serves as a bilingual study stub and a Lean 4 open-problem placeholder; it does not claim a completed proof.

## 4. Limitations and Risks / 局限与风险

- The 2025 Nobel Physics Prize went to superconducting-circuit hardware (Clarke, Devoret, Martinis); this topic is abstract algorithm and computation theory, not hardware.
- The 2022 Nobel Physics Prize went to entanglement experiments (Aspect, Clauser, Zeilinger); BB84 cryptography and teleportation (Bennett, Brassard) are mentioned as co-laureate context, not the main subject.
- Real fault-tolerant factoring of cryptographically large integers has not been demonstrated; device noise, qubit count and error-correction overhead remain open.
- Several results are black-box or asymptotic; constant-factor and practical advantage are field-dependent.
- Deutsch, Shor and co-laureates have NOT received the Nobel Physics Prize as of this writing.

## 5. References / 关键资料

1. Breakthrough Prize official, 2023 Breakthrough Prize in Fundamental Physics (Bennett, Brassard, Deutsch, Shor): https://breakthroughprize.org/News/73
2. APS Physics, "Breakthrough Prize for the Physics of Quantum Information" (2022/2023): https://physics.aps.org/articles/pdf/10.1103/Physics.15.148
3. MIT CSAIL, "Shor awarded Breakthrough Prize in Fundamental Physics": https://www.csail.mit.edu/news/shor-awarded-breakthrough-prize-fundamental-physics
4. University of Oxford Physics, "Professor Deutsch recognised by IOP": https://www.physics.ox.ac.uk/news/professor-deutsch-recognised-iop
5. Nature Photonics, 2023 Breakthrough Prize quantum coverage: https://www.nature.com/articles/s41566-022-01097-6

## 6. Repository Structure / 仓库结构

- `README.md` — Chinese abstract (this topic's Chinese summary).
- `README.en.md` — English abstract (this file), section-aligned with the Chinese version.
- `Topic.lean` — Lean 4 open-problem stub (`namespace NobelDaily`, `sorry` placeholder, NOT proved).
- `lakefile.toml` — Lake build file, default target `NobelDaily`.
- `lean-toolchain` — pinned toolchain `leanprover/lean4:v4.37.0-rc1`.
- `.gitignore` — ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`.
- `CHANGELOG.md` — bilingual 0.1.0 initial entry.

## 7. License / 许可

Apache-2.0. See repository license header. Facts in this README are traceable to the References above; claims are not original research.
