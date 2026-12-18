# Expert Review and Falsification Protocol

We assume our initial mappings contain errors until domain experts and blind negative controls prove otherwise (`certifies_zero_unknowns: false`).

## Hard Rules Governing Every Run Logged Here

1. **Log Everything Verbatim (Zero Cherry Picking):**
   - Every completed, failed, partial, artifactual, or falsified run receives an immutable entry in `RUN_LEDGER.json` and `RUN_LEDGER.md` with exact commit SHA, dataset URLs, SHA-256 checksums, and plain-English failure diagnosis.
2. **Mandatory Synthetic Label on All Audio:**
   - Every audio file generated for any ancient language MUST include `SYNTHETIC AND PLAUSIBLE ONLY (NOT A HISTORICAL RECORDING)` in its filename metadata, accompanying HTML/Markdown card, and dataset manifest.
   - Single-point audio outputs without documented phonological alternatives or uncertainty bounds are rejected.
3. **Positive Control + Negative Control Collar Before Any Claim:**
   - **Script Projection (Track 03):** Any pipeline claiming structural proximity for Linear A or Indus MUST first pass a blind masked positive control on **Linear B** (recovering Greek morphology/syllable structure without label leakage) AND fail to fire on an **Absurd-PVF negative control** (permuted sign inventories and unrelated modern control languages).
   - **Acoustic Triangulation (Tracks 01-02):** Before projecting an ancient ancestor, the same operator must be evaluated on a held-out living daughter/sister language (for example predicting Sardinian or Modern Greek or Neo-Aramaic held-out phonetic distributions from sibling anchors alone) so reconstruction error is measured honestly in IPA/acoustic distance rather than guessed.
4. **Offline Verification Standard (Track 01 Egyptian/Coptic):**
   - Zero external CDNs, zero internet calls, zero login requirements. Any user can copy `offline_kits/<kit_name>/` onto a USB drive, open `index.html` in any local browser, play uncompressed WAV files, inspect IPA and transliteration tables side by side, and print or write down timestamped error notes with elders and scholars.
5. **CARE Principles / Indigenous Data Sovereignty Gate:**
   - No Indigenous salvage-ethnography language recordings or field notes are ingested or synthesized without documented owning-community partnership and explicit written permission.
6. **How Experts Can Challenge or Falsify Any Entry:**
   - Open a GitHub Issue citing the `run_id`, specific phoneme/sign/tablet ID, and counter-evidence (epigraphic citation, oral tradition counterexample, or methodological confound). Confirmed errors are appended to `RUN_LEDGER.md` without deleting prior history.
