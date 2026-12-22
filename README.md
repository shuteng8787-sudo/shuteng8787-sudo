# VerityLab

Neutral, open-source, provenance-hashed infrastructure for AI agents: live ground-truth pricing data, low-false-positive MCP / `SKILL.md` security & AX auditing, and zero-dependency deterministic verifiers.

- **Repository:** [shuteng8787-sudo/veritylab](https://github.com/shuteng8787-sudo/veritylab)
- **Live Site:** [shuteng8787-sudo.github.io/veritylab](https://shuteng8787-sudo.github.io/veritylab/)

## Focus Areas

| Pillar | Live View | Summary |
| :--- | :--- | :--- |
| **Live Ground-Truth Registry** | [/truth/](https://shuteng8787-sudo.github.io/veritylab/truth/) | SHA-256 provenance-hashed pricing & context limits across major AI providers, with anomaly guards and diff logs. |
| **Trust & AX Oracle** | [/trust/](https://shuteng8787-sudo.github.io/veritylab/trust/) | Low-false-positive MCP / `SKILL.md` scanning, `name@version` Rug-Pull drift detection, AX token scoring, and SVG badges. |
| **`@veritylab/agent-verify`** | [/verify/](https://shuteng8787-sudo.github.io/veritylab/verify/) | Zero-dependency CLI, stdio MCP server, and `SKILL.md` verifier returning compact JSON with actionable `fix_hint` guidance. |

## Principles

- **Zero telemetry, zero lock-in, MIT licensed.**
- **Verifiable & reproducible:** deterministic checks, provenance hashes, and evidence-backed findings.
- **Agent Experience (AX) native:** concise outputs built to minimize token waste and retry loops.

*Note: `genesis-framework` is preserved as an archived early experiment superseded by VerityLab.*