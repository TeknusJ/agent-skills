# Agent Skills

A small collection of reusable skills for AI agents, distilled from real project-management and research workflows. Each skill is a plain-markdown `SKILL.md` playbook: drop it into your agent's skill library (Claude, or any harness that reads markdown skills) and it shapes how the agent handles that class of work.

These came out of a simple observation: agents fail in predictable ways — research that runs to exhaustion, background drafts presented as decisions, job postings treated as live because an aggregator said so, workbook edits that silently break validations. Each skill here is the written-down fix for one of those failure modes.

## The skills

| Skill | What it fixes |
|---|---|
| [bounded_research_digs](skills/bounded_research_digs/SKILL.md) | Long research runs with no lead list, time box, or checkpoint. Agree the bounds first, stop at the wall, report, and start a new round only on a fresh go-ahead. |
| [plain_language_scoping](skills/plain_language_scoping/SKILL.md) | Scoping new builds in jargon. Plain language first, six short questions max, shorthand answer choices, confirm the plan before building. |
| [background_material_labelling](skills/background_material_labelling/SKILL.md) | Background-prepared drafts presented without provenance. Label origin and sent/unsent status up front, every time. |
| [job_posting_liveness_verification](skills/job_posting_liveness_verification/SKILL.md) | Building application packs for dead postings. Verify on the employer's own careers page; aggregators are leads, not proof. |
| [meeting_follow_up_supplied_transcript_check](skills/meeting_follow_up_supplied_transcript_check/SKILL.md) | Answering from stale meeting summaries when a newer transcript was supplied. Identify the governing transcript, read every part before claiming an absence. |
| [documents_workbook_preservation](skills/documents_workbook_preservation/SKILL.md) | Spreadsheet styling edits that silently rewrite validations and array formulas. Prove preservation at package level before claiming only styling changed. |
| [usage_reset_tracker_verification](skills/usage_reset_tracker_verification/SKILL.md) | Usage/reset trackers seeded from stale memory. Verify live or from a current screenshot, and label anything inferred as inferred. |

## Using them

Copy any `skills/<name>/SKILL.md` into your agent's skills directory, or paste its contents into a system prompt / project instructions. The skills are harness-agnostic: they describe behavior, not tool calls.

## License

MIT — see [LICENSE](LICENSE). Use them, fork them, improve them.
