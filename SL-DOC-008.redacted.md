**Documentation Redaction & Publication Workflow**

*How the SL-DOC series is sanitized and version-controlled — the process
beneath the public docs*

|  |  |
|----|----|
| **Document** | Documentation Redaction & Publication Workflow |
| **Document number** | SL-DOC-008 |
| **Revision** | B |
| **Date** | 2026-12-09 |
| **Prepared by** | <AUTHOR> |
| **Status** | In service — from Rev B the SL-DOC series is published to a public Git repository via the three-layer redaction pipeline specified here and the publication gates in §6. Originals, the redaction script, SL-DOC-007 and non-engineering documents are retained locally and excluded. |
| **Supersedes** | Rev A (2026-06-19) |
| **Rev B changes** | The repository goes public (owner’s decision, 2026-12-09). §6: the “Private repository regardless” rule is replaced by publication gates for a public repository, and SL-DOC-007 Backend & Infrastructure moves to Local only. §1, §7 and the status line updated to match; §9: the README item is closed by the public repository’s README. |
| **Rev A changes** | Initial issue. Documents the redaction-and-publication workflow built 2026-06-19 to move the SL-DOC series under version control: the two-folder workshop/repo separation; the three-layer redactor (deterministic value map → self-check hard gate → advisory residual scan → image strip); the gitleaks credential backstop wired as a pre-commit hook; the allowlist .gitignore; the per-document runbook; and the published-vs-local document inventory. Closes the “migrate documentation to git” open item carried in SL-DOC-007 §9. |
| **Related documents** | SL-DOC-007 Backend & Infrastructure Architecture (highest-sensitivity doc; source of most redaction values) · the full SL-DOC series (the published corpus) |
| **Reference standards** | Git · gitleaks (regex + entropy secret detection) · pandoc · least-disclosure / secret-management practice |

# 1 Purpose & Scope

This document specifies the workflow that sanitizes each ShrimpLab
engineering document before it is published to version control. The
SL-DOC series is held in a public Git repository (private until Rev B),
and the documents describe production infrastructure — addresses,
hostnames, the security model, cloud-account detail — so they cannot be
published as written. This is the process counterpart to the documents
it publishes: what is removed, how, how the removal is verified, and
which documents are published versus kept local.

**Design stance.** The redaction is safe by construction, not by
vigilance. Every layer either transforms deterministically or fails
loudly; none relies on a human remembering to check. The one place human
review is still required — arbitrary hostnames, which no automated layer
can recognize — is called out explicitly so it is not assumed away.

# 2 The Problem — Why a Secret Scanner Is Not Enough

The instinct is to run a secret scanner and call it done. That is
necessary but insufficient. Secret scanners such as gitleaks are built
to catch credential-shaped strings — API keys, tokens, private keys — by
regular-expression pattern and entropy. ShrimpLab’s exposure is a
different class: infrastructure identifiers (host addresses, hostnames,
container IDs, the cloud bucket name, usernames, filesystem paths).
These are not credential-shaped — a hostname has no entropy signature
and matches no key pattern — so a scanner walks straight past them.

<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr>
<td><p><strong>The exposure is a map, not a key</strong></p>
<p>The actual secrets — encryption passphrases, API keys — live in the
password manager and never appear in the documents. What the documents
would leak is the shape of the network and the security model: a map an
attacker could navigate, not a credential they could use directly.</p>
<p>Therefore the primary tool must be a deterministic value-map redactor
that knows the specific identifiers to strip. The secret scanner is
retained as a backstop — it catches anything credential-shaped that ever
slips into the text — but it is the second layer, not the
first.</p></td>
</tr>
</tbody>
</table>

# 3 Architecture — Two Folders, Three Layers

## 3.1 Workshop and repository separation

The work is split across two directories with separate jobs. The
workshop holds the source documents, the redaction script, and
intermediate files; conversion and redaction happen here, and it is
never a Git repository. The repository is a separate clean folder into
which only redacted output is copied. Because the originals and the
script physically never exist in the repository folder, there is no way
to mis-stage them — the separation, not a rule, is the first safety
property: the repository can contain only what was deliberately copied
into it.

| **Directory** | **Contents and role** |
|----|----|
| **Workshop** | The source .docx originals, the redaction script, and intermediate Markdown produced by the converter. Never a Git repository. All conversion and redaction run here. |
| **Repository** | A separate clean folder, the Git working tree. Only redacted Markdown is copied in. The originals and the redaction script are never present, so they cannot be committed even by mistake. |

## 3.2 The three-layer redactor

A single script transforms a converted document in four passes — three
that protect, one that tidies. Each is independent and ordered so that a
failure in any one stops the others.

| **Layer** | **Function** |
|----|----|
| **Value-map substitution** | Replaces known infrastructure identifiers with semantic placeholders (\<DB_HOST\>, \<CLOUD_BUCKET\>, and so on). Semantic rather than opaque, so the redacted document stays readable — the architecture and rationale survive; only the identifying map is stripped. |
| **Self-check (hard gate)** | After substitution, scans the output for every raw value in the map. If any survives, it exits non-zero and writes nothing. This is the redaction equivalent of restore-testing a backup: “redacted” is not trusted until proven, never merely assumed from a clean-looking run. |
| **Residual scan (advisory)** | Flags anything still present that looks sensitive but is not in the map — private addresses, e-mail addresses, home paths, long hex strings, private-key headers. Catches values not yet enumerated and surfaces them for human judgement rather than silently passing them. |
| **Image strip** | Removes image references entirely. The pipeline reads only text, so an image bypasses every check — a screenshot of a terminal would leak addresses in a form nothing here can inspect. Images are dropped and a marker left; the full-fidelity figures remain in the source document. |

## 3.3 The credential backstop and the ignore rail

Two further controls sit around the redactor. A secret scanner runs as a
Git pre-commit hook, scanning staged content on every commit for
credential-shaped secrets — the one thing a value map cannot catch, a
leaked key or token. It is wired into the hook so it runs continuously,
not as a one-off. Separately, an allowlist .gitignore ignores everything
and then re-includes only redacted Markdown, so even in the clean
repository folder a stray original or the script, copied in by mistake,
is refused by Git.

# 4 The Redaction Script

The redactor is a single Python script kept in the workshop. Its
structure mirrors the layers: a value map, a self-check denylist, a set
of residual patterns, and the image strip.

| **Component** | **Detail** |
|----|----|
| **Value map** | An ordered list of (pattern → placeholder) rules. Order matters: longer, more specific strings are replaced before any shorter string they contain, so a partial match never corrupts a placeholder. A host’s address and its hostname map to the same placeholder, so name and address cannot be correlated in the output. |
| **Self-check denylist** | The literal sensitive strings that must not survive. Short alphanumeric tokens (bare usernames) are matched on word boundaries so they do not false-trigger on substrings — for example a username appearing inside an unrelated word. |
| **Residual patterns** | Advisory regular expressions for IPv4 addresses, e-mail addresses, home paths, long hex strings, and private-key headers — the catch-all for unenumerated values. |
| **Image strip** | Removes HTML image and figure elements (the img and figure tags) and Markdown image syntax, leaving a figure-omitted marker. |

**The script is itself sensitive.** It contains the plaintext
enumeration of every infrastructure value the project uses — it is the
key, not the lock. It is kept in the workshop and gitignored, and must
never be committed to the same repository as the redacted documents:
doing so would let anyone reverse the redaction in a single read.

# 5 What Is Redacted

The redactor strips what locates or authenticates and keeps what
explains. The categories:

| **Category** | **Treatment** |
|----|----|
| **Host addresses** | Each replaced with a semantic placeholder; a host’s address and hostname map to the same placeholder. |
| **Hostnames / container IDs** | Genericized to placeholders. |
| **Internal domain** | Replaced with \<INTERNAL_DOMAIN\>. |
| **Database role names** | Genericized (\<DB_OWNER_ROLE\>, and so on). |
| **Cloud account detail** | Account ID, bucket name, storage endpoint, and access-key name all replaced with placeholders. |
| **Usernames / home paths** | Usernames replaced; home directories rendered with ~ notation, never an absolute user path. |
| **Project-internal names** | Service and script names, node certificate CNs, message-topic namespaces, the CA vault filename, and the database name — genericized for consistency with the role-name treatment. |
| **Author identity** | Replaced with \<AUTHOR\>. |

**Kept, because it explains rather than locates:** the project brand
name (kept for readability); product and part numbers (node and PCB
designators, sensor SKUs); generic product and software names (the
hypervisor, broker, router, and resolver software); the engineering
substance (pin assignments, calibration constants, schema, the design
reasoning); and the public DNS resolver address, which is an
intentional, non-identifying design detail.

The governing principle: redact what an attacker could navigate or use —
network addresses, accounts, credentials, personal identity — and keep
what a reader needs to understand the design. Because the brand name is
deliberately kept, brand-derived identifiers (service names and the
like) were a judgement call; they are genericized here to stay
consistent with how the role names are handled.

# 6 Published versus Local

Not every document belongs in the repository, even redacted. The split:

| **Document** | **Disposition** |
|----|----|
| **SL-DOC-001 Wiring Schematic** | Published (redacted). |
| **SL-DOC-003 Calibration & Commissioning** | Published (redacted). |
| **SL-DOC-004 Firmware Reference** | Published (redacted). |
| **SL-DOC-005 TDS→pH Coupling Tech Note** | Published (redacted). |
| **SL-DOC-006 Data Pipeline & Logging** | Published (redacted). |
| **SL-DOC-007 Backend & Infrastructure** | Local only from Rev B — the backend architecture is the infrastructure map the redaction protects; with the repository public it is withheld even redacted, and its earlier redacted revisions are not carried into the public repository. |
| **SL-DOC-008 (this document)** | Publishable (redacted) — it describes method and categories, not the actual values, which live only in the script. |
| **Home Network Inventory** | Local only — the document is a network map; redacted it is useless, unredacted it is a liability. No version-control benefit justifies either. |
| **Bill of Materials, Product Gameplan** | Local only — business material, not engineering reference. |
| **The redaction script** | Local only, gitignored — it holds the plaintext value enumeration. |

**Public repository, from Rev B.** Through Rev A the repository was
private and redaction was the second layer behind it. With the
repository public, redaction is the first layer, so publication carries
gates of its own:

- **Fresh history.** The public repository starts from the current
  redacted revisions; the private repository’s history is not published.

- **Identity.** Every commit carries the owner’s name and the hosting
  account’s no-reply address, and author and committer are checked
  before the first push.

- **Private first.** The repository is pushed private, reviewed on the
  hosting site, and only then made public.

- **Checks on the exact files pushed.** The self-check and residual scan
  (§3.2), the secret scanner (§3.3) and the review step (§7); any image
  is viewed by eye.

- **Withheld stays withheld.** SL-DOC-007 and every document marked
  Local only.

# 7 Per-Document Runbook

The loop for each document, run from the workshop:

- **Convert.** Run pandoc on the source .docx to produce GitHub-flavored
  Markdown.

- **Redact.** Run the redaction script on the Markdown. The self-check
  must pass; each residual flag is resolved or consciously accepted (for
  example, a public address kept by intent).

- **Review.** Eyeball the redacted Markdown — the human layer. Confirm
  the placeholders read coherently and that nothing sensitive lingers,
  with particular attention to hostnames, which the residual scan cannot
  recognize.

- **Publish.** Copy the redacted file into the repository folder, then
  commit and push. The pre-commit hook runs the secret scanner on the
  way out. For the public repository, the §6 gates apply before every
  push.

**Verify the artifact, not the status line.** A clean Git status means
the staged content matches the last commit — not that the correct
content is present. A grep of the file’s actual content is what confirms
a redaction landed. This is the same discipline as restore-testing a
backup rather than trusting that the job reported success.

# 8 Operational Notes & Lessons

- **Validate on a canary first.** Exercise the pipeline on the
  lowest-sensitivity document before the high-sensitivity ones, where a
  missed value or a mangled table would be costly. In practice the first
  runs surfaced two real defects — a substring false-positive in the
  self-check, and a missing host-alias rule — on safe targets rather
  than on the infrastructure document.

- **Two versions is a standing tax.** Every edit to a document means
  editing the local original and re-redacting for Git; the two drift if
  not disciplined. The redactor makes the re-redaction mechanical, and
  the workflow treats the Git copy as a regenerated snapshot — never
  hand-edited, always reproduced from source.

- **The script is the single point of failure.** The entire redaction
  rests on the value map being complete. New infrastructure — a new
  host, a new bucket, a new path — must be added to the map before the
  affected document is re-published, or it leaks. The residual scan
  catches new addresses, e-mails, and paths, but it cannot catch a new
  hostname, which is exactly why the review step is mandatory.

# 9 Open Items

- Closed in Rev B: the public repository’s README describes the corpus
  (redacted engineering documentation) and its license.

- Keep the value map current as the infrastructure changes — new hosts,
  accounts, or paths must enter the redaction script before any affected
  document is re-published.

- The self-check cannot gate the bare project name: the check is
  case-insensitive and would false-fail on the kept brand name. The
  value map handles the lowercase form, but it is the one un-gated
  substitution — review project-name handling by eye on each new
  document.

- Optional: migrate the canonical documents to Markdown so the originals
  and the published copies share one format. That would remove the
  conversion step and give true line-by-line diffs on the source, at the
  cost of a one-time reformatting of the series.

This workflow closes the “migrate documentation to git” item recorded in
SL-DOC-007 §9; that document is updated to reference this one.
