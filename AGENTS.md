# AGENTS.md — Discourse Machine

Binding rules for any agent working in this repository. The author's intent is canon; where this file
and the author disagree, the author wins and this file is corrected.

## 1. The name, exactly

The project is **Discourse Machine**, acronym **AC/DT**, expanded **Anarcho-Computational/Discourse-
Theoretical Machine**.

- Write "Discourse Machine" (capital D, capital M) in prose. Lowercase "discourse machine" is a
  generic noun — a machine that produces discourse — and is correct only when that is what is meant.
- "AC/DT" is the acronym, never "ACDT" alone and never "AC-DT".
- The name is a tribute to Simon Lindgren's *Discourse Machines* (Polity, 2026). It is **not** a claim
  that this project is the machine his book describes, and no agent may assert what that book argues
  without having read it and saying so.
- Historical references to "LaclauGPT" in older documents stay as history. Do not rewrite them; do not
  rename repositories, packages, environment variables or data fields to follow the new name without a
  separate, authorised migration issue.

## 2. Status: research and planning only

[Issue #1](https://github.com/TomiToivio/Discourse-Machine/issues/1) is the governing document and it
is explicit: **no implementation, no code imports, no repository migration, no data migration, no
deployment, no archiving, no branches or PRs for implementation** until Tomi approves the architecture.

An agent may therefore write documentation, plans, inventories and proposals here. An agent may not
"start building" because the plan looks ready. If a task seems to require code, the deliverable is a
proposal in the issue, not a commit.

## 3. The theory half is wide, and disagreements are content

Discourse Theory is **Laclau and Mouffe**, not Laclau alone, and this project's reading is shaped by
the post-Marxist and post-structuralist ancestors (Saussure, Althusser, Lacan, Foucault), by the
disagreements (Butler, Negri, Žižek), by later work in the tradition (Stavrakakis, Howarth, Glynos,
Palonen and the HEPP/HSSH/AC-DT group), by Critical Discourse Analysis (Kress, van Leeuwen, van Dijk),
by post-Marxism and post-structuralism more broadly (Deleuze and Guattari, Negri and Hardt, Žižek), by
Carpentier's discourse-theoretical knot, and by new materialism (DeLanda, Latour, Barad, Braidotti,
Haraway, Bennett).

Consequences an agent must respect:

- Do not collapse the tradition into "Laclau's theory". Attributing Mouffe's co-authored work to Laclau
  alone is an error, not a shorthand.
- Do not present a disagreement as a synthesis. Where two positions conflict, the conflict is the
  finding; write it as one.
- Philosophy is framing and method vocabulary. It is never evidence, never a codebook entry by itself,
  and never a substitute for an operational definition in a pipeline.

## 4. Evidence rules

- Every source added to [`docs/SOURCES.md`](docs/SOURCES.md) carries a verification status: DOI
  resolved, ISBN resolved, page fetched, or **not verified** with the reason. A link supplied by the
  author is recorded as supplied, not as checked.
- DOIs and ISBNs are verified against Crossref, OpenLibrary or the publisher, and the verification date
  is recorded. Never write an ISBN from memory.
- A title you have not opened is a citation, not a reading. Say which one you did.

## 5. Data boundaries

- Restricted research material — EP24 and anything equivalent — stays in the private repositories and
  in authorised infrastructure. It never enters this repository, a public issue, a public demo, an
  external model API, or a prompt sent to one.
- Discourse Machine is an apparatus. Its existence is not a permission to move data into it.
- No credentials, hostnames, private schedules or source lists in this repository.


## 7. Branches: main is development

Owner directive, 2026-12-11, binding on every LaclauGPT-family repository:

- **`main` is the development and integration branch** until Tomi explicitly declares a stable version. Start every tracked task from current `main`, because `main` is what an agent reads to know the real state of the project.
- **One branch per issue, named `issue-<n>`** with the repository-local issue number, cut from current `main`, shared by every agent working that issue. Fetch the existing branch before your first commit rather than creating a second one for the same work.
- **`develop` and `development` are retired and must not be recreated.** In the sibling repositories they were merged into `main` and deleted on 2026-12-11; their history survives in the merge commits. Do not advance, synchronize, or open a pull request against such a branch, and do not treat one as the place where integration happens.
- **`stable` is reserved** for a version Tomi declares after validation. Nothing is deployed from `main` automatically.
- **No direct commits to `main`, no self-merge without review, no force pushes.**


English only, in the author's voice for prose and the repository's voice for documentation. No
em-dash-free machine cadence, no bullet-point fog where a sentence is required. Mark every unresolved
fact as unresolved; never fill a gap to make a document look finished.

**Editing regime: HUMAN-IN-THE-LOOP.** This document is collaboratively written and maintained by a
collective-intelligence assemblage consisting of Tomi Toivio (tomi.toivio@helsinki.fi) + LaclauGPT +
Language + Internet. Human participants retain agency, editorial authority and responsibility.
AI-assisted contributions are attributed to LaclauGPT.
