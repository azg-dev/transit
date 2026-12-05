# Reference pin

Fork of yesid-dev/transit (MIT), kept as a reference for agent-workflow practices (AGENTS.md, GLOSSARY.md, rules as tests). Not a base for new work.

- Upstream commit: f64855587cd88ae589e307fbb17d8d1a38073315 (2026-12-05)
- Stars at pin time: 13 (under the 100-star reuse threshold, so ideas are re-implemented, not copied)
- Source post: https://www.reddit.com/r/ChatGPTCoding/s/BcxiY6GnoL (self-reported)
- Supply-chain check, static read only, nothing installed or run: no postinstall hooks, lockfile resolves from github.com tarballs and the bun registry, CI actions pinned by SHA. CI-only scripts download tools (gitleaks, lychee, a browser toolchain); review before running them.
- Derived work: azjhf-dev/deepseek-harness branch build/best-of-both
