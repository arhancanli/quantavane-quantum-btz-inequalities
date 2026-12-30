# Proof of the quantum Penrose and reverse isoperimetric inequalities for charged rotating quantum BTZ black holes

**Arhan Canli** (Quantavane). Preprint, version 1.0, 30 December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed.

Quantum BTZ black holes are exact solutions of semiclassical gravity in three dimensions, with the back-reaction of the quantum fields included. Bhattacharya, Hennigar, Mann and Zhang ([arXiv:2506.19941](https://arxiv.org/abs/2506.19941)) tested three inequalities numerically for the charged rotating family. This note proves them.

**Theorem.** Let ā² ≤ 1 (at a simple outer horizon, ā² < 1 is the condition T > 0). For every κ, every charge and every strength of back-reaction:
1. the quantum Penrose inequality 8𝒢(M − M_cas) > (2𝒢S/πℓ₃)²;
2. if S ≥ π√(ℓ₃J/𝒢), the stronger form 8𝒢(M − M_cas) > (2𝒢S/πℓ₃)² + (2πJ/S)², which holds up to ā² < 4, and 4 is sharp;
3. the quantum reverse isoperimetric inequality R_Q > 1, which holds up to ā² ≤ 2, and 2 is sharp.

For κ = −1 the differences in 1 and 2 are larger than 8/9 and √3/2, and these constants are best possible.

## Who did what
- The inequalities 1 and 3 were proposed by Frassino, Hennigar, Pedraza and Svesko ([arXiv:2406.17860](https://arxiv.org/abs/2406.17860)); inequality 2, the solution and the numerical tests are due to Bhattacharya, Hennigar, Mann and Zhang. The rotating solution without charge is due to Emparan, Frassino and Way, the static charged solutions to Climent, Emparan and Hennigar and to Feng, Ma, Mann, Xue and Zhang.
- **Simpler cases are already announced as proved** in these two papers: inequality 1 for the solutions of arXiv:2406.17860, and inequality 3 for the static neutral and static charged black holes. We have not found a printed proof.

## The idea
In suitable variables the mass and the spin do not depend on the strength of back-reaction; only the entropy does. So the worst case can be found by hand, and what remains is elementary. For inequality 3 the difference of the two sides is an explicit sum of terms that are not negative.

## Limits
- One explicit family of black holes. This is not a proof of a quantum Penrose inequality for general states.
- In this family 2𝒢S ≤ πℓ₃. It does not test the inequalities for large black holes.

## Programs
The proofs do not depend on them. Each needs about a second and ends with one line `RESULT ALL CHECKS PASSED`. Details are in `programs/README.txt`.

| Program | What it tests |
|---|---|
| `check_identities.py` | the identities of the proof as identities of rational functions, among them the first law and the formula for the isoperimetric inequality (needs python-flint) |
| `check_definitions.py` | the derivatives of the mass from the definitions at 80 rational points, the theorems at 2500 rational points, and the sharp cases, in exact fractions |

## Status
Not peer reviewed, and nobody outside the project has checked it. The proof has not been formalized in a proof assistant. AI tools were used for assistance in all parts of this work: finding and writing the proof, the programs, the literature search, the internal checks and the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
