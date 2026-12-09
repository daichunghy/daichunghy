# Đái Chung Hy

I build open-source tools in Vietnam for everyday work: evaluating AI agents,
editing spreadsheets with a review step, and keeping screens private.

## Start here

| If you want to… | Project | First step |
| --- | --- | --- |
| Evaluate an AI agent on Vietnamese purchase approvals or warehouse handoffs | [VN-SME-Bench](https://github.com/daichunghy/vn-sme-bench) | [Compare two offline agents (no API key)](https://github.com/daichunghy/vn-sme-bench#quickstart-catch-a-bad-agent-before-rollout) |
| See what an agent would change in a spreadsheet before it writes | [OpenSheet-AI](https://github.com/daichunghy/opensheet-ai) | [Preview a bundled workbook change](https://github.com/daichunghy/opensheet-ai#install-from-npm) |
| Hide your screen when you look away or leave your desk | [Glance](https://github.com/daichunghy/Glance) | [Check downloads and platform limitations](https://github.com/daichunghy/Glance#get-glance) |
| Check issue links, test evidence, and approvals before PR review | [PatchGate](https://github.com/daichunghy/patchgate) | [Run a local check](https://github.com/daichunghy/patchgate#try-it-locally) |

## Selected upstream contributions

- [Pyrite #1794](https://github.com/pyrite-wiki/pyrite/pull/1794) — Fixed inconsistent index-confirm outcomes across CLI, MCP, and REST when a knowledge-base folder or file is unreadable, and made whitespace-only KB names fail before sync.
- [Musical Match Saga #388](https://github.com/hannahro15/Musical-Match-Saga/pull/388) — Restored nine automated accessibility checks for the home screen, game screen, and modals after accessible-name fixes, removing skipped checks.
- [gojq #347](https://github.com/itchyny/gojq/pull/347) — Prevented stack overflows from circular module imports by returning a compile error, while preserving valid shared imports.

## Vietnamese design references

- [Vietnam Brand Design Systems](https://github.com/daichunghy/vietnam-brand-design-systems) collects brand palettes, typography, and design tokens. [Preview the gallery locally](https://github.com/daichunghy/vietnam-brand-design-systems/tree/main/gallery).
- [Vietnamese Traditional Colors and Patterns](https://github.com/daichunghy/vietnamese-traditional-colors-patterns) documents references from Đông Hồ prints, lacquerware, ceramics, textiles, and motifs. [Browse the gallery source](https://github.com/daichunghy/vietnamese-traditional-colors-patterns/tree/main/gallery).

If you run into a problem, open an issue in the relevant repo with what you tried
and what you expected to happen.
