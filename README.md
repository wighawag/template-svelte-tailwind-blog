# template-svelte-tailwind-blog

[template-svelte-tailwind](https://github.com/wighawag/template-svelte-tailwind) with a blog: posts written in Markdown, a listing, a page per post and an RSS feed, on the same static SvelteKit site that installs as an app.

It is one of a tree of templates. [`TEMPLATE-TREE.md`](TEMPLATE-TREE.md) lists them, says what a project inherits from them, and how it takes their later improvements.

## What it adds to template-svelte-tailwind

- The posts, `web/src/posts/*.md` (two samples: replace them), compiled by [mdsvex](https://mdsvex.pngwn.io/) with VitePress-style containers (`::: info`, tip, warning, danger) and heading ids (`web/kit.config.ts`).
- `web/src/lib/blog/source.ts`, the one file of the blog a site changes: where the posts are, how a path becomes a slug, which are published, what a post's frontmatter holds. The listing and the feed that read it (`posts.ts`, `feed.ts`) are the same at every site.
- The routes `web/src/routes/blog/` (the listing and a post), `web/src/routes/feed.xml/` (the feed, announced in the document's head) and `web/src/routes/api/posts/`.

Everything else is template-svelte-tailwind's, byte for byte; `.offshoot-divergences` lists the files that differ, each with its reason.

## Start a project from it

```bash
npm create offshoot@latest wighawag/template-svelte-tailwind-blog <your-site>
```

`npx offshoot update` merges the template's later changes into the project (see [`TEMPLATE-TREE.md`](TEMPLATE-TREE.md)).

## Run it

Node.js 24 or later and pnpm 11 (the exact version is `packageManager` in `package.json`; `corepack enable` provides it). [Zellij](https://zellij.dev/) is optional.

```bash
pnpm i
pnpm start          # with Zellij: the dev server and the type checker, each in a pane
pnpm start:pnpm     # without Zellij: the dev server only
```

The site is at <http://localhost:5173> (vite prints the address, and takes the next free port when that one is busy). `pnpm stop` closes the Zellij session.

## Check, build, serve

```bash
pnpm verify         # type check, unit tests, production build: what CI runs, with `pnpm format:check`
pnpm build          # the static site, in web/build
pnpm serve          # serves web/build on port 8080 as an IPFS gateway would
pnpm app build android   # after a build: the site as an Android app (or `linux`), see "The build as a native app" in TEMPLATE-TREE.md
```

In a fresh clone, run `pnpm exec offshoot tree fetch-stems` once before `pnpm verify`: one of its tests compares this repository with template-svelte-tailwind, and fails until it has been fetched (see [`TEMPLATE-TREE-NODE.md`](https://github.com/wighawag/template-svelte/blob/main/TEMPLATE-TREE-NODE.md), which also says how this repository takes an update from it). A project made with `npm create offshoot` has no such comparison.

`AGENTS.md` states the code conventions and the tests that hold them.
