# CLAUDE.md

`nrtqc-suite`: the site and the citable release of a suite of four open tools
that check the near real time (NRT) quality control (QC) flags of in situ
ocean profiles. The repository holds no tool code. It explains the tools,
shows how to install and run them, and names, in each release, the version
of each tool the suite bundles, so a paper can cite the four once.

- Site: <https://aiqc-hub.github.io/nrtqc-suite/>
- Repository: <https://github.com/AIQC-Hub/nrtqc-suite>
- The suite was named nrt-audit (repository AIQC-Hub/nrt-audit) until 1.3.0;
  it was renamed on 2026-12-13. The local clone is in
  `/scratch/workspace/nrt-suite` (folder `nrt-audit` until 2026-12-13).
  GitHub redirects the old repository URL,
  but not the old site URL, which answers 404.

| Tool | Repository | Bundled in 1.3.2 | Version DOI |
| --- | --- | --- | --- |
| ctddump | AIQC-Hub/ctddump (Rust CLI) | 0.43.1 | 10.5281/zenodo.24790227 |
| seastamp | AIQC-Hub/seastamp (Rust CLI) | 0.19.1 | 10.5281/zenodo.24094203 |
| nrtqclib | AIQC-Hub/nrtqclib (Python, PyPI) | 0.1.7 | 10.5281/zenodo.24167919 |
| nrtqc-diff | AIQC-Hub/nrtqc-diff (Python and Quarto) | 0.29.1 | 10.5281/zenodo.25154426 |

The tools are separate projects with their own releases. Read them freely
(`gh api repos/AIQC-Hub/<tool>/...`, local clones under `/scratch/workspace/`),
but never change them from here: an edit there is the author's decision.

## Layout

| File | What it is |
| --- | --- |
| `_quarto.yml` | The website: navbar (Overview, Tools menu, Install, Example, Cite), theme, `styles.css`, the post-render step |
| `_variables.yml` | The suite's version and date, and each tool's version, date, version DOI and concept DOI. Pages read them with `{{< var ctddump.version >}}` |
| `index.qmd` | Overview: the tools, how they fit together (a mermaid diagram), the example report sites |
| `tools/*.qmd` | One page per tool: what it does, its part in the assessment, install, quick start, commands, outputs, links |
| `install.qmd` | What each tool needs, and all four installed at the bundled versions |
| `example.qmd` | The Baltic NRT product, from download to nrtqc-diff's dashboard |
| `cite.qmd` | How to cite the suite, and the tools' versions and DOIs |
| `CITATION.cff` | The suite's citation, with the four tools under `references` |
| `.zenodo.json` | Zenodo's metadata, with each tool's version DOI as `hasPart` |
| `CHANGELOG.md` | One entry per release |
| `scripts/page_titles.py` | Post-render step: Quarto separates page and site names in `<title>` with an en dash, this writes a vertical bar |
| `styles.css` | Keeps tool and command names on one line in tables |
| `.github/workflows/publish.yml` | Renders with Quarto 1.9.38 and deploys to GitHub Pages on every push to `main` |

## Building and checking the site

```bash
quarto preview            # while editing
quarto render             # into _site/, which is git-ignored
```

- Pages is set to deploy from GitHub Actions (Settings, Pages, Source), not
  from a branch. Deploying from a branch also runs GitHub's Jekyll build,
  which overwrites the Quarto site with the README.
- Look at the pages, not only the build: serve `_site/` with
  `python3 -m http.server` and screenshot with
  `google-chrome --headless=new --screenshot=<png> --window-size=1200,1500 <url>`.
  Remove `_site/` and `.quarto/` afterwards.
- Pipe tables render without fixed widths. Long first-column names stay on
  one line through `styles.css`.
- Shortcodes (`{{< var ... >}}`) work inside code blocks too, so install
  commands carry the bundled versions.

## Writing the pages

- **Do not write "audit"** (only the former name nrt-audit, where it is
  history). The suite and the manuscript say the tools "check" the flags,
  and "the assessment", to keep a supportive tone toward the data
  producers. The suite's title is "nrtqc-suite: open tools for the near real time quality control flags of in situ ocean profiles".
- **Never write an em dash (U+2014) or an en dash (U+2013)**, in pages,
  docs, code, comments or commit messages. Check before committing:
  `git ls-files -z | xargs -0 grep -lP '[\x{2013}\x{2014}]'` must print
  nothing. The shell and the editing tools turn a written \u2013 escape
  into the character itself, so write such escapes from Python with
  `chr(92)` or check the file afterwards.
- These are **Copernicus Marine in situ CTD products**, not Argo. Describe
  the tools and tests from the Copernicus files. nrtqclib runs the tests of
  the recommendations for in situ data NRT QC (EuroGOOS DATA-MEQ working
  group 2010, doi:10.13155/36230), not Argo's tests adapted.
- **nrtqclib** set the reference flags. Never attribute them to aiqclib, and
  do not name aiqclib on the site. nrtqclib's flags are a fixed, open
  reference, **never ground truth**.
- nrtqc-diff's repository-only notes describe an **earlier, private
  implementation** of the same tests. Never name it, its scripts or its
  folders, and do not link to nrtqc-diff's documents about it.
- Every command and option on the site comes from the tools' own READMEs,
  docs and scripts. Check a new one there (and that its link answers 200)
  before writing it.
- Plain, constructive prose. The site explains what the tools do and how;
  it does not judge the products or their producers.

## Git (gitflow, without pull requests)

- `main` holds the released versions, and every push to it publishes the
  site. `develop` integrates. Never commit directly to either.
- Work on `feature/<name>` from `develop`, merge back with
  `git merge --no-ff`, delete the branch.
- To publish, make `release/<version>` from `develop`, merge it into `main`
  with `--no-ff`, merge it back into `develop`, delete it, push both.
- Commit, merge and push only when the author asks.
- End commit messages with the `Co-Authored-By` line the session gives.

## Releasing and Zenodo

A release names one version of each tool. To make one:

1. On `release/<version>`, set the versions, dates and DOIs in
   `_variables.yml`, `CITATION.cff` (`version`, `date-released`,
   `references`), `.zenodo.json` (description and `related_identifiers`) and
   the table in `README.md`, and add the release to `CHANGELOG.md`. A tool's
   version DOI is on its Zenodo record
   (`curl https://zenodo.org/api/records/<id>`; for the versions of a concept,
   `https://zenodo.org/api/records?q=conceptrecid:<id>&allversions=true`).
   Remove the previous release's DOI (`suite.doi` in `_variables.yml`,
   `CITATION.cff`'s `doi`, the citation in `cite.qmd`, the README's Citing
   section), so the archived release does not carry it.
2. Merge into `main`, tag the merge `v<version>` (annotated), push, and make
   a GitHub release of the tag. Zenodo archives the release and assigns its
   DOI.
3. Add the DOI to `_variables.yml` (`suite.doi`), `CITATION.cff` (`doi`),
   `cite.qmd` and the README.

**Status (2026-12-14):** 1.3.2 (2026-12-14, nrtqc-diff 0.29.1, the tools
that wrote the manuscript's data) is released and archived on Zenodo:
version DOI 10.5281/zenodo.25171476 (record 25171476). 1.3.1 (the rename to nrtqc-suite, same tools as
1.3.0) is released and archived on Zenodo: version DOI 10.5281/zenodo.25160621 (record
25160621). On 2026-12-14 the author edited that record on zenodo.org to the
title and description without "audit" (DataCite updated too), so it no longer
matches the `.zenodo.json` in the tag `v1.3.1`; `develop`'s does. 1.3.0 (2026-12-11, nrtqc-diff 0.29.0), the last
release named nrt-audit, has version DOI 10.5281/zenodo.25095955 (record
25095955). 1.2.0 (2026-12-09,
nrtqc-diff 0.28.0) has version DOI 10.5281/zenodo.25024551 (record
25024551). 1.1.0 (2026-12-06) has version DOI 10.5281/zenodo.24890754
(record 24890754), the first release archived. The concept DOI of all is
10.5281/zenodo.24890753. 1.0.0 (2026-11-27)
went live on `main` but was never released; its tag `v1.0.0` (on b212774)
only marks it, with no GitHub release and no Zenodo record. Do not make a GitHub release of an older tag after a
newer one is archived: Zenodo would take it as the latest version. If an
archive fails, the fallback is a manual Zenodo upload of the release's source
zip with `.zenodo.json`'s metadata, later versions added as new versions of
that record.

## The manuscript that cites it

`nrtqc-manuscript` (`/scratch/workspace/nrtqc-manuscript`, its own session)
cites the suite once in place of the four tools. Since 2026-12-14 its
`references.bib` (`saito_nrtaudit`) cites nrtqc-suite 1.3.1, titled
"nrtqc-suite: open tools for the near real time quality control flags of in situ ocean profiles",
dated 2026-12-13, DOI 10.5281/zenodo.25160621. Its data release is
`data-2026-12-13` (in `data.yml`), written by nrtqc-diff 0.29.1, which
nrtqc-suite 1.3.2 bundles (1.3.1 bundles 0.29.0): the author is to have the
manuscript session cite 1.3.2 (same title, date 2026-12-14, DOI
10.5281/zenodo.25171476) and run `docx_refs.py update`. Keep the suite's title, version and tools in
step with that entry.
