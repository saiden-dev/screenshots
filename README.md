# saiden-dev screenshots

Centralized screenshot host for saiden-dev projects. Reference from issues, PRs, or discussions via raw.githubusercontent.com.

## Layout

```
<project>/
  issues/   # one file per issue, named <slug>.png
  prs/      # one file per PR, named <slug>.png
  misc/     # ad-hoc / proof-of-state shots
```

## Usage

In an issue body:

```markdown
![context](https://raw.githubusercontent.com/saiden-dev/screenshots/main/<project>/issues/<slug>.png)
```

Keep filenames descriptive and stable — they end up in permanent issue history.
