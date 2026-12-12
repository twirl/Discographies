# Repository instructions

## Scope and publishing

- This repository preserves abandoned discographies by contributors other than Youngrok LEE. Youngrok LEE's discographies live at [Youngrok LEE Discographies](https://youngrokleesmusicpages.github.io/discographies/).
- Publish from the default branch's `docs/` directory on GitHub Pages. Use one directory per artist and put the discography in `docs/<artist>/index.md`.
- Maintain `docs/index.md` as the complete directory across both archives. Use relative links for local pages and absolute GitHub Pages URLs for entries hosted by Youngrok LEE's archive.
- Keep both landing pages cross-linked. When publishing in either repository, update the complete directory and verify that the entry opens the owning site's artist page. Maintain one canonical page per discography.
- Keep drafts, source snapshots, and review scripts outside `docs/`. Obtain approval before moving a draft into the public site.

## Markdown and source preservation

- Add an alphabetical composer index near the top. Use level-two composer headings, level-three work headings, and one recording table per work.
- Use the columns `|  | recording | details | releases |`. Put the source variant number in the first column and one logical recording event per row. Use consistent bold labels for details and release formats.
- Use stable lowercase ASCII anchors for composers, works, and recording variants. Give composer and work headings visible paragraph-sign permalinks. Base recording anchors on work identity and the source variant number.
- Preserve the original source attribution, available dates, credits, meaningful notes, references, and reuse terms. Retain uncertainty and catalog identifiers. Exclude private paths and compilation notes from generated artist pages.
- Reconcile against the source before review. Verify work and recording coverage, catalog numbers, credits, links, and the rendered Markdown tables.
- Apply each source's own rights notice. The repository license covers original project material under that license. Preserved discographies remain subject to their own terms.

## Release links

- For CD and LP entries, link the catalog number to an official page from the
  record label or publisher that identifies the exact edition.
- If the publisher has closed or its release page has disappeared, look for a
  Wayback Machine capture of the publisher's own page and verify the edition
  there before linking it.
- Leave the catalog number or label name as plain text if no official page can
  be verified. Exclude third-party release listings, reviews, stores,
  discographies, and search links from release entries.
- Preserve source and attribution links where they document the discography.

Use the GitHub CLI for GitHub operations. On this workstation it is installed at `C:\Users\twirl\.local\bin\gh.exe`.
