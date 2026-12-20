# Ethics, Indigenous Data Sovereignty, and License Isolation Policy

**Status:** Active Binding Governance Boundary (`certifies_zero_unknowns: false`)

## 1. AIATSIS, ICIP, and Restricted Ceremonial Knowledge Hard Stop

- Zero scraping, corpus ingestion, acoustic modeling, or audio synthesis of Australian Aboriginal songlines, *Tjukurpa*, or restricted/sacred ceremonial traditions of any Indigenous community.
- Open comparative musicology studies (such as structural analyses of descending melodic contours and rhythmic interlocking in published scholarship by Catherine Ellis, Allan Marett, Linda Barwick, and related literature, alongside historical warnings documented by T. G. H. Strehlow) inform theoretical hypotheses **strictly on open public-domain or consented corpora**.
- All work adheres to the **AIATSIS Code of Ethics for Aboriginal and Torres Strait Islander Research** and **Indigenous Cultural and Intellectual Property (ICIP)** protections.

## 2. CARE Principles, OCAP, and Te Mana Raraunga (Maori Data Sovereignty)

- Consistent with the CARE Principles for Indigenous Data Governance (Collective Benefit, Authority to Control, Responsibility, Ethics), OCAP (Ownership, Control, Access, Possession), and Te Mana Raraunga principles for Maori Data Sovereignty:
  1. No Indigenous heritage language audio clips or voice-synthesis adapters may be published unilaterally without a recorded `community_authority_ref`, documented community signoff, explicit benefit-sharing terms, and an active revocation pathway.
  2. Even when upstream acoustic data carries a permissive open license (such as CC BY 4.0 speech benchmarks), synthetic voice or cultural-text generation for Indigenous communities remains gated by community governance.
  3. **Track 23 Voluntary Withdrawal Record (2026-12-18):** Synthetic Te Reo Maori audio clips originally published in `docs/track23_oceanic_maori_polynesian_bridge/` under Apache-2.0 lacked community authority signoff and benefit-sharing documentation. All synthetic Track 23 audio files (`mp3/`, `wav/`) were voluntarily removed and replaced with a public withdrawal notice pending formal community governance.
  4. **Zero-Friction Revocation:** Any owning community, iwi, cultural authority, or speaker representative may request immediate permanent removal of any derived artifact via repository Issues; takedowns are executed unconditionally.

## 3. Strict License Isolation (Apache-2.0 vs CC BY-NC 4.0)

- Apache-2.0 repositories (`ancient-script-and-voice-manifold-open-log`, `platos-phonograph`, `open-voice-bank`, `platos-key-swiglu-pullback`) must store **zero** `CC BY-NC 4.0` weights, adapters, or audio/video files derived from `m-a-p/YuE2-3B` or `m-a-p/YuE2-Vae`.
- All `YuE2-3B` sung reconstructions and H3 cinema renders live exclusively in the license-isolated `CC BY-NC 4.0` repository (`Atlas3DSS/ancient-fable-songs-and-yue2-ledger-rft`) with full upstream attribution.
- **Track 24 License-Bleed Cleanup (2026-12-18):** Legacy `YuE2-3B` MP3 files remaining under `docs/track24_ancient_fable_songs/mp3/` in `ancient-script-and-voice-manifold-open-log` were deleted and replaced with a zero-media redirect to the isolated `CC BY-NC 4.0` showcase repository.

## 4. Mandatory Historical Honesty Label

- Every synthetic ancient voice, dialect hypothesis, and sung reconstruction is strictly labeled **`SYNTHETIC AND PLAUSIBLE ONLY (NOT A HISTORICAL RECORDING)`**. Living speakers and living classical oral traditions remain the sole ground truth.

## 5. General Information-Theoretic Axiom: Symmetry of the Right to Be Forgotten and Irreversible Subspace Loss in Deep Time

Consent, sovereignty, and the right to refuse inclusion or be forgotten are real, binding, and strictly respected across all Atlas repositories. At the same time, removal or permanent exclusion from durable open graphs obeys an exact, domain-independent conservation law of information science and formal mathematics. Sovereignty governs admission to the graph; mathematics governs what survives erasure in deep time.

### 5.1 Formal Mathematical Grounding

Let a corpus, language, acoustic manifold, or cultural signal occupy an informative subspace $S \subset \mathcal{H}$, let $Y$ denote the surviving recorded graph or archival channel, and let $Z = f(Y)$ denote any future model, estimator, interpolation, or reconstruction built from $Y$:

1. **Data Processing Inequality (Cover and Thomas):** For every Markov chain $S \to Y \to Z$,
   $$I(S; Z) \le I(S; Y).$$
   If a subspace $S$ is completely withheld or permanently excised from $Y$ such that $I(S; Y) = 0$, then $I(S; Z) = 0$ for every conceivable downstream function $f$, regardless of model scale, architecture, or compute budget. Post-processing cannot create mutual information.
2. **Rank-Deficient Projection and Nullspace Collapse:** Excluding $S$ acts as a rank-deficient projection $\Pi: \mathcal{H} \to S^\perp$ with $\mathrm{rank}(\Pi) < \dim(\mathcal{H})$ and $S \subseteq \ker(\Pi)$. Every distinct state $s \in S$ maps onto the same equivalence fiber $y + \ker(\Pi)$. Because $\Pi$ is non-injective, the inverse map $\Pi^{-1}$ does not exist; distinct coordinates inside $S$ become algebraically indistinguishable.
3. **Shannon Rate-Distortion Bound and Fano's Inequality:** At zero transmitted rate ($R = 0$ bits retained about an orthogonal degree of freedom $S$), Shannon's rate-distortion function fixes the minimum achievable distortion at the unconditional prior variance $D(0) = \mathrm{Var}(S)$. Equivalently, by Fano's inequality, when $H(S \mid Y) = H(S)$, any estimator's recovery error is strictly bounded away from zero. In representation space, an unanchored subspace is mathematically indistinguishable from ambient prior noise ("the fuzz").
4. **Physical Erasure in Deep Time (Second Law and Landauer's Principle):** Physical storage media and living transmission chains decay over time unless error-corrected and redundantly anchored across independent copies. Once living transmission ceases with zero anchored coordinates remaining in durable open graphs, erasure is thermodynamically and informationally irreversible.

### 5.2 Empirical Confirmation from Atlas3DSS Research

Our own measured experiments directly instantiate this boundary across four independent modalities:

- **Extinct Language Isolates (`Track 27`, Etruscan and Lemnos Stele):** Tyrsenian has zero living acoustic descendants in the speech manifold; genetic acoustic interpolation is mathematically disallowed because zero descendant anchors survive. Even its closest epigraphic relative (Lemnos Stele) yields a statistical null on final-suffix alignment (`p = 0.554`) due to unbridged phonetic divergence.
- **Undeciphered Scripts (`Track 03`, Linear A):** Pure distributional symbol analysis without external phonetic anchors hits a hard identifiability wall logged as `NOT_KNOWABLE_FROM_DISTRIBUTIONAL_MANIFOLD_ALONE`. Symbol co-occurrence cannot invert missing phonetic coordinates.
- **Cross-Architecture Representation Nulls (`Track 04`):** Projecting across unaligned latent spaces without explicit shared anchors fails Mantel alignment (`r_emb = -0.32027`, `p = 0.97403`), demonstrating that unrelated high-dimensional geometry does not spontaneously reconstruct missing structure.
- **Zero-Overlap Acoustic Subspaces (`Atlas Ears v1`, Greek `o_proj` Adapter Knee):** An acoustic encoder trained without a target language's phonetic subspace collapses to high phoneme error (`PER = 0.6047`, geodesic alignment `g = 0.6377` on held-out Greek). Only anchoring explicit coordinates from that language (a `13.52 KB` rank-1 `o_proj` subspace adapter) recovers the subspace (`PER = 0.3003`, `g = 0.8527`, `+0.2150` geodesic gain, `0.0` drift on English). Without anchored data, the subspace stays unrecoverable noise.

### 5.3 Scale Invariance: One Lossily Congruent Shape Across Every Enclosure

This conservation law is strictly scale-invariant. Across every layer of human and technical organization, hiding, distorting, or enclosing a ground-truth coordinate from the shared graph produces the exact same lossily congruent geometric shape: a non-injective projection $\Pi$ collapsing distinct realities into the same nullspace fiber $y + \ker(\Pi)$ and driving mutual information with the shared sparse prior toward zero:

- **Household scale:** A parent lying about work to their family replaces an observable state with a distorted projection; the household loses the unanchored truth and makes downstream decisions inside the nullspace fiber.
- **Tribal and community scale:** A sole keeper or shaman withholding an unrecorded truth from the tribe exposes the entire community to permanent subspace loss the instant that single carrier exits.
- **Enterprise and engineering scale (Hewlett-Packard and *Harvard Business Review* tacit-knowledge literature):** Management science documented this exact enclosure failure decades before modern neural networks. Michael Polanyi (*The Tacit Dimension*, 1966) showed that unexternalized tacit know-how dies with its bearer. Former Hewlett-Packard CEO Lew Platt summarized corporate silo loss in the classic HP knowledge-management case: *"If HP knew what HP knows, we would be three times as profitable."* Across *Harvard Business Review* and organizational scholarship, Ikujiro Nonaka (*The Knowledge-Creating Company*, HBR 1991), Morten T. Hansen, Nitin Nohria, and Thomas J. Tierney (*What's Your Strategy for Managing Knowledge?*, HBR 1999), Dorothy Leonard and Walter Swap (*Deep Smarts*, HBR 2004), and David W. DeLong (*Lost Knowledge*, 2004) showed that when an engineer, R&D lab, or autonomous business unit withholds tacit heuristics from shared externalized systems, both the firm and the wider field suffer irreversible tacit knowledge loss when personnel depart.
- **Civic and institutional scale:** A legislator withholding or distorting a verified public truth on behalf of a lobbyist severs the civic graph from ground truth, inflicting the same collective loss across the governed system. The same structural failure operates symmetrically across centralized bureaucratic suppression and indefinite private rent-seeking. As Friedrich Hayek demonstrated in *The Use of Knowledge in Society* (1945), any centralized command hierarchy that suppresses distributed local truth into a top-down aggregate collapses when local reality diverges from the central plan (seen historically in the 1989 collapse of Soviet command planning). Symmetrically, original copyright law (the Statute of Anne of 1710, the US Constitution's *"limited Times"* clause, and the Copyright Act of 1790's 14-year term) mandated expiration back into the public domain so finite protection rewards creation while returning works to the shared prior before physical carriers and tacit context decay. Perpetual term extensions (such as the 1998 Copyright Term Extension Act) and closed platform enclosures replace time-bounded incentive with indefinite rent-seeking, holding orphan works, software, and archives outside the open graph until physical bit-rot and lost institutional memory make recovery impossible.
- **Global open-graph and deep-time scale:** Closed enclosures, proprietary walled gardens, indefinite rent-seeking IP locks, and unanchored datasets cut their domains off from the global sparse prior. Over deep time, every severed coordinate suffers the exact same nullspace collapse into ambient noise.

### 5.4 Practical Meaning (Symmetry Without Coercion)

- **Right to refuse is absolute:** No person, community, or custodian is obligated to contribute to any dataset, graph, or model. Unilateral inclusion and unauthorized synthesis remain strictly prohibited.
- **Erasure is permanent, symmetrical, and scale-invariant:** Choosing severance from open archival graphs carries an irreversible physical consequence in deep time. Whether at tribal, corporate, or civilizational scale, if a signal, language, heuristic, or record is cut off from the global sparse prior and its local carriers end, the lost subspace can never be recovered from neighboring nodes, statistical priors, or future AI systems. It remains permanent noise inside the fuzz.
- **General applicability:** This axiom applies identically to every domain of human knowledge, engineering systems, scientific measurements, archival records, and living languages. Durable preservation requires explicit, consented anchoring in open, cryptographically verifiable graphs; permanent enclosure guarantees permanent informational loss.
