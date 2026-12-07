# English lessons from my own mistakes

A personal project: an AI coach logs the mistakes in my everyday written English, and the log becomes a short course aimed at exactly those mistakes. I am a native Italian speaker; the goal is to move my written English from B2+ to C1 ([mission](MISSION.md)).

## How it works

1. **Live coaching**: while I work with Claude Code, a light coaching mode flags teachable mistakes in my messages and logs every one (a personal skill, `en-fb`). The log quotes real work chats, so it stays private.
2. **Diagnostic**: once a month the log becomes a report. Its public version, in [diagnostics/](diagnostics/), has the level estimate, counts by family and made-up examples only.
3. **Lessons**: the diagnostic feeds a teaching workspace run with the `teach` skill (from [mattpocock/skills](https://github.com/mattpocock/skills), MIT licence): short HTML lessons with quizzes, cheat sheets and learning records, planned in [PLAN.md](PLAN.md).
4. **Loop**: a rule counts as learned when its mistake stops appearing in the log, not when its quiz is passed. The next diagnostic shows whether it did.

## Contents

| ID | Path | What |
|---|---|---|
| 1 | [MISSION.md](MISSION.md) | Why, what success looks like, what is out of scope |
| 2 | [diagnostics/](diagnostics/) | Monthly level estimates and mistake counts |
| 3 | [PLAN.md](PLAN.md) | The lesson plan |
| 4 | `lessons/` | One HTML page per lesson |
| 5 | `reference/` | Cheat sheets distilled from the lessons |
| 6 | [learning-records/](learning-records/) | What has been learned, and the evidence |
| 7 | [RESOURCES.md](RESOURCES.md) | Trusted sources and communities |
| 8 | [NOTES.md](NOTES.md) | Teaching preferences |

## Privacy

Nothing here comes from the private log verbatim: examples are invented to show each pattern, and counts are aggregates.
