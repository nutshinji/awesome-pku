# awesome-pku

An opinionated PKU resource hub that combines reusable tools with living Markdown notes.

This repository starts with a portable `PKU Blackboard Media Grabber` skill and leaves room for future PKU-focused content such as campus history, timelines, and curated course notes.

## Structure

- `skills/README.md` - index of standalone skill repositories
- `docs/history/` - future PKU history and school-archive Markdown content
- `docs/courses/` - future course notes, indexes, and study guides
- `docs/guides/` - usage guides for the repo and its tools

## Included Today

- A sanitized PKU Blackboard media-grabber skill
- Install docs plus Python dependency files under the skill's `install/` folder
- Safer download scripts that verify the container format and remux non-standard outputs into real MP4 files

## Suggested Future Additions

- PKU history timeline in Markdown
- School-history reading notes
- Department and course indexes
- Links to public PKU archives, museums, and library collections

## Quick Start

1. Open `skills/pku-blackboard-media-grabber/references/install.md`
2. Create a Python virtual environment
3. Install `skills/pku-blackboard-media-grabber/install/requirements.txt`
4. Follow the scenario guide in `skills/pku-blackboard-media-grabber/scenario/blackboard-pku/README.md`

## Notes

- This repo is initialized as a local git repository and is ready to be pushed to GitHub later.
- The packaged skill avoids machine-specific private paths and keeps environment customization in install docs and env vars.

## PKU GitHub Ecosystem

See `docs/guides/pku-github-ecosystem.md` for a curated list of PKU-related GitHub projects, including PKUHub and thesis/course/tooling repos.

Standalone skill repo: [nutshinji/pku-blackboard-media-grabber](https://github.com/nutshinji/pku-blackboard-media-grabber)
