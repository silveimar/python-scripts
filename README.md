# python-scripts

Small command-line tools I built for my own work: exporting documentation, taking stock of repositories, and preparing text for notes.
Each folder stands alone and has its own dependencies.

| Folder | What it does | Needs |
|---|---|---|
| [`confluence-to-markdown`](confluence-to-markdown/) | Exports a whole Confluence space to Markdown. Page hierarchy becomes folders, attachments are downloaded and linked, internal links become relative, and each page gets YAML front matter. | requests, beautifulsoup4, PyYAML, Pandoc |
| [`github`](github/) | Inventories every repository of a GitHub organization into one CSV: languages, tags, releases, branches, a category, and risk signals such as "no README", "no CI" or "stale". | GitHub CLI (`gh`), git, PyYAML |
| [`youtube`](youtube/) | Downloads the transcript of each video in a list and writes it twice: raw JSON and readable Markdown paragraphs. | youtube-transcript-api |
| [`clean-prompts-md`](clean-prompts-md/) | Takes the first code block out of each Markdown file in a folder and saves it under a cleaned file name. | Python standard library |

## Quick start

Python 3.8 or newer.

### confluence-to-markdown

```bash
cd confluence-to-markdown
pip install -r requirements.txt
export CONFLUENCE_URL="https://your-domain.atlassian.net/wiki"
export CONFLUENCE_EMAIL="you@example.com"
export CONFLUENCE_API_TOKEN="your-api-token"
python confluence-to-md.py --space SPACEKEY --output confluence_export
```

Add `--root PAGE_ID` to export one page and its descendants. Details in the [folder README](confluence-to-markdown/README.md).

### github

```bash
cd github
pip install -r requirements.txt
gh auth login
python repo_inventory.py --org your-org --output repo_inventory.csv
```

It runs on your machine through the GitHub CLI and sends no repository content anywhere.
Clone modes are `none`, `blobless` (default) and `full`; `--config config.json` keeps the options for repeated runs.
Details in the [folder README](github/README.md); the specification the tool was built from is in [`repositories-classifier-specs.md`](github/repositories-classifier-specs.md).

### youtube

```bash
cd youtube
pip install -r requirements.txt
python download_transcripts.py video-ids.txt --language en --output-dir transcripts
```

`video-ids.txt` holds one video ID or YouTube URL per line; lines that start with `#` are skipped.
`--paragraph-pause` sets how long a silence starts a new paragraph (default 2.5 seconds).

### clean-prompts-md

```bash
cd clean-prompts-md
python extract_prompts.py --input prompts-input --output prompts-output
```

It also removes the 32-character ID that some exports append to file names, and adds a line that asks for clarification questions when a prompt has an "ABOUT ME" section.

## How these were built

Specification first, then implementation with AI coding tools, then review and tests by hand before anything is used on real data.

## Notes

- Credentials come from environment variables or from the GitHub CLI session. Nothing is stored in the repository.
- These are working tools, not packages: no releases and no stability promise.
