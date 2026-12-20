# Samuel De Queiroz

AI consultant based in France, founder of **[Prompt ID](https://prompt-id.com)** (AI training, consulting and change management for businesses).
I also run a small independent, AI-assisted research lab: formal mathematics in Lean 4, formal checks of French tax law, and citizen science on public data.

## Formal mathematics in Lean 4

- **[erdos-938-lean](https://github.com/seryn33/erdos-938-lean)**: Lean formalization of Chan's Theorem 2 and related results on Erdős problem #938, plus an exhaustive search up to 10^24 (554 triples, no new ones). Axioms audited; dependencies and limits stated in the README.
- **[wowii-lean](https://github.com/seryn33/wowii-lean)**: Written on the Wall II conjectures 177, 182 and 183 proved, 392e refuted with a counterexample and an infinite family. Each proof is checked against the official statement.
- **Palomar packages** ([palomar-wowii-177](https://github.com/seryn33/palomar-wowii-177), [182](https://github.com/seryn33/palomar-wowii-182), [183](https://github.com/seryn33/palomar-wowii-183), [392e](https://github.com/seryn33/palomar-wowii-392e), [palomar-life-box55](https://github.com/seryn33/palomar-life-box55), [honeycomb-arrays-lean](https://github.com/seryn33/honeycomb-arrays-lean)): self-contained Challenge/Solution packages backing pull requests to [google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures).

## Consistency audit of the French Tax Code

- **[cgi-lean](https://github.com/seryn33/cgi-lean)**: a consistency audit of cross-references in the Code général des impôts, built from dated LEGI versions. It flags 261 broken or doubtful references. Most Lean statements are decidable checks over extracted tables (`decide`), used as a reproducible, machine-checked audit trail rather than deep theorems. Legal review is pending.

## Citizen science and applied AI tooling

- Exploratory searches on public astronomy data (Gaia, DESI, TESS, Euclid), shared as candidates, not claims, through [Skydex](https://github.com/macrogrants/skydex).
- Prompt ID tools: [frontiere-web](https://github.com/seryn33/frontiere-web) and [motion-studio](https://github.com/seryn33/motion-studio) (agent skills), and [an AI guide for physicians](https://github.com/seryn33/-ia-minute-medecin-site) (French).

## Method and AI transparency

- Work is AI-assisted. Research repositories name the models used and their role.
- Generation and verification are separated: outputs are checked independently (Lean kernel, axiom audits, reruns, literature search) before anything is published.
- No unverified figures; limitations and open dependencies are stated up front.

## Links

[prompt-id.com](https://prompt-id.com) · [ORCID 0009-0003-7113-7784](https://orcid.org/0009-0003-7113-7784) · [X @C137_AI](https://x.com/C137_AI)
