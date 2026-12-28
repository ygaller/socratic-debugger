# socratic-debugger

An agent skill that helps you solve a bug yourself instead of solving it for you.

Give it what you would normally give an LLM to fix: an alert link, a log, a stack
trace, a ticket or a description. It then:

1. **Investigates privately** and keeps the answer to itself.
2. **Maps 4-10 areas of expertise** this bug needs, each with a target level.
3. **Asks 3-5 questions** to see what you already know.
4. **Guides you to the root cause**, one question at a time, filling gaps only when
   the bug needs them.
5. **Lets you decide the fix.** It can do the typing, but only when you say what to
   change and where.
6. **Debriefs** with your progress and weakest areas.

Its diagnosis can be wrong. If new evidence changes it, it tells you what changed and
why, and you pursue the new direction together.

## Install

Copy the `socratic-debugger` directory into your agent's skills folder. For Claude Code:

```sh
git clone https://github.com/ygaller/socratic-debugger.git
mkdir -p ~/.claude/skills
cp -R socratic-debugger/socratic-debugger ~/.claude/skills/
```

It should also work with other agents that support `SKILL.md`, though it has only been
tested with Claude Code. The agent needs access to your code and logs.

## Use

```
Guide me through this bug so I can solve it myself: basic plan customers sometimes
get quoted below list price with no coupon. The log is in logs/app.log.
```

A plain "fix this bug" is handled normally, without the skill.

| Say | To |
|---|---|
| `show progress` | see your skill map |
| `harder` / `easier` | adjust difficulty |
| `hint` | get a small nudge |
| `just tell me` | get the answer to the current question only |
| `just fix it` | end the session and have the agent fix the bug |
| `save state` / `resume from:` | continue in another session |

The agent is told not to reveal the cause, but its tool output may be visible in your
client. Avoid expanding it if you don't want spoilers.

## Credit

Adapted from [socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor)
by Jane Street, which provides the Socratic method, skill map and evaluation rules.
This project is not affiliated with or endorsed by Jane Street.

## License

[MIT](LICENSE)
