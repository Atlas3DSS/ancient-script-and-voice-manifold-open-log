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

## 5. Finite-Channel Information-Theoretic Bounds (Local Chart Only)

Consent, sovereignty, and the right to refuse inclusion or be forgotten are binding governance rules enforced across all Atlas repositories. Independently of governance policy, finite archival and statistical channels obey standard information-theoretic identifiability bounds on what a downstream estimator can recover from an observed corpus $Y$. These bounds apply strictly to the explicit finite linguistic and acoustic channels specified below.

### 5.1 Formal Finite-Channel Grounding

Let a finite target signal (corpus, script, or acoustic feature subspace) occupy $S \subset \mathcal{H}$, let $Y$ denote the observed archival or training channel, and let $Z = f(Y)$ denote any downstream estimator, interpolation, or reconstruction computed solely from $Y$:

1. **Data Processing Inequality (Cover and Thomas):** For any Markov chain $S \to Y \to Z$,
   $$I(S; Z) \le I(S; Y).$$
   If the channel retains zero mutual information about $S$ ($I(S; Y) = 0$), then $I(S; Z) = 0$ for every deterministic or randomized post-processor $f$. Post-processing cannot create mutual information that was not present in $Y$.
2. **Rank-Deficient Projection and Nullspace Collapse:** A linear observation map $\Pi: \mathcal{H} \to S^\perp$ with $S \subseteq \ker(\Pi)$ is non-injective: distinct states in $S$ map to the same equivalence fiber $y + \ker(\Pi)$ and cannot be inverted from $\Pi(x)$ alone.
3. **Shannon Rate-Distortion Bound and Fano's Inequality:** At zero transmitted rate ($R = 0$ bits retained about an orthogonal coordinate $S$), minimum achievable squared-error distortion equals the prior variance $D(0) = \mathrm{Var}(S)$, and when $H(S \mid Y) = H(S)$, Fano's inequality bounds any estimator's error probability away from zero.

### 5.2 Empirical Observations on Tested Channels

Four measurements in this archive and companion speech probes instantiate this finite-channel identifiability limit within their tested scopes:

- **Extinct Language Isolates (`Track 27`, Etruscan and Lemnos Stele):** Tyrsenian has zero living acoustic descendants in the speech manifold; genetic acoustic interpolation is disallowed because zero descendant anchors survive. Final-suffix alignment with the Lemnos Stele yielded a statistical null (`p = 0.554`).
- **Undeciphered Scripts (`Track 03`, Linear A):** Pure distributional symbol analysis without external phonetic anchors hits a hard identifiability wall logged as `NOT_KNOWABLE_FROM_DISTRIBUTIONAL_MANIFOLD_ALONE`.
- **Cross-Architecture Representation Nulls (`Track 04`):** Projecting across unaligned latent spaces without shared anchors failed Mantel alignment (`r_emb = -0.32027`, `p = 0.97403`).
- **Zero-Overlap Acoustic Subspaces (`Atlas Ears v1`, Greek `o_proj` Adapter Knee):** An acoustic encoder trained without a target language's phonetic subspace measured `PER = 0.6047` (`g = 0.6377` on held-out Greek); anchoring explicit coordinates via a `13.52 KB` rank-1 `o_proj` adapter reduced error to `PER = 0.3003` (`g = 0.8527`, `0.0` drift on English).

## 6. Normative Archival Governance Stance (Non-PVF Policy, Separate from Section 5)

The statements below are **normative project governance commitments**, not mathematical theorems or empirical claims:

- **Right to refuse is absolute:** No person, community, or custodian is obligated to contribute to any dataset, graph, or model. Unilateral inclusion and unauthorized synthesis remain strictly prohibited under Sections 1–2.
- **Scoped open-archival consequence:** Within this repository's linguistic and acoustic archive, choosing not to record or share an empirical anchor means downstream open-weight models trained only on public corpora will not be able to reconstruct that withheld material from public statistical priors alone.
- **Bounded scope (no universalist claim):** Section 5's information-theoretic bounds are scoped strictly to the explicit finite linguistic, epigraphic, and acoustic channels analyzed in this repository; they are not asserted as a universal mathematical law governing interpersonal, corporate, legal, or political institutions.
