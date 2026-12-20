# Enable the contribution snake animation

1. In this repo, create `.github/workflows/snake.yml` with the contents from the profile setup (Platane/snk@v3).
2. Actions → Generate Snake → Run workflow.
3. After it finishes, add this block back to `README.md`:

```html
## Contribution Snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aashish-repo/aashish-repo/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aashish-repo/aashish-repo/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/aashish-repo/aashish-repo/output/github-contribution-grid-snake.svg" />
  </picture>
</div>
```
