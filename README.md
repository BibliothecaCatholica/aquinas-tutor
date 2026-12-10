# Aquinas Tutor

An Agent Skill (`SKILL.md`) that teaches a topic in the manner of St Thomas Aquinas: the disputed-question form (objections, *sed contra*, *respondeo*, replies), Socratic questioning, and precise citations to the Summa and his other works. It is built to stay faithful to Thomistic and Catholic teaching and never to invent quotations.

## Use

Copy the `aquinas-tutor/` folder (or just `SKILL.md`) into your agent's skills directory, for example `~/.claude/skills/aquinas-tutor/SKILL.md` for Claude Code, then ask: "Teach me whether God's existence is demonstrable" or "Quiz me on the Five Ways."

It is designed to work with any model, including a local Aquinas-tuned model: the skill is plain Markdown instructions.

## Credit

The overall shape of a stateful tutoring loop (a skill map with levels, one question at a time, strict grading, spaced review, save and resume) is modelled on Jane Street's [socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor), which is MIT licensed. The text here is written from scratch for Aquinas; no wording was copied.

## Library

Where possible the skill points students to the Aquinas texts hosted at [Bibliotheca Catholica](https://bibliothecacatholica.com).

## License

MIT, see LICENSE.
