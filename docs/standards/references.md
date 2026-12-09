# Shared Writing and Reference Assets

This repository consumes the references release `current_2026-12-09.zip` through
[the library lock](/docs/library/references.lock.json).
Read the [shared standards index](/docs/library/vendor/references/1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e/standards/README.md) and the complete
[Research Writing Handbook](/docs/library/vendor/references/1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e/standards/writing.md) when drafting or reviewing research prose.
The handbook includes the updated Philip Jones thesis profile, its British English conventions,
authorial method, appendix rules, and revision checks. That profile applies to Philip Jones's thesis
and documents that explicitly adopt it; technical documentation uses the applicable clarity,
evidence, and editing guidance with its existing project conventions.

Binding venue requirements and documented project exceptions retain their stated scope.
This refresh supplies writing guidance and an immutable asset snapshot. Runtime code, scientific
results, project tool configurations, and existing document build inputs have their own validation.
The packaged tooling templates are available for separately reviewed adoption.

## Pin and Verification

- Archive SHA-256: `1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e`
- Manifest SHA-256: `eb36a72a4f14e37b39d31c93bd73d5e1a11c3a937841b1b4c0fdc39c6e4bdf71`
- Retained release: [asset ZIP](/docs/library/releases/1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e/current_2026-12-09.zip)
- Complete immutable snapshot: [consumer README](/docs/library/vendor/references/1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e/README.md)

Run from a references source checkout with Python 3.10 or newer, substituting this repository's
actual path for `PROJECT`:

```text
python tools/reference_project.py verify --project PROJECT/docs/library
```

The pin and all vendored bytes were verified when this release was installed. This check verifies
integrity; it does not establish publication identity or test this repository's scientific code.
Commit the lock, snapshot, retained archive, and adoption documentation together when publishing.

## Updates and Existing Libraries

Use the [shared bibliography standard](/docs/library/vendor/references/1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e/standards/bibliography.md)
and the [shared notation registry](/docs/library/vendor/references/1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e/notation/notation_objects.md)
for this repository's documents. The [shared glossary](/docs/library/vendor/references/1568d2fddc736ed34487bccc770bec625f9884a4613dc32a9d424355935a0d0e/glossaries/entries.bib) contains the formal concept records. Maintain glossary,
bibliography, and notation changes in References and refresh the pin after review.

For an upgrade, obtain and review an explicit dated archive and its trusted SHA-256. Retain that
archive, run `reference_project.py install --project PROJECT/docs/library --archive ARCHIVE
--sha256 SHA256 --upgrade`, then update this guide's release links and validate the affected project.
Builds never fetch a new release. Make shared corrections in the references repository and keep
project additions separate from the immutable snapshot.
