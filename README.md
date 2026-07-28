# Verified (c,k,k)-separating families

This repository contains explicit `(c,k,k)`-separating families. A family `F`
of subsets of `{0,...,c-1}` is `(c,k,k)`-separating if, for every pair of
disjoint sets `A,B` with `|A|=|B|=k`, there is a separator row `S in F` such
that `A subset S` and `S cap B = emptyset`.

The repository is application-neutral: it records the separating families and
a self-contained verifier. It does not rely on any external project checkout
or compiled solver.

## Contents

- `separating_families/*.rows.txt`: human-readable row files. Each nonblank
  line is a binary string of length `c`; position `i` is `1` exactly when
  color `i` is in that separator row.
- `manifest.tsv`: file names, parameters, row-size histograms, and SHA-256
  hashes.
- `verify_separating_families.py`: exact verifier for all listed families.

## Separating-family sizes

| k | c | rows | file |
|---:|---:|---:|---|
| 3 | 11 | 66 | `separating_families/separating_family_c11_k3_n66.rows.txt` |
| 3 | 12 | 98 | `separating_families/separating_family_c12_k3_n98.rows.txt` |
| 3 | 13 | 112 | `separating_families/separating_family_c13_k3_n112.rows.txt` |
| 4 | 11 | 262 | `separating_families/separating_family_c11_k4_n262.rows.txt` |
| 4 | 12 | 307 | `separating_families/separating_family_c12_k4_n307.rows.txt` |
| 4 | 13 | 377 | `separating_families/separating_family_c13_k4_n377.rows.txt` |
| 4 | 14 | 407 | `separating_families/separating_family_c14_k4_n407.rows.txt` |
| 4 | 15 | 415 | `separating_families/separating_family_c15_k4_n415.rows.txt` |
| 4 | 16 | 576 | `separating_families/separating_family_c16_k4_n576.rows.txt` |
| 5 | 15 | 1933 | `separating_families/separating_family_c15_k5_n1933.rows.txt` |
| 5 | 16 | 1933 | `separating_families/separating_family_c16_k5_n1933.rows.txt` |
| 5 | 17 | 2618 | `separating_families/separating_family_c17_k5_n2618.rows.txt` |
| 5 | 18 | 2856 | `separating_families/separating_family_c18_k5_n2856.rows.txt` |
| 5 | 19 | 3338 | `separating_families/separating_family_c19_k5_n3338.rows.txt` |
| 5 | 20 | 3382 | `separating_families/separating_family_c20_k5_n3382.rows.txt` |
| 6 | 19 | 10402 | `separating_families/separating_family_c19_k6_n10402.rows.txt` |
| 6 | 20 | 10754 | `separating_families/separating_family_c20_k6_n10754.rows.txt` |
| 6 | 21 | 11930 | `separating_families/separating_family_c21_k6_n11930.rows.txt` |
| 6 | 22 | 14175 | `separating_families/separating_family_c22_k6_n14175.rows.txt` |
| 6 | 23 | 21068 | `separating_families/separating_family_c23_k6_n21068.rows.txt` |

## Verification

Verify everything:

```bash
python verify_separating_families.py
```

Verify one file:

```bash
python verify_separating_families.py \
  separating_families/separating_family_c14_k4_n407.rows.txt
```

The verifier is exact. For smaller instances it checks all demands directly;
for the largest symmetric instances it uses explicit group actions to reduce to
orbit representatives and then checks the same containment/disjointness
condition.

## Citation

If you use these separating families or the verifier, please cite the
accompanying paper:

```bibtex
@misc{BenBasat2026Breaking4k,
  author = {Ben-Basat, Ran},
  title  = {Breaking the {$4^k$} Barrier for the {$k$}-Distinct Language},
  year   = {2026},
  note   = {Manuscript}
}
```

## Notes

The files intentionally avoid application-specific framing. They are simply
certificates of the listed `(c,k,k)`-separating families.
