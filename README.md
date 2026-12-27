# Claude workbench

Skills, guides, and small projects I've built while working with Claude as a writer.

I'm Joe Garvin, a writer and content strategist. My work is at [joegarvin.com](https://joegarvin.com).

## Guides

- [Avoiding AI writing](https://joe-garvin.github.io/claude-workbench/avoid-ai-writing.html). A reference on what makes writing sound machine-made, how detection works, and how to edit it out. The source notes are in [guides/avoiding-ai-writing](guides/avoiding-ai-writing).
- [UI craft](guides/ui-craft.md). The rules I give Claude when it builds web pages and artifacts, so they look chosen by a person rather than generated: fonts, banned stock styles, color and contrast, type, motion and gestures, and a review checklist. The [ui-craft skill](skills/ui-craft) carries the same rules for Claude to load.
- [Knowledge base agent guide](guides/knowledge-base-agent-guide.md). How to build a Claude Code agent that researches a topic, judges its sources, and builds a body of notes over time.
- [Automated book notes](https://gist.github.com/joe-garvin/81b9332bdbf1adce95bf23dc1f90147f). A tutorial for turning a book file into structured notes with Claude, NotebookLM, and Obsidian.
- [Weekly music digest](https://gist.github.com/joe-garvin/1b57111a07c22b42a71ecb81473d7852). The design behind the music-discovery-digest skill.
- [Building a visual taste profile](https://gist.github.com/joe-garvin/f6c2eb118eaf84ebce4f3842e92ee215). How to build a written profile of what you like in pictures, from images you've already saved, and use it to steer code drawings and image models.
- [Using one Claude project to design the interface for another](https://gist.github.com/joe-garvin/7a31c38ab2da98aa7608a1a3da3e670b). How one Claude Code project made a music app's interface for another, with a shared notes folder, image-model mockups and code.
- [Teaching Claude your music production taste](https://gist.github.com/joe-garvin/5439cc92d8977604f8b21be5563035e6). How to read your own projects, rate your tracks, measure them against reference records, and write a recipe Claude follows when it builds.
- [Building a searchable index of your samples](https://gist.github.com/joe-garvin/1a6f16f9fb141ace05ba232238532130). How Claude Code can measure and tag a large sample library and build a local page for searching it in plain words.
- [Seeding a Pinterest account from your taste notes](https://gist.github.com/joe-garvin/a00c8e409bc2e8893d79198e7947eb00). How Claude Code filled a new Pinterest account from written notes about what I like, and how sorting pins into Yes and No improves the boards.
- [Searchable archive from recorded talks](https://gist.github.com/joe-garvin/3fe2709eed6604038321168ea285f9f6). How to turn a pile of recorded talks into a plain-text archive you can search, with transcripts, summaries and readable versions.

The AI writing guide leans on other people's work, credited in the guide. One skill I use every day and didn't write is Conor Bronsdon's [avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing).

## Skills

Each skill is a folder with a `SKILL.md` that tells Claude when to use it and how. Some carry reference files, templates, and worked examples.

| Skill | What it does |
|---|---|
| [client-writing-outline](skills/client-writing-outline) | Builds a structured outline for a client deliverable, so the content plan can be reviewed before any drafting. |
| [conversation-handoff](skills/conversation-handoff) | Writes a handoff note at the end of a session, so the work can continue in a new chat. |
| [github-push](skills/github-push) | Saves a summary of the current conversation to a private notes repo, filed by project, area, resource, or archive. |
| [meeting-debrief](skills/meeting-debrief) | Turns a raw meeting transcript into a debrief: what was decided, what's open, and what I need to do. |
| [music-discovery-digest](skills/music-discovery-digest) | Runs a weekly new-music digest: pulls from several sources, scores releases against a taste profile, and publishes a page. |
| [prompt-optimizer](skills/prompt-optimizer) | Compresses a long, wandering brain-dump into a short prompt that's ready to run. |
| [skill-refiner](skills/skill-refiner) | Audits a skill that has outgrown one file and restructures it into references, templates, and examples. |
| [style-comparison](skills/style-comparison) | Compares Claude's first draft with my finished version, works out what I changed and why, and logs the principles for next time. |
| [ui-craft](skills/ui-craft) | Applies a set of design rules whenever Claude builds a web page or artifact, so it looks chosen by a person rather than generated. Comes with the research behind the rules and before-and-after notes. |
| [writing-gists](skills/writing-gists) | Turns what happened across a Claude Code project or session into public how-to gists: finds the reusable methods, proposes a list, drafts for outsiders, and publishes only on your OK. |
| [zinsser-writing](skills/zinsser-writing) | Reads a draft against the craft principles in William Zinsser's *On Writing Well* and reports what to cut, tighten, and restructure. |

Several are written around my own setup (an Obsidian vault, a notes repo, my name). To use one, add the folder to Claude as a skill, then read the file and change the names and paths to yours.

## Projects

- [Listening notes](https://joe-garvin.github.io/claude-workbench/listening-notes/). The pages the music digest skill publishes each week.
- [Working drawings](https://joe-garvin.github.io/claude-workbench/art/). Generative pictures I've made with code, written in JavaScript.
- [Tour de France 2026 tracker](https://joe-garvin.github.io/claude-workbench/tdf-2026/). A dashboard of standings, stage results, and watch times that refreshed itself during the race. The scraper and its tests are in [docs/tdf-2026/scraper](docs/tdf-2026/scraper).
