# Hyperbridge EVM proof-verification audit — night session results

Scope: solidity-merkle-trees (MerkleMultiProof, MerkleMountainRange, PolkadotTrie)
as consumed by evm/src/core/HandlerV2.sol + evm/src/consensus/EcdsaBeefy.sol.
Program: hackenproof.com/programs/hyperbridge-protocol (Low $200-1k → Crit $30-50k).

## VERDICT: no exploitable finding found tonight. Library is well-constructed.

### Verified sound
1. MerkleMultiProof.CalculateRoot: sorted/uniqueness guards, hot-potato-free walk,
   parity-correct hashing, unbalanced promotion via nodesAtLevel halving.
2. MMR CalculateRoot: peak decomposition correct; strict proof-consumption check
   (UnconsumedProof); single-leaf special case; right-to-left bagging with the
   offset wrap-around idiom traced and confirmed correct for 1..n peaks.
3. PolkadotTrie.VerifyProof: root node hash-anchored (preimage wall);
   TrieDB.get REVERTS on missing child hashes → the classic
   "partial-proof non-membership forgery" is blocked; divergence-to-empty only
   occurs when the key genuinely does not exist in the committed trie.
4. HandlerV2: duplicate-message guards on all dispatch paths; challenge-period +
   timeout checks precede proof work; commitments read from trusted host storage.

### Empirical testing (foundry harness in this directory)
- Honest differential (lib vs independent reference): PASS across leafCounts 1-16.
- Single-leaf parity: PASS.
- MultiProof parity + swapped-sibling rejection: PASS (256 fuzz runs).
- Adversarial shape search: FOUND that CalculateRoot accepts alternative tree
  shapes (e.g., leafCount=2 over internal-node hashes) reproducing a committed
  root — BUT exploitation requires preimaging request hashes into attacker-chosen
  node values (infeasible), and replay of genuinely committed requests is blocked
  by DuplicateMessage guards. Documented as structural non-bindingness, not
  exploitable via HandlerV2's call pattern.

### Residual follow-ups (beyond tonight)
- EcdsaBeefy.sol consensus signature/authority-set rotation full review.
- ismp rust-side (pallets) — out of Solidity scope tonight.
- Fuzz HandlerV2 end-to-end with forged message batches (needs full test env).
