# Third-party skills

Copied from public GitHub repos (shallow clones taken 2026-11-29). Each row pins the upstream commit the copy was taken from, so it can be diffed against upstream. Only text and code files were copied, mostly under 500 KB (images, video and other large assets left out). The copies have not been reviewed or run.

| Skills in `skills/` | Upstream | Commit |
|---|---|---|
| `taste-skill` | Leonxlnx/taste-skill | 952435f63acece7d2fcb4b4d3c1786c1c43603e0 |
| `impeccable` (from `.claude/skills/impeccable`) | pbakaus/impeccable | 89dd7ea1627fa5a68fc528212293fa9e46ee8972 |
| `caveman*`, `cavecrew`, `megacave`, `ultracave`, `lean-build`, `safe-refactor`, `surgical-patch`, `verify-and-stop`, `investigate-first`, `migration` | JuliusBrussee/caveman | 4df9715b97f1e7bfb2d5ca8a25a3a4526a8f977e |
| `last30days` | mvanhorn/last30days-skill | 2107c767942af0e3b15c387f6ef3509179c5e91d |
| `understand*` | Lum1104/Understand-Anything | b232f356446295e4eaa05b9b285e08ce5cd5e8a0 |
| `scrapling` | D4Vinci/Scrapling | 253979906b454e963d85177a94f6423354da010f |
| `stop-slop` | hardikpandya/stop-slop | 8da1f030185bdfe8471220585162991eaeb970e9 |
| `no-ai-slop` | petergyang/no-ai-slop | 000650b156983f5159695b441477f4e63b25dc85 |
| `awesome-design-md` (`SKILL.md` written locally) | VoltAgent/awesome-design-md | fcc70284932276d085f01ef9f83edde90b1258cb |
| `scrapegraph` | ScrapeGraphAI/just-scrape | a3d179ffe2695c5bb7aacffec2c6018d3d9f056e |

## Notes

- Some copied skills contain `hooks/`, `commands/` and `agents/` folders. Those scripts do not run unless a user wires them into their agent settings.
- Not copied: garrytan/gstack and affaan-m/everything-claude-code (large harnesses; to live in a separate repo), the scrapegraph-ai Python library (install with pip).

## External Claude skills

- **MotionSites Web Builder** — [Official install for Claude Code and Claude Desktop](https://github.com/Motionsites-AI/claude-skill/blob/a57e6d245ec4982fd804db5ac38711569bdfd094/README.md#install). Install it directly from MotionSites. This catalog does not bundle the skill, example prompts, or media.
