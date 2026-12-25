# Interleaf Study Garden

A minimal template for keeping your lifelong Bible study in **one plain-text `.leaf` file** backed by Git, validated automatically on every push, and published as a calm static reading page on GitHub Pages.

- **Zero lock-in:** Your entire study lives in [`study.leaf`](./study.leaf) — readable in any text editor decades from now.
- **Compiler-checked Scripture references:** GitHub Actions runs `interleaf check study.leaf` on every commit and pull request (catching broken chapter/verse bounds across all 85 canonical books).
- **Zero-config publishing:** Every push to `main` exports a static archival HTML reader (`index.html`), a Markdown mirror (`study.md`), and the raw downloadable `study.leaf` to GitHub Pages.

## Quickstart (2 Minutes)

1. Click **Use this template** -> **Create a new repository** on GitHub.
2. Open [`study.leaf`](./study.leaf) and replace `by human:your-name` with your own name (for example `by human:clara` or `by human:"Clara Shade"`).
3. Enable GitHub Pages once under **Settings -> Pages -> Source: GitHub Actions**.
4. Edit `study.leaf` directly on GitHub, in [Interleaf Web](https://interleaf.bible), in [Obsidian](https://github.com/dpshde/obsidian-interleaf), or locally in the terminal.

## Edit Locally or Import Existing Notes

Install the offline `interleaf` CLI/TUI:

```bash
curl -fsSL https://raw.githubusercontent.com/dpshde/interleaf/main/scripts/install.sh | sh
```

Common workflows:

```bash
# Open the interactive offline TUI
interleaf study.leaf

# Add a highlight or margin note from your shell
interleaf -f study.leaf mark ROM.8.28 gold "all things work together for good" --tag providence
interleaf -f study.leaf note ROM.8.28 "Anchored in God's eternal purpose."

# Import notes from YouVersion, Logos, or an existing Obsidian Bible folder
pbpaste | interleaf import - --tag #youversion --into study.leaf
interleaf import logos-notes.html --tag #logos --into study.leaf
interleaf import ~/Vault/Bible/ --from obsidian --tag-from-file --into study.leaf

# Validate before committing
interleaf check study.leaf
```

## Passing It On

When a family member, friend, or study group builds on your notes, they keep your existing `by` attribution intact and add their own (`[by human:clara]` or a new file header with prior authors preserved). Generations of study coexist cleanly in one UTF-8 file.

## Links

- [Interleaf Web Reader & Docs](https://interleaf.bible/docs)
- [Format Specification (`SPEC.md`)](https://github.com/dpshde/interleaf/blob/main/SPEC.md)
- [Open `.leaf` Commentary Library](https://github.com/dpshde/interleaf-library)
- [Obsidian Plugin](https://github.com/dpshde/obsidian-interleaf)
