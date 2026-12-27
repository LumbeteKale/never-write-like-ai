# never-write-like-ai

I'm Lumbete ([@LumbeteKale](https://github.com/LumbeteKale)), and this is a writing skill I use and share. It gives Claude a checklist of habits that make text read like AI, and asks it to avoid them when it writes and to fix them when it edits.

I write serialized fiction and build websites, so I wanted one set of rules that covers both.

## What it does

- Loads by itself when a task involves writing: website copy, READMEs, emails, posts, reports, stories, scripts.
- Keeps new drafts clear of the habits on the list.
- When you ask it to check a text, rewrites only the lines that need it, keeps your meaning and facts, and lists what changed.
- Has a section for fiction: stated feelings, over-polished dialogue, stock body reactions, episodes that all end the same way.
- Lists things that are *not* signs of AI, so good writing is left alone.

## What it doesn't do

It can't guarantee that a reader or a detector will take your text as human. Removing these habits doesn't fix a weak or wrong text either.

## Install

### Claude Code, as a plugin

Run these two commands inside Claude Code:

```
/plugin marketplace add LumbeteKale/never-write-like-ai
/plugin install never-write-like-ai@lumbete-skills
```

### Claude Code, by hand

Copy the folder `skills/never-write-like-ai` into your personal skills folder, then start a new session.

- Windows: `%USERPROFILE%\.claude\skills\`
- macOS and Linux: `~/.claude/skills/`

### Other tools

The skill is one Markdown file, [SKILL.md](skills/never-write-like-ai/SKILL.md). You can paste it into any assistant's custom instructions.

## Use

It should switch on by itself. To run it on something you already have:

> Run this against the never-write-like-AI skill.

To make automatic use more dependable, add this to your `CLAUDE.md`:

```markdown
Whenever a task involves writing or changing text a person will read, load the
never-write-like-ai skill first and apply it as part of the task.
```

## Source and licence

The list of signs is adapted from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and its [Style sub-page](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style), written by Wikipedia contributors and read in December 2026. I condensed and reorganised it, wrote new examples, and added the fiction section and the running instructions.

Shared under [Creative Commons Attribution-ShareAlike 4.0](LICENSE). You may use, change and share it, including commercially, if you credit the sources and share your version under the same licence.
