# Human Ear Falsification Log — Track 06 (Old & Middle Dutch v1)

## Audit Entry 1 (2026-12-18 UTC)
- **Reviewer:** Native Dutch speaker (anonymous local reviewer; regional familiarity with spoken dialectal *Van den vos Reynaerde* tradition)
- **Target Clip:** `d02_vos_reynaerde` (*Van den vos Reynaerde*, lines 1-6, c. 1260 CE, East Flemish Middle Dutch)
- **Score / Verdict:** `3/10` (`PARTIAL / PHONOLOGICAL_DRIFT`)
- **Verbatim Critique:** *"it talks like it's german, not dutch — so let's say 3 for Van den vos Reynaerde"*
- **Root Cause Verified in Code:** Stock `Qwen/Qwen3-TTS-12Hz-1.7B-Base` supports only 10 native text frontends (`English, Spanish, French, German, Italian, Portuguese, Russian, Chinese, Japanese, Korean`); Dutch is absent. Passing Middle Dutch through `language="German"` caused German grapheme-to-phoneme & prosodic bleed despite the `nl_nl` acoustic vector.
- **Next Action:** Logged verbatim without hiding the failure; launching Track 06 v2 with a real trained Rank-8 Local Dutch Flat-Map LoRA fitted directly on native `google/fleurs nl_nl` audio codec sequences for blind A/B re-audition.
