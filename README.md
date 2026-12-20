# Typography Mastery Skill

<p align="center">
  <a href="https://skills.sh/jigneshis/typography-mastery-skill/typography-mastery-skill">
    <img src="https://img.shields.io/badge/skills.sh-typography--mastery--skill-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="skills.sh registry" />
  </a>
  <a href="https://www.npmjs.com/package/skills">
    <img src="https://img.shields.io/badge/npx%20skills-add%20jigneshis%2Ftypography--mastery--skill-000000?style=for-the-badge&logo=npm" alt="npx skills install" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="MIT License" />
  </a>
  <a href="https://github.com/jigneshis/typography-mastery-skill/stargazers">
    <img src="https://img.shields.io/github/stars/jigneshis/typography-mastery-skill?style=for-the-badge&color=gold" alt="GitHub Stars" />
  </a>
</p>

<p align="center">
  <strong>A free AI agent skill that teaches your assistant to choose great fonts and text layouts for thumbnails, Instagram covers, posters and short-form video graphics.</strong>
</p>

<p align="center">
  Works with <strong>Claude Code</strong>, <strong>Cursor</strong>, <strong>Codex</strong>, <strong>Gemini CLI</strong>, <strong>Windsurf</strong>, <strong>Antigravity</strong>, and any assistant supporting the <a href="https://skills.sh">Agent Skills specification</a>.
</p>

---

Give it a picture or a short brief. It gives back one clear design plan: the exact text, which fonts to use, how big each line should be, where to place it, and which colors to use. It can also write a ready-to-paste prompt for an image editing tool.

## Install

You need [Node.js](https://nodejs.org) installed. Then run:

```bash
npx skills add jigneshis/typography-mastery-skill
```

The tool will ask which AI apps to install it for (Claude Code, Cursor, Codex, Gemini CLI and others). To preview first without installing:

```bash
npx skills add jigneshis/typography-mastery-skill --list
```

Install for a specific agent, or globally for your user:

```bash
npx skills add jigneshis/typography-mastery-skill -a claude-code
npx skills add jigneshis/typography-mastery-skill -g
```

To update later:

```bash
npx skills update
```

Using Claude.ai instead of a command line? Download this repo as a ZIP, zip the `skills/typography-mastery-skill` folder, and upload it where you manage skills.

## What it does

- Picks font pairings that fit the mood (editorial, cinematic, luxury, minimal, motivational, playful).
- Tells apart handwriting, italics, calligraphy and display lettering, and keeps them readable at thumbnail size.
- Decides which word is the star and sets the sizes, spacing and line breaks around it.
- Chooses text colors based on the real background and keeps faces clear.
- Tightens your caption without changing it if you say the wording must stay exact.
- Suggests free fonts when the one you asked for (for example Epic Pro) isn't available.

## How to use it

Attach an image or describe your project, then ask for text help. Examples:

- "Use typography-mastery-skill: [image] headline 'Stay Hungry', cinematic, 9:16"
- "Use typography-mastery-skill with Epic Pro and Arial: [image] caption 'Build in silence'"
- Add "and give me an image-editing prompt" if you want a paste-ready version.

## What's inside

```
skills/typography-mastery-skill/
  SKILL.md                 the main instructions the AI reads
  references/pairings.md   extra font ideas, read only when needed
LICENSE                    MIT, free for anyone to use and change
.github/workflows/         automatic check that the skill can be found and is valid
```

## Notes

- Image tools can only imitate fonts. For exact fonts, finish the text in Photoshop, Figma, Canva or CapCut using the font list the skill gives you.
- Example fonts named in the skill are suggestions, and some need a separate license for commercial use.

## Share and change it

MIT license: copy, edit and republish freely. Pull requests are welcome.

---

[MIT](LICENSE) © [jigneshis](https://github.com/jigneshis)
