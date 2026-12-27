# never-write-like-ai

I'm Lumbete ([@LumbeteKale](https://github.com/LumbeteKale)), and this is a writing skill I use and share. It gives an AI assistant a checklist of habits that make text read like AI, and asks it to avoid them when it writes and to fix them when it edits.

I write serialized fiction and build websites, so I wanted one set of rules that covers both.

## What it does

- Loads by itself, in tools that support skills, when a task involves writing: website copy, READMEs, emails, posts, reports, stories, scripts.
- Keeps new drafts clear of the habits on the list.
- When you ask it to check a text, rewrites only the lines that need it, keeps your meaning and facts, and lists what changed.
- Has a section for fiction: stated feelings, over-polished dialogue, stock body reactions, episodes that all end the same way.
- Lists things that are *not* signs of AI, so good writing is left alone.

## What it doesn't do

It can't guarantee that a reader or a detector will take your text as human. Removing these habits doesn't fix a weak or wrong text either.

## Install

The skill is a standard `SKILL.md` folder. Pick your tool.

### Claude Code

Run these two commands inside Claude Code:

```
/plugin marketplace add LumbeteKale/never-write-like-ai
/plugin install never-write-like-ai@lumbete-skills
```

### Codex, Cursor, Gemini CLI, GitHub Copilot and others

With a recent [GitHub CLI](https://cli.github.com/) (`gh skill` is still in preview), run the line for your tool:

```
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent codex --scope user
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent cursor --scope user
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent gemini-cli --scope user
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent github-copilot --scope user
```

`gh skill install --help` lists the other supported agents.

### By hand

Copy the folder `skills/never-write-like-ai` to your tool's skills folder, then start a new session.

| Tool | Personal skills folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex, Cursor, Gemini CLI | `~/.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` |

On Windows, `~` is `%USERPROFILE%`.

### ChatGPT, Gemini, and anything without skills

These can't load the skill by themselves, so give them the rules directly:

- **Short version:** paste [prompts/short.txt](prompts/short.txt) into custom instructions or saved preferences. It fits in 1,500 characters.
- **Full version:** add [SKILL.md](skills/never-write-like-ai/SKILL.md) to a project's or custom assistant's files, or attach it to a chat, and say "Follow this when you write for me."

## Use

In tools with skills it should switch on by itself. To run it on something you already have:

> Run this against the never-write-like-AI skill.

To make automatic use more dependable, add this to the instructions file your tool reads (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md` and so on):

```markdown
Whenever a task involves writing or changing text a person will read, load the
never-write-like-ai skill first and apply it as part of the task.
```

## Source and licence

The list of signs is adapted from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and its [Style sub-page](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style), written by Wikipedia contributors and read in December 2026. I condensed and reorganised it, wrote new examples, and added the fiction section and the running instructions.

Shared under [Creative Commons Attribution-ShareAlike 4.0](LICENSE). You may use, change and share it, including commercially, if you credit the sources and share your version under the same licence.
