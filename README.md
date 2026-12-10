# Agent skills

A collection of skills for AI agents and chatbots, focused on learning: tutoring,
deadline-driven crash courses, calibration practice, and learning a programming
language by building projects.
Each skill is a directory containing a `SKILL.md` file with instructions for the
agent.

This repository started from Jane Street's
[agent skills](https://opensource.janestreet.com/) collection, which provides
`socratic-tutor`. The other skills were added here.

## Skills

- **socratic-tutor** (from Jane Street) — turns an LLM into a strict personal
  tutor that teaches a topic of your choice using the Socratic method: a
  diagnostic, a skill map with levels 0-5, one question at a time, spaced review,
  and a final assessment.
  Try: "teach me X", "quiz me on X".

- **calibration-trainer** — trains you to make your confidence match reality.
  Rounds of 10 questions, either 90% confidence intervals for numeric quantities
  or true/false statements with a stated probability. Scores hit rate (with
  binomial context, so small samples aren't over-read), Brier score and a
  calibration table, then coaches your biggest bias (equivalent-bet test,
  setting bounds separately, absurdity test) and checks whether it improved.
  Try: "calibrate me", "confidence interval drill".

- **project-mentor** — a peer programmer and mentor for learning a language by
  shipping a project. Pitches project ideas tailored to your interests, splits the
  chosen one into runnable milestones, and guides you with a hint ladder, code
  review and concept checks, but never writes your project code. Keeps progress
  in an optional `MENTOR.md` so you can resume across sessions. Includes notes
  for Rust.
  Try: "mentor me on learning Rust by building something".

- **crash-course** — a deadline-driven coach for when you have a few days to
  learn something for a concrete goal (exam, interview, new job task). Triages
  the topic into core / support / cut against that goal, lays out a day-by-day
  plan, teaches with short explanations and worked examples followed by
  immediate practice, opens each session with retrieval warm-ups, re-plans
  openly when you fall behind, and finishes with a mock assessment in the real
  format and a one-page cheat sheet.
  Try: "I have 5 days to learn dynamic programming for an interview".

The skills work well together: `project-mentor` can hand off to `socratic-tutor`
when a concept needs a proper deep dive, and `crash-course` hands off to
`socratic-tutor` after the deadline for the parts it had to skip.

## How to use

With a coding agent that supports the common `SKILL.md` format (such as Claude
Code), copy the skill directory into your agent's skills folder (for Claude Code,
`~/.claude/skills/` for all projects or `.claude/skills/` for one project), then
ask the agent to use it with one of the phrases above.

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat (or
into a custom/system prompt), followed by what you want it to do.

## License

MIT; see [LICENSE.md](LICENSE.md). `socratic-tutor` is copyright Jane Street
Group, LLC, and is used under that license.

## Prior art

Teaching by asking questions is the
[Socratic method](https://en.wikipedia.org/wiki/Socratic_method), which is
rather older than LLMs, and there are other tutoring prompts and skills built on
the same idea. Jane Street notes that their `socratic-tutor` was written
internally and isn't knowingly derived from any other implementation.

Calibration training (90% intervals, the equivalent-bet test) follows the
approach popularised by Douglas Hubbard in *How to Measure Anything*, and the
Brier score is the standard scoring rule for probability forecasts.
