# Licensing

`prompt-shield-signatures` uses a **dual-licensing model** that separates the
software used to build and publish the feed from the threat-intelligence data
itself.

## Code — Apache License 2.0

All source code in this repository is licensed under the **Apache License,
Version 2.0**. This covers:

- Python scripts (`scripts/`)
- GitHub Actions workflows (`.github/workflows/`)
- JSON Schema definitions (`v1/schema.json` and any future schema files)
- Any tooling, helpers, or configuration

The full text is in [LICENSE](LICENSE).

We chose Apache 2.0 for the code because it provides an **explicit patent
grant** to contributors and users, which matters for a security tool that
implementers may embed in commercial products.

## Signature data — CC0 1.0 Universal (Public Domain Dedication)

Original signature expression authored for this project is dedicated to the
**public domain** under
[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
This covers the maintainer's and contributors' own regex/pattern work and the
compilation of the feed, across:

- Every file in `v1/source/`
- The published, machine-readable feed at `v1/signatures.json`
- Any future signature data formats we publish under `vN/`

For maintainer-original signatures you can use, redistribute, modify, and
incorporate them into **any product — open source, proprietary, or
commercial — without attribution, without notice, and without legal
friction.**

### Carve-out for upstream-derived content

Some signatures are informed by, or quote from, external corpora and
advisories (for example NVIDIA garak probes, the OWASP LLM Top 10, and
published papers). Where a signature's `pattern` reproduces verbatim text
from such a source, **that excerpt remains under its upstream license and is
not re-licensed by this dedication** — you cannot CC0-dedicate text you do
not own. The CC0 dedication applies to original expression and to the
compilation, not to third-party excerpts embedded within it. Per-signature
`source` and `license` fields are being added (see the roadmap) so downstream
consumers can distinguish maintainer-original patterns from upstream-derived
ones; until then, treat any signature whose `source` cites an external corpus
as potentially carrying that corpus's license on its literal content.

We chose CC0 for the data because:

1. Threat intel only has value if it is **broadly deployable**. Copyleft or
   attribution clauses create needless friction for closed-source vendors
   who want to ship the same protections as their open-source peers.
2. Many shops have legal review processes that automatically reject
   anything more restrictive than CC0 / MIT / BSD-0 for security data.
3. We do not want to imply any warranty about the data; CC0 is the
   cleanest disclaimer.

## Contributor terms

**By submitting a signature in a pull request to this repository, you agree
to dedicate your original expression in that signature to the public domain
under CC0 1.0 Universal.** If you cannot make that dedication (e.g., your
employer claims rights to the signature you discovered), do not submit it —
open an issue describing the situation instead and we'll work out attribution
privately. If your signature quotes verbatim text from a licensed third-party
corpus, note that source in the PR so its provenance and license can be
recorded; do not represent third-party text as your own CC0 dedication.

Code contributions to `scripts/` and `.github/` follow the standard Apache
2.0 inbound = outbound convention described in Section 5 of the license.
