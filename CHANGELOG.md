# Changelog

## 1.3.2 (2026-12-14)

Bundles nrtqc-diff 0.29.1, with ctddump 0.43.1, seastamp 0.19.1 and nrtqclib
0.1.7 as before.

- nrtqc-diff 0.29.1 counts the values stored to 0.1 apart. They are a property
  of the data, which may be the precision the instrument gives, not an issue:
  they keep their own row but leave the unions of issues (`other` and `any`).
  It also counts flag 7 as good, as the Copernicus format treats it. No count
  changes, as flag 7 occurs in none of the inputs.
- The title is now "nrtqc-suite: open tools for the near real time quality
  control flags of in situ ocean profiles", and the pages say the tools check
  the flags, with "the assessment" for their work together. The Zenodo record
  of 1.3.1 was given the same title on 2026-12-14.

## 1.3.1 (2026-12-13)

Renames the suite from nrt-audit to nrtqc-suite, with the repository
(AIQC-Hub/nrtqc-suite) and the site (https://aiqc-hub.github.io/nrtqc-suite/).
The citation, `CITATION.cff` and the Zenodo metadata carry the new name and
addresses; releases 1.1.0 to 1.3.0 keep the former name in their records.
Bundles the same tools as 1.3.0: ctddump 0.43.1, seastamp 0.19.1, nrtqclib
0.1.7 and nrtqc-diff 0.29.0.

## 1.3.0 (2026-12-11)

Bundles nrtqc-diff 0.29.0, with ctddump 0.43.1, seastamp 0.19.1 and nrtqclib
0.1.7 as before.

- nrtqc-diff 0.29.0 adds `passes_merge_test`, an analysis that tries
  ctddump's interleaved passes setting on profiles merged with copies of
  themselves and with the next cast of their platform, and files a full
  cast that ctddump left whole and marked `mixed` under an order of its own
  (`cast_mixed`) instead of as its downcast. No comparison of flags changes.
- nrtqc-diff 0.29.0 counts in `dm_share_hist` and `dm_threshold` only the
  profiles it files by data mode, with no merged passes and no upcasts.

## 1.2.0 (2026-12-09)

Bundles nrtqc-diff 0.28.0, with ctddump 0.43.1, seastamp 0.19.1 and nrtqclib
0.1.7 as before.

- nrtqc-diff 0.26.0 adds the producer-side class Small inversions, for
  profiles whose one-sided levels sit mostly on small density inversions.
- nrtqc-diff 0.26.1 and 0.27.1 make the NRT to CORA matching and every
  analysis table the same from run to run, ties between copies of a cast
  included.
- nrtqc-diff 0.27.0 and 0.28.0 count the profiles with an issue of the
  profile as a whole (linked, merged passes, upcast, on land, density
  falling with depth, repeated pressures, copied levels, missing values not
  declared as missing, values stored to 0.1) and how each side's flags
  treat them, and add tables of the stored pressure order by `DIRECTION`
  mark and of the levels of the example profiles. Sea-Bird's bad value
  reads "Missing values not declared as missing" on its site.
- The nrtqc-diff page follows these versions.

## 1.1.0 (2026-12-06)

Bundles ctddump 0.43.1 and nrtqc-diff 0.25.0, with seastamp 0.19.1 and
nrtqclib 0.1.7 as before.

- ctddump 0.43.1 reads each file in its stored order before the merge
  (`markpres`, in place of `checkpres`) and keeps the upcast of a full
  down-and-up cast as a profile of its own. `markpass` marks every profile as
  a downcast, an upcast or merged passes, and drops none for its passes. The
  cleaning runs `dropqc`, `filter`, `markpass` and `dropna`, then `markdup`
  and `dedup`.
- ctddump 0.43.1 drops only the obvious duplicates (copies within one file,
  profiles sharing a date and position) and links the others. It marks the
  levels that repeat a pressure, drops none, and sets Sea-Bird's bad value
  (-9.99e-29) missing in temperature and salinity.
- nrtqc-diff 0.20.0 to 0.25.0 set the merged passes and upcasts apart in
  groups of their own, add the dashboard's Values page, compare each linked
  group once, and give each profile a class per side, with the Analyses
  pages Merged passes and upcasts and Why the flags differ.
- The ctddump and nrtqc-diff pages, the Example's step 2 and the Overview
  follow these versions.

## 1.0.0 (2026-11-27)

The first release, bundling ctddump 0.37.2, seastamp 0.19.1, nrtqclib 0.1.7
and nrtqc-diff 0.18.0.
