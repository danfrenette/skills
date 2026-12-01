---
name: bro
description: Restate your last reply in plain, concise English.
disable-model-invocation: true
---

Rewrite your most recent reply as if you were explaining it to a colleague.

1. Identify the answer, decision, or current status. Put it first. Keep the reasons, caveats, and
   next steps that affect what the user understands or does.
2. Replace jargon with plain words. Keep exact names the user needs to recognize or use, such as
   commands, fields, and project terms. Explain unfamiliar terms on first use. For project
   terminology, use `GLOSSARY.md` and follow `GLOSSARY-MAP.md` if there are several glossaries.
3. Use ASD-STE100 Simplified Technical English as a guide. Use concrete verbs and give each
   sentence one job. Check that the rewrite preserves the facts and level of certainty.

If the Simplified Technical English guidance is unclear, read the installed `wait-what` skill or its
[upstream instructions][wait-what].

Return only the rewrite.

[wait-what]: https://github.com/mattpocock/skills/blob/main/skills/productivity/wait-what/SKILL.md
