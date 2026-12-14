# nrtqc-suite

Open tools to check the near real time (NRT) quality control (QC) flags of in
situ ocean profiles against the recommended tests, from the distributed files
alone.

**Site:** <https://aiqc-hub.github.io/nrtqc-suite/>

nrtqc-suite is a suite of four tools, each a separate project with its own
releases and DOI. This repository holds no code: it is the site that shows how
the tools fit together, how to install them and how to run them, and the
release that names which version of each tool belongs to the suite, so the
four can be cited once.

| Tool | What it does | Version |
| --- | --- | --- |
| [ctddump](https://github.com/AIQC-Hub/ctddump) | Converts the NetCDF files of the Copernicus Marine in situ products to Parquet, merges them, removes unusable profiles and obvious duplicates, and links the other duplicates | 0.43.1 |
| [seastamp](https://github.com/AIQC-Hub/seastamp) | Stamps every position with the sea floor depth (GEBCO) and other sea attributes | 0.19.1 |
| [nrtqclib](https://github.com/AIQC-Hub/nrtqclib) | Runs the automated NRT QC tests on temperature and salinity | 0.1.7 |
| [nrtqc-diff](https://github.com/AIQC-Hub/nrtqc-diff) | Compares the distributed flags with nrtqclib's, as a dashboard and as tables and figures | 0.29.1 |

## Citing

Cite the release of nrtqc-suite you used (see `CITATION.cff`, or GitHub's "Cite
this repository"). Version 1.3.2's DOI is assigned when Zenodo archives
it. Version 1.3.1 is
[doi:10.5281/zenodo.25160621](https://doi.org/10.5281/zenodo.25160621), and
the concept DOI
[10.5281/zenodo.24890753](https://doi.org/10.5281/zenodo.24890753) resolves to
the latest release. Releases 1.1.0 to 1.3.0 were published under the suite's
former name, nrt-audit.

## The site

A [Quarto](https://quarto.org) website:

| File | Page |
| --- | --- |
| `index.qmd` | Overview: the tools, how they fit together, example outputs |
| `tools/*.qmd` | One page per tool: what it does, its part in the assessment, install, a quick start, its commands and outputs |
| `install.qmd` | What each tool needs, and all four installed at the bundled versions |
| `example.qmd` | The Baltic NRT product, from its NetCDF files to the flag differences |
| `cite.qmd` | How to cite, and the versions and DOIs of this release |

```bash
quarto preview    # while editing
quarto render     # into _site/
```

`scripts/page_titles.py`, run after each render, separates the page and site
names in the browser titles with a vertical bar instead of Quarto's en dash.
`.github/workflows/publish.yml` renders the site and deploys it to GitHub
Pages on every push to `main`.

## Branches

Gitflow, without pull requests:

- `main` holds the released versions, and every push to it publishes the
  site. Nothing is committed to it directly.
- `develop` integrates the work. Nothing is committed to it directly either.
- Work happens on `feature/<name>` branches from `develop`, merged back with
  `git merge --no-ff` and then deleted.
- A release is a `release/<version>` branch from `develop`, where the
  versions are set (below), merged with `--no-ff` into `main`, tagged there,
  and merged back into `develop`.

## Releasing

A release names one version of each tool. To make one:

1. Set the versions, dates and DOIs in `_variables.yml` (the pages),
   `CITATION.cff` (`version`, `date-released`, `references`) and
   `.zenodo.json` (the description and `related_identifiers`), and the
   versions in the table above. A tool's version DOI is on its Zenodo record.
   Remove the previous release's DOI (`suite.doi`, `CITATION.cff`'s `doi`,
   the citation in `cite.qmd`), so the archived release does not carry it.
2. Add the release to `CHANGELOG.md`.
3. Merge the release branch into `main`, tag the merge (`v<version>`) and make
   a GitHub release of the tag. Zenodo
   archives it and assigns its DOI. Then add the release's DOI to
   `_variables.yml` (`suite.doi`), `CITATION.cff` (`doi`), the citation in
   `cite.qmd` and the Citing section above.

## License

MIT. See `LICENSE`.
