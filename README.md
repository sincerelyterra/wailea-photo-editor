# Wailea photo editor

This repo holds `gallery-photo-helper`, a Claude skill for Wailea Contemporary Gallery's Instagram. Sheri uploads 1 to about 10 photos to claude.ai. Claude picks the best ones and returns lightly edited JPEGs that are ready to post.

The skill is a draft. Nobody has tested it on claude.ai yet.

- [`skills/gallery-photo-helper/SKILL.md`](skills/gallery-photo-helper/SKILL.md) is the skill.
- [`docs/brief.docx`](docs/brief.docx) has the goal, the test cases, and the open questions.

## Build the zip

Run this command from the repo root:

```sh
mkdir -p dist && rm -f dist/gallery-photo-helper.zip && (cd skills && zip -r ../dist/gallery-photo-helper.zip gallery-photo-helper -x '*.DS_Store')
```

The command writes `dist/gallery-photo-helper.zip`.

## Install the skill on claude.ai

1. Sign in to claude.ai.
2. In **Settings > Capabilities**, turn on **Code execution and file creation**. The setting may be called **Create and edit files**.
3. In **Customize > Skills**, upload `dist/gallery-photo-helper.zip`.
4. Turn on the skill.
