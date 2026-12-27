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

Find your AI below. Menu names change often; these were checked in December 2026.

| Your AI | Go to |
| --- | --- |
| Claude Code | [Claude Code](#claude-code) |
| Claude (web and desktop app) | [Claude app](#claude-web-and-desktop-app) |
| ChatGPT | [ChatGPT](#chatgpt) |
| Google Gemini (app and web) | [Gemini app](#google-gemini-app) |
| Codex | [Codex](#codex) |
| Cursor | [Cursor](#cursor) |
| Gemini CLI | [Gemini CLI](#gemini-cli) |
| GitHub Copilot | [GitHub Copilot](#github-copilot) |
| Grok, Perplexity, DeepSeek, Le Chat, Meta AI, Microsoft Copilot and any other | [Any other AI](#any-other-ai) |

**Downloads used below**

- [never-write-like-ai.zip](https://github.com/LumbeteKale/never-write-like-ai/raw/main/dist/never-write-like-ai.zip): the skill packaged for upload
- [SKILL.md](https://raw.githubusercontent.com/LumbeteKale/never-write-like-ai/main/skills/never-write-like-ai/SKILL.md): the skill as one file (save the page as `SKILL.md`)
- [short.txt](prompts/short.txt): a short version to paste, under 1,500 characters

The `gh` commands need a recent [GitHub CLI](https://cli.github.com/). `gh skill` is still in preview.

### Claude Code

Run these two commands inside Claude Code:

```
/plugin marketplace add LumbeteKale/never-write-like-ai
/plugin install never-write-like-ai@lumbete-skills
```

Start a new session afterwards.

### Claude web and desktop app

1. Download `never-write-like-ai.zip`. Don't unzip it.
2. Open **Plugins** in the sidebar (or go to claude.ai/plugins), choose **Add**, then **Upload plugin**, and pick the ZIP.
3. If your sidebar shows **Customize** instead, open **Customize > Skills**, choose **+**, then **Create skill**, then **Upload a skill**.
4. Check that the skill is switched on. Code execution must be enabled in your settings. On Team and Enterprise plans an owner has to allow skills.

[Claude's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### ChatGPT

**Business, Enterprise, Healthcare and Edu** (if your workspace allows uploads):

1. Download `never-write-like-ai.zip`.
2. Open **Plugins** in the sidebar, then the **Skills** tab.
3. Choose **Add**, then **Upload from your computer**.

**Free, Plus and Pro**, or if you don't see the upload button:

1. Open [short.txt](prompts/short.txt) and copy all of it.
2. In ChatGPT, open **Settings > Personalization > Custom instructions**, paste it and save.

For the full rules, create a Project and add `SKILL.md` to its files.

[ChatGPT's help page](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

### Google Gemini app

You need to be 18 or over and signed in.

1. Download `SKILL.md` or the ZIP.
2. On gemini.google.com, open **Customize** in the sidebar (under **More** if you don't see it), then **Skills**.
3. Choose **Create**, then **Upload**, and pick the file.
4. Review it and choose **Create**.

If Skills isn't there for your account, paste [short.txt](prompts/short.txt) into Gemini's saved instructions, or at the start of a chat.

[Gemini's help page](https://support.google.com/gemini/answer/17094296)

### Codex

```
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent codex --scope user
```

By hand: copy `skills/never-write-like-ai` to `~/.agents/skills/`.

### Cursor

```
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent cursor --scope user
```

By hand: copy `skills/never-write-like-ai` to `~/.cursor/skills/`.

### Gemini CLI

```
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent gemini-cli --scope user
```

By hand: copy `skills/never-write-like-ai` to `~/.gemini/skills/`.

### GitHub Copilot

```
gh skill install LumbeteKale/never-write-like-ai never-write-like-ai --agent github-copilot --scope user
```

By hand: copy `skills/never-write-like-ai` to `~/.copilot/skills/`.

### Any other AI

For agents such as Windsurf, Cline, OpenCode or Goose, run `gh skill install --help` to find the `--agent` name, then use the same command as above.

For chat assistants without skills (Grok, Perplexity, DeepSeek, Le Chat, Meta AI, Microsoft Copilot and others):

1. Copy all of [short.txt](prompts/short.txt).
2. Paste it into the assistant's custom instructions or personalization setting. If it has none, paste it as your first message.
3. For the full rules, attach `SKILL.md` to the chat and say "Follow this when you write for me."

On Windows, `~` in the folder paths means `%USERPROFILE%`.

## Use

In tools with skills it should switch on by itself. To run it on something you already have:

> Run this against the never-write-like-AI skill.

To make automatic use more dependable in coding tools, add this to the instructions file your tool reads (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md` and so on):

```markdown
Whenever a task involves writing or changing text a person will read, load the
never-write-like-ai skill first and apply it as part of the task.
```

## Source and licence

The list of signs is adapted from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and its [Style sub-page](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style), written by Wikipedia contributors and read in December 2026. I condensed and reorganised it, wrote new examples, and added the fiction section and the running instructions.

Shared under [Creative Commons Attribution-ShareAlike 4.0](LICENSE). You may use, change and share it, including commercially, if you credit the sources and share your version under the same licence.
