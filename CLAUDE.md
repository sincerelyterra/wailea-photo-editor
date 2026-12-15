# Wailea photo editor

Read `README.md` for the project and the build command. Read `skills/gallery-photo-helper/SKILL.md` for the skill's behavior. Don't repeat either one here.

## What ships

- Only `skills/gallery-photo-helper/` ships. The skill can't depend on a file outside that folder.
- This file doesn't ship. Put anything the skill needs at runtime in the skill folder.

## Where it runs

The skill runs in claude.ai's code environment, not in Claude Code. A local pass doesn't prove that the skill works there.

## Who it's for

Sheri, a co-owner of the gallery, wants finished files, not editing steps. She may be on the free plan, so keep `SKILL.md` short and keep usage low.

## Limits on edits

A change to the skill must keep these limits:

- Never alter the artwork in a photo.
- Never overwrite an original upload.
- Keep the photo's color profile.

## Repo rules

- Never commit photos. Keep them in `samples/`, which git ignores. Some are artists' work.
- Track versions with git tags such as `v0.1`, not with filenames.
