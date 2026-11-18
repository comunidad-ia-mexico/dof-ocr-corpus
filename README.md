# DOF OCR corpus

Versioned historical DOF transcriptions. This repository is separate from the
application and its existing Word-derived production corpus.

## Layout

```text
pages/<year>/<edition-id>/p0001.md
provenance/<year>/<edition-id>/source.json
provenance/<year>/<edition-id>/p0001.json
reviews/<year>/<edition-id>/p0001.json
```

Markdown can contain HTML tables, including rowspan/colspan. These transcriptions
are not authoritative legal sources: link back to the original PDF and distinguish
unreviewed OCR from image-verified text.

## History is the original-output archive

1. Save the exact model-emitted Markdown in a first extraction commit, including
   malformed/truncated output when an attempt must be retained. Mark failed attempts
   explicitly; do not count them as completed pages.
2. Record the extraction commit ID in a subsequent batch index or review record.
   A file cannot contain its own commit ID without changing that ID.
3. Commit reviewed edits separately, keeping the first extraction commit reachable.
4. Do not squash/rebase away extraction history. Back up the repository and its refs.
5. A rerun is a separate attempt with its own provenance and commit. Do not overwrite
   human corrections with regenerated OCR. Promote reruns explicitly after comparison.

Do not silently normalize, strip or repair model output before its first commit.
If decoding fails or a response is not Markdown, retain the exact response in an
attempt artifact and record the failure instead of fabricating a valid document.

## Reproducibility without permanently storing page images

Keep source PDFs outside Git in a durable archive. Provenance must identify:

- Original URL, PDF relative archive path and SHA-256, edition ID, page number.
- Renderer version, command/options, DPI, page box, rotation and any crop coordinates.
- The rendered image SHA-256 and dimensions; verify regeneration before training.
- Model repository and revision, native prompt and its hash, processor/runtime
  versions, generation settings, finish reason and exact output SHA-256.
- Attempt ID, execution date and any failure/quality-gate results.

Images can be generated on demand and cached outside Git. If a later renderer
cannot reproduce the image hash, do not claim identical training input: restore
the original toolchain or record a new rendering version.

## Human review and future fine-tuning

Review records should cite the base extraction commit, corrected Markdown hash,
review status, pseudonymous reviewer ID and time. Keep private identity information
outside this repository if it will be published. No automatic remote publishing.

An isolated alert correction is NOT a verified whole-page training target. Export
only fully image-reviewed pages, or reviewed crops with their exact coordinates
and corresponding targets. Treat model-proposed edits as unverified until accepted
by a human. Preserve printed spelling and explicit empty table cells.

For a future vision-language fine-tuning dataset, pair the regenerated image with
the model's native extraction prompt and the reviewed target. Hold out entire PDF
editions from training, including all crops/rerenders, to avoid train/test leakage.
Evaluate numbers, account-to-value associations, blank cells and spans as well as
CER/WER. Small corrections alone do not establish a useful dataset size or a
fine-tuning quality gain. Training is a separate, resource-approved experiment.

## Current state

First-pass download bounds are 1920–1924 and 2022–2026 through 2026-11-18,
MAT/VES filename candidates. Source PDFs are stored in `../dof-pdf-archive`;
download status is tracked outside Git in the application's SQLite inventory.
Candidate URLs are not a complete official edition listing. Source receipts
appear here under `provenance/` as PDFs download.

Bulk extraction, production corpus import, and fine-tuning have not started.
The isolated small-cache Ovis test succeeded; simultaneous chat + OCR memory
and latency still need validation before concurrent bulk inference.
