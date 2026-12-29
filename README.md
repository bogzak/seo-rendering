# SEO Rendering & Web Vitals

Find when a mobile page loses its offer, what a direct visit can reach, or which interaction needs a closer look. Use an HTML response, captured DOM, design, OpenLinx crawl or performance report. Browser and field checks can run independently.

## Ask for a review

> Compare the mobile product before and after the latest release. Which elements need a click to load? Does the performance report cover that URL? Give the developer a retest.

[Examples](examples/english.md) · [Audit guide](references/rendering.md) · [Browse all SEO skills for Google and Yandex](https://github.com/bogzak/seo-skills)

## Install

Review the [skill instructions](SKILL.md). From your project directory, run the [skills CLI](https://github.com/vercel-labs/skills) for the agents you use.

```sh
npx skills add bogzak/seo-rendering --project --agent codex --agent claude-code
npx skills list --project
```

Open a new session. Use `$seo-rendering` in Codex or `/seo-rendering` in Claude Code.

For a specific version, open the [releases](https://github.com/bogzak/seo-rendering/releases), download `seo-rendering.zip` and verify it against `SHA256SUMS`. Extract the ZIP into an empty folder. Place the entire `seo-rendering` folder in `.agents/skills/` for Codex or `.claude/skills/` for Claude Code.

For a manual update, save your edits outside the skills directory. Move the previous skill folder out of that directory before installing the new one. Extracting over an old copy can leave retired files in place.

If you extracted the folder next to your project, you can also install it from there.

```sh
npx skills add ../seo-rendering --project --agent codex --agent claude-code
```

For a manual review in chat, attach the Markdown edition and a redacted sample.

[Changes](CHANGELOG.md) · [MIT](LICENSE)
