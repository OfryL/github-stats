# GitHub Stats

![](generated/overview.svg)
![](generated/languages.svg)
![](generated/activity.svg)

Cards with my GitHub statistics, regenerated daily by GitHub Actions. They
follow the viewer's light or dark theme.

## Cards

- **Overview**: stars, forks, all-time contributions, lines of code changed,
  repository views, and repositories contributed to.
- **Languages**: language breakdown by file size, with the long tail grouped
  as "Other".
- **Activity**: a heatmap of the past year with current streak, longest
  streak, best day, and active days.

## Setup

1. Create a personal access token with the `read:user` and `repo` scopes.
2. Save it as the `ACCESS_TOKEN` repository secret (Settings → Secrets and
   variables → Actions).
3. Run the **Generate Stats Images** workflow from the Actions tab. After
   that it runs every day and commits the updated images to `generated/`.

If the token expires or is revoked, the workflow fails with a message saying
so, and the existing images are left untouched.

### Options

| Setting | Where | Effect |
| --- | --- | --- |
| `EXCLUDED` | secret | Comma-separated repos (`owner/name`) to ignore |
| `EXCLUDED_LANGS` | secret | Comma-separated languages to ignore |
| `EXCLUDE_FORKED_REPOS` | workflow `env` | `true` to count only owned repos |
| `MAX_LANGUAGES` | workflow `env` | Languages shown before "Other" (default `8`, `0` for all) |

## Development

```sh
python3 -m pip install -r requirements.txt pytest

# Render every card from sample data into preview/, no token needed
python3 generate_images.py --demo

# Render from real data
ACCESS_TOKEN=<token> python3 generate_images.py --output preview

python3 -m pytest tests
```

Colors for every card live in [`templates/theme.css`](templates/theme.css).

## Credits

Based on [jstrieb/github-stats](https://github.com/jstrieb/github-stats),
licensed under the GPL-3.0.
