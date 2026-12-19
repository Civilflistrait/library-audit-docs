<h1 align="center">Library Docs Audit</h1>

<p align="center">Check your API reference against what the library exports. Find missing, stale, and duplicate entries in Markdown and MDX.</p>

<p align="center">
  <a href="#install-with-npx">Install</a> ·
  <a href="#try-the-example">Try the example</a> ·
  <a href="#check-your-library">Check your library</a>
</p>

![Example coverage report showing a missing ParseOptions type, a stale parseLegacy entry, and two markers for the parse export.](assets/readme-cover.png)

## Install with npx

Run this from your project to install the skill for Codex. The Skills CLI requires Node.js 22.20 or newer. Add `-g` to install across projects.

```sh
npx skills add Civilflistrait/library-audit-docs --skill library-docs-audit -a codex
```

<details>
<summary>Install from an extracted ZIP or local checkout</summary>

Run this from the directory containing `SKILL.md`.

```sh
npx skills add . --skill library-docs-audit -a codex
```

</details>

Then tell the agent which package and documentation to review.

> Use `$library-docs-audit` to check our public exports before release. List what needs a new reference entry and what still describes the old API.

## Try the example

From this repository's root, run the checker against the bundled reference page. It uses Node.js 20 or newer.

```sh
node scripts/check-reference.mjs assets/example/public-api.json assets/example/reference
```

The example covers **3 of 3 exports**, including two named `parse` from different public entry points.

## Check your library

**Generate the inventory.** If the project has TypeScript's JavaScript compiler API, pass its `tsconfig` and each public entry point to the adapter. This command uses the included sample source. For another language, supply the same JSON inventory format from your own tooling. [Inventory format and entry points](references/coverage.md)

```sh
node scripts/export-typescript.mjs --project assets/example/tsconfig.json --entry "@atlas/sdk=src/index.ts" --entry "@atlas/sdk/format=src/format.ts" --out public-api.json
```

**Mark canonical entries.** Put each marker on its own line beside the heading that documents the export. For Markdown, use `<!-- public-api: @atlas/sdk#parse -->`. For MDX, use `{/* public-api: @atlas/sdk#parse */}`.

**Run the audit.** Point the checker at the generated inventory and your reference directory.

```sh
node scripts/check-reference.mjs public-api.json assets/example/reference
```

| Finding | What to fix |
| --- | --- |
| **Missing** | Add a reference entry for a public export |
| **Stale** | Update the page that still documents a removed or renamed export |
| **Duplicate** | Keep the canonical entry and consolidate repeated markers |
| **Malformed** | Fix the marker at the reported file and line |

The checker exits with `0` for a match, `1` for coverage findings, and `2` for invalid input. Use it in CI after generating the inventory. [Review examples and published links](references/review.md)

## License and credits

An independent adaptation of Matt Pocock's `perfect-docs`, with an executable coverage check and a TypeScript inventory generator. [Original skill](https://github.com/mattpocock/skills/tree/0cf239c83ccd814b53e8d526dd7bef0e9a49aca3/skills/in-progress/perfect-docs) · [MIT license](LICENSE)
