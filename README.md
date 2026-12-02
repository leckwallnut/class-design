# Class Design

An AI skill that helps a teacher decide what one class should be, then plans it
as a timed run sheet. It is the planning side of
[TeachVault](https://teachvault.vercel.app), a free collection of classroom
games: when a class needs a game, it suggests one of TeachVault's, and when it
doesn't, it says so. TeachVault's [Plan a Class](https://teachvault.vercel.app/plan-a-class)
page shows how it works, with the install request and an example request to copy.

## What it does

Teachers answer a few numbered questions instead of writing a lesson brief:

1. What are you starting from: a topic, a text, a skill, or nothing fixed?
2. By the end of the class, what should be different about the students?
3. Who's in the room: age, class size and level?

From those answers the skill chooses the kind of class (a discussion, a recall
game, a reading class, a short explanation, skill practice or a speaking class)
and says why in one line. It proposes the one thing at the centre of the class,
offers three ways to run it with the plainest first, and writes the run sheet:
minutes down the side, who does what with whom, and one line for what the
teacher does.

Every choice rests on classroom research
([research.md](class-design/references/research.md)), but teachers get the plain
reason, not citations, unless they ask why.

A run sheet the skill made for a literature class:

```text
CLASS RUN SHEET — The Tell-Tale Heart: why does he confess?
Text · Teens · 32 students · 50 minutes

0-4     Set the question
        On the board: "He got away with it. Why does he confess?"
        Teacher: read it out once. No discussion yet.

4-20    Read alone, with the guide
        1. What does he say proves he isn't mad?
        2. What does he do every night for a week, and why?
        3. Why is he so sure the body is safely hidden?
        4. What does he hear while the police sit with him? Is it real?
        5. Why does he confess? Use one line from the story.
        Teacher: read too. Question 5 is for fast finishers to go deep on.

20-33   Pairs, then fours
        Compare answers to 5. Agree on the best line from the story.
        Teacher: walk. Note two groups that chose different lines.

33-44   Whole class
        The two groups read their lines.
        "What makes you say that?" "Who reads it differently?"
        Teacher: ask, wait five seconds, take two answers, move on.

44-50   Close
        One line from the story that answers the question, and why.
        Teacher: collect these. They are your next lesson.

If time runs short: cut question 3 from the guide. Never the close.
```

## Install

**Download:** [class-design.zip](https://github.com/leckwallnut/class-design/releases/latest/download/class-design.zip)
from the [latest release](https://github.com/leckwallnut/class-design/releases/latest).
Unzip it. You get one folder, `class-design`, with `SKILL.md` at its root.

Copy that whole folder into your assistant's personal skills folder, keeping its
name and everything inside it:

| Assistant | Personal skills folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` (on Windows, `C:\Users\<your-name>\.claude\skills\`) |
| Codex | `~/.codex/skills/` (on Windows, `C:\Users\<your-name>\.codex\skills\`) |
| Other assistants that support [Agent Skills](https://agentskills.io) | See that assistant's documentation for its skills folder |

Afterwards `SKILL.md` must sit directly inside `class-design`. Start a new chat
or restart the assistant, then ask: "Which skills can you use?" The list should
include `class-design`.

You can also ask your assistant to install it for you:

```text
Please install the Class Design skill from https://github.com/leckwallnut/class-design

The skill is the folder class-design in that repository. Copy that whole folder, keeping its name and everything inside it, into your personal skills folder so I can use it in every project. Do not change any files. Then tell me where you put it, and check that you can see a skill named class-design.
```

## Use it

Ask for the skill by name, in whatever form your assistant uses: `/class-design`
in Claude Code, `$class-design` in Codex, or plain words ("Use the Class Design
skill") anywhere else. For example:

```text
Use the Class Design skill (class-design) to help me plan my next class.
```

It asks one short question at a time, mostly as numbered choices. Anything you
tell it up front (the class, the length, the topic) it won't ask again:

```text
Use the Class Design skill to plan tomorrow's class: Year 8 science, 30 students, 50 minutes. We're starting the ecosystems unit and I'm not sure what the first class should be.
```

If your assistant has no skills feature, open the unzipped folder as its working
folder and paste `Read ./class-design/SKILL.md and use that skill for this task.`
before your request.

## What is inside

| Resource | Where |
| --- | --- |
| The skill | [SKILL.md](class-design/SKILL.md) |
| Ways to run each kind of class | [shapes.md](class-design/references/shapes.md) |
| Minute-by-minute patterns and exit lines | [patterns.md](class-design/references/patterns.md) |
| What changes with age, class size and level | [the-class.md](class-design/references/the-class.md) |
| Writing discussion statements and speaking prompts | [statements-and-prompts.md](class-design/references/statements-and-prompts.md) |
| The research behind each choice | [research.md](class-design/references/research.md) |
| TeachVault's 22 games, sorted by kind of class | [teachvault-games.md](class-design/references/teachvault-games.md) |

## Good to know

- It plans one class at a time and ends with a run sheet. It doesn't make
  worksheets, slides or games. For slides, see TeachVault's
  [slide styles](https://teachvault.vercel.app/slide-styles).
- It often recommends no game and nothing on screen. That is on purpose: a game
  is suggested only when playing it is the learning itself.
- The skill is assistant-neutral: it is a standard `SKILL.md` folder, and the
  instructions name no particular tool. It was built with Claude and tested by
  walking sample classes through it, not yet with teachers or in other
  assistants.
- The game list was taken from TeachVault in December 2026. Newer games are on
  [the site](https://teachvault.vercel.app/games).

## License

[CC BY-NC 4.0](LICENSE): free to share and adapt with credit, not for commercial
use.
