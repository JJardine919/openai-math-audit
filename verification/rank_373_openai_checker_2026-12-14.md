# Run of the restored MUB-6 checker (Finding 2)

**Subject:** [The maximum number of mutually unbiased bases in dimension six](https://github.com/openai/math/tree/main/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026)

**Restore commit:** `7ef5c0cc5ca4b0e072b7a050fca09ab24bc6fa3a` (October 26, 2026)

**Commit tested:** `0a7d702ba75db81ba09de7600adeefcd637588c1` (December 12, 2026)

**Date of run:** December 14, 2026

The October 28 update to this audit recorded that OpenAI restored the C++ source and saved numerical records for this paper, and that the audit had not yet run the restored checker. This note records an independent execution of that checker. `git diff --stat 7ef5c0c 0a7d702 -- preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026` prints nothing, so the result applies to the restore commit as well as to the tested commit.

## Result

Run from `verification/saved-run/`:

```sh
python3 execution/check_records.py
```

Exit status 0, with `"result": "PASS within numerical consistency scope"`. The reported counts agree with Table 7.1 of the manuscript:

| Quantity | Manuscript | Checker |
| --- | --- | --- |
| Cover centers / checked pairs | 249,878 / 151,744,086 | 249,878 / 151,744,086 |
| A0, A1, A2, A3 output records | 764, 774, 757, 788 | 764, 774, 757, 788 |
| B mid / B fine records | 600 / 22,379 | 600 / 22,379 |
| Fine batches | 88 | 88 |
| Initial C done / bad | 22,379 / 163 | 22,379 / 163, categories `cap=163`, all others 0 |
| Fallback inputs / records | 15 files / 1,127 | 15 files / 1,127 |
| Final C done, parts 0-3 | 282, 282, 282, 281 | 282, 282, 282, 281 |
| Final C bad | 0 | 0 |

The checker also reports 100 child processes, 196 data files, and 100 result files. The 15 fallback inputs are the same files in the same ASCII order as the manuscript:

```text
bad10.bin bad3.bin bad4.bin bad5.bin bad52.bin bad53.bin
bad55.bin bad56.bin bad6.bin bad7.bin bad78.bin bad79.bin
bad8.bin bad80.bin bad84.bin
```

The checker verifies record parsing and end-of-file, field bounds, the four A shards, B parent/output counts, the fine-to-batch partition, ordered C failure subsequences, fallback input order, and complete final modulo-four coverage. It reads only `execution/data/`, `execution/commands.json`, and `execution/results/`; it does not run or validate the C++ programs.

## Independent hash checks

The checks below hash the Git blobs (LF bytes), not the Windows checkout, whose text files are CRLF.

- All seven sources in `verification/saved-run/compiled-build/source/` match the lengths and SHA-256 digests in `verification/code/extraction.json` (74,816 bytes total).
- All eight principal data files match the SHA-256 table in the manuscript:

| File | SHA-256 |
| --- | --- |
| `centers.txt` | `c48bc9a2be1eb2cdeea82ea1b030d7cb9f00a6c9563b63f0248dd115748a5789` |
| `coarse0.bin` | `77b0cda59484ffde0654db8d6008bcaab1daf1deefd00d4dc085d3d751418cd4` |
| `coarse1.bin` | `48ca7775dba57a87a10d154da8b172074b29c9a65b32e44ee169f23a48d24b8a` |
| `coarse2.bin` | `418b6d9cf338187c63635d26050940a13177515050a057b2bc67fd11a163e43e` |
| `coarse3.bin` | `8c23427e63e31cd18abbb80838e3289e646fd108fa850687ca7b857471376535` |
| `mid.bin` | `e97c74dde90a0e758df2cb5d9708f5bd6bd660ed920b3299f5df92ff4de11be4` |
| `fine.bin` | `9b5b743b61907277fa6687a0ad45677bbcd0e4c9bd44a0d93d258253fb52923d` |
| `fb1.bin` | `ef85ec73217ecb0c770d3c775396df88b60ca06918f77310df5dff2f6d9bf215` |

A checker for the source manifest is on the `mub-source-manifest` branch of `graviton711/math` (commit `40f5bb0`). It verifies the seven lengths and digests, requires the source directory to contain exactly those seven files plus `abi-fp-probe.cpp`, accepts a CRLF checkout of the same LF bytes, and rejects missing or extra `.cpp` files. On the same checkout it prints:

```json
{
  "result": "PASS: distributed sources match extraction.json",
  "files": 7,
  "bytes": 74816,
  "crlf_normalized": ["seed.cpp", "covout.cpp", "ub.cpp", "patchx.cpp", "atlas.cpp", "stageB.cpp", "stageC.cpp"]
}
```

## What this closes and what remains open

The restored subset now survives the checks it was packaged for: the records are complete and internally consistent, their counts match the manuscript, the sources match the paper's manifest, and the principal data files match the paper's hash table. The specific objection that none of these artifacts was available for inspection no longer applies to this subset.

The following remain open:

- `verification/code/proof_run.py`, `build/build-manifest.json`, `verification/computation/README.md`, `verification/REPRODUCE.md`, and the `full-run-01/` archive cited in Section 7 are still not in the release. `verification/saved-run/VERIFY.md` supersedes pages 49-54, but the historical runner, build manifest, raw process logs, binaries, and original execution records are not available.
- The numerical checker is a consistency check. It does not establish that the C++ implements the stated tests, that the recorded run used these sources, or that the compiler and hardware satisfied the arithmetic assumptions.
- The source-manifest check is a byte-identity check, not a semantic review.

So Finding 2's verifiability gap is substantially narrowed for the saved records, but the "release the full-run-01 archive" condition stated in the audit remains unmet.

## Reproduction

```sh
git clone --filter=blob:none --sparse https://github.com/openai/math.git
cd math
git sparse-checkout set preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/verification/saved-run
cd preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/verification/saved-run
python3 execution/check_records.py
```

Python 3.12.8 was used for this run; the checker declares Python 3.9 or newer. Timing on this machine is not reported, since the result is deterministic over the saved files.

## Submission note

`openai/math`'s compare page reports: "An owner of this repository has limited the ability to open a pull request to users that are collaborators on this repository." The account used for this run is not an `openai` organization member, so the source-manifest checker could not be submitted as an upstream pull request.
