# security-research

Public workspace of an independent security researcher. Web application testing,
access control, protocol analysis, and smart-contract state-machine auditing.

## Contents

### [`turso-vtab-constraint/`](turso-vtab-constraint/ANALYSIS.md)
Root-cause analysis of table-valued function constraint handling in
[turso](https://github.com/tursodatabase/turso) (SQLite-compatible database in Rust).
Documents why `InList`/`InSelect` operators are silently dropped by the virtual-table
constraint translator, yielding empty result sets for TVFs with required hidden
arguments. Reproduced against the live build; upstream issue cross-referenced.

### [`hyperbridge-mmr/`](hyperbridge-mmr/AUDIT_RESULTS.md)
Adversarial evaluation of the Merkle-Mountain-Range verification used by Hyperbridge's
ISMP message commitment path: differential + fuzz harnesses in Foundry, peak
decomposition analysis, and a documented structural collision judged non-exploitable
(preimage wall + duplicate-message guards). Research window closed; published for
prior-art value.

## Method

1. Read the source before the docs.
2. Every claim gets a repro a stranger can run.
3. Report privately through the program first; publish after resolution or window expiry.
4. No findings are published while a live bounty submission is pending.

## Contact

HackenProof researcher profile · GitHub issues on this repo for corrections.
