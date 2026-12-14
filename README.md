# Presentations

Workshop decks live in [`decks/`](decks/). Each deck is its own [Slidev](https://sli.dev/) project, with its own `package.json` and `slides.md`.

Source notes and original PowerPoint files stay in `non-repo/`. That folder is gitignored and must not be committed.

## Decks

| Folder | Talk |
| --- | --- |
| [`decks/agentic-enterprise-blueprint`](decks/agentic-enterprise-blueprint) | The Agentic Enterprise: 2026 realities and the 2027 blueprint |

## Run a deck

From the deck folder, with Node.js 22.22 or newer:

```bash
npm install
npm run dev
```

On this machine, run those commands through the Multipass wrapper so the install and the dev server happen in the sandbox VM:

```bash
mp-env.sh -c 'source ~/.nvm/nvm.sh && cd decks/agentic-enterprise-blueprint && npm install'
cd decks/agentic-enterprise-blueprint
mp-env.sh serve --port 3030 -- node ./node_modules/@slidev/cli/bin/slidev.mjs --port '$MP_PORT' --remote dev --bind '$MP_BIND'
```

`mp-env.sh serve` prints a host URL. Open that in a browser. Slidev does not accept Vite's `--host` flag. `--remote` is what makes it listen on the VM address. Press `o` for the slide overview and `p` for presenter mode (speaker notes).

## Present from GitHub Pages

Pushes to `main` run [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml). The workflow builds this deck as a static site and deploys it to GitHub Pages.

In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** once. After the first successful run, the deck is at:

```text
https://<user>.github.io/<repository>/
```

Slide addresses use a hash (`/#/5`) so a refresh on GitHub Pages still opens that slide. Presenter mode is `/#/presenter`. Speaker notes are included in the site.

## Add another deck

1. Create `decks/<slug>/`.
2. Give it its own `package.json`, `.npmrc` (`bin-links=false`), and `slides.md`.
3. Point npm scripts at `node ./node_modules/@slidev/cli/bin/slidev.mjs`, not a bare `slidev` command. The project mount cannot create `node_modules/.bin` symlinks.
4. Add a row to the table above.
