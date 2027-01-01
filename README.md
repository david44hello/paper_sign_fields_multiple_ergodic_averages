# Random Signs Independent on Every Hyperplane Decide Whether Commuting Multiple Ergodic Averages Converge Pointwise

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (2027-01-01)  
**Permanent record:** https://mathpreprints.org/RPJWZ.MCQTS  
**Preprint (Zenodo, v3):** https://doi.org/10.5281/zenodo.25867645  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25811168

## Abstract

Do the averages of f₁(T₁ⁿx) ⋯ fₖ(Tₖⁿx) over 1 ≤ n ≤ N converge for almost every x, for all commuting invertible measure-preserving transformations T₁,…,Tₖ and all bounded functions? For two maps the answer is yes by recent work. For k ≥ 3 the question is open, and we reduce it to random signs on ℤᵏ that look like independent fair coin flips on very many sets. First, one function with values ±1, used in every slot, is enough. Its values along the orbits may be assumed to form a random sign field that is free and ergodic, has any prescribed entropy per site below log 2, and is independent and fair on every proper affine hyperplane and on every set of at most 2k−1 sites. On sets of 2k sites only pairs of corners u+ne₁, …, u+neₖ with the same u can be dependent, where eᵢ are the coordinate vectors, and without this dependence the averages would tend to zero. Second, the hyperplanes can be replaced by the members of any family of sets whose densities in large cubes tend to zero uniformly, if each single site is replaced by one finite pattern of sites. Third, for sign fields of the prescribed entropy that are independent and fair on each member of such a family, the question is equivalent to this one: does the proportion of n ≤ N for which the simplex of all t ∈ ℤᵏ with t₁,…,tₖ ≥ 0 and t₁+⋯+tₖ ≤ n contains an odd number of negative signs converge almost surely? A separate equivalent test uses only the outer face t₁+ ⋯ +tₖ = n. If the signs are independent and fair on each layer t₁+ ⋯ +tₖ = j, and at time n the face of radius n is translated by Sₙ−n in the last direction, where Sₙ is an independent random walk with nonconstant independent identically distributed integer steps, then the proportion of odd faces tends to one half almost surely. We find how many moments of one sign force the averages to vanish when the other functions are arbitrary. If almost everywhere convergence holds for k−1 maps and fails for k, then it fails for k signs on a system whose action of ℤᵏ has entropy zero, such that any k−1 of the signs have jointly independent fair paths. On a set of starting points of positive measure, for every finite run of consecutive levels of a sparse grid of times, beginning at a fixed level, the times at which the product of the k signs has a bias of the same sign on all those levels have upper density bounded below by a common positive constant. The averages converge for every k if all maps act in the same way on a factor that records a recurrent random walk with independent identically distributed steps in a countable group, and each function repeats its value along its own orbit when the walk returns to a site. We also study the distance between a pair of observations and its translates in time, with sharp lower bounds in terms of entropy. The convergence question itself remains open for k ≥ 3.

## Contents

- `paper/sign_fields_multiple_ergodic_averages_v3.pdf`: the paper (v3, 155 pages).
- `paper/sign_fields_multiple_ergodic_averages_v3.tex`: its LaTeX source.
- `lean/`: placeholder folder (will hold the Lean proof of this paper when available).
- `SHA256SUMS`: checksums of the files.

Earlier versions remain available at their tags.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_sign_fields_multiple_ergodic_averages/blob/main/timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](https://github.com/david44hello/paper_sign_fields_multiple_ergodic_averages/blob/main/timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 22:50:06 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982372** (`2026-12-30 23:01:54 UTC`)
- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_sign_fields_multiple_ergodic_averages/blob/main/timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](https://github.com/david44hello/paper_sign_fields_multiple_ergodic_averages/blob/main/timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-01 11:30:06 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982613** (`2027-01-01 11:41:46 UTC`)
- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_sign_fields_multiple_ergodic_averages/blob/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_sign_fields_multiple_ergodic_averages/blob/main/timestamps/v3/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-01 14:15:08 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982625** (`2027-01-01 14:33:54 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
