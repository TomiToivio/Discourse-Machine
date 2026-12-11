# Discourse Machine

**Anarcho-Computational/Discourse-Theoretical Machine — AC/DT**

Discourse Machine is an installable, extensible, researcher-controlled research environment for social
data science: a small stable core with selectable methodological plugins, source connectors, dashboard
views, project templates and reproducible workflows. The ambition stated in our architecture issue is
that it should be to social data science what WordPress is to publishing — not a platform that owns
your research, but an apparatus you can install, inspect, extend and keep.

It is also a *theoretical* machine, and that half is not decoration. The name says both: an
anarcho-computational practice (no central owner of the pipeline, no privileged node, methods as
plugins a researcher chooses) and a discourse-theoretical one (the objects it studies are articulations,
not variables).

## Why this name

**Discourse Machine** is a tribute to Simon Lindgren's forthcoming *Discourse Machines: Power and
Knowledge in the Age of Large Language Models* (Polity, 2026). Lindgren's *Data Theory* (Polity, 2020)
is the main influence on the anarcho-computational, computational-social-science side of this project,
and his *Handbook of Critical Studies of Artificial Intelligence* (Edward Elgar, 2023) is a key
influence on AI26 in particular.

The tribute is a question, not a claim. We have not read the forthcoming book; we do not assert what
it argues. What we take from the title is the problem it names: once discourse is produced *through*
machines — models, platforms, pipelines — the machine is no longer a neutral instrument applied to
discourse from outside. It becomes part of the articulation it studies. Our question is whether such a
machine can also be an instrument of critique rather than only of production, and whether the answer
can be built rather than asserted.

## Not a Laclau reading machine

The acronym used to be read as "LaclauGPT". It no longer is, and the theory half is deliberately wider
than one author.

**Discourse Theory is Laclau *and* Mouffe**, and then their separate later work — *Hegemony and
Socialist Strategy* (1985) is a co-authored book, not a Laclau book with a foreword. Our reading is
shaped just as much by:

- **the post-Marxist and post-structuralist ancestors**: Saussure, Althusser, Lacan, Foucault;
- **the disagreements**: with Judith Butler, Antonio Negri and Slavoj Žižek — positions we take
  seriously *against* our own, not footnotes we absorb;
- **later improvements to Discourse Theory**: Yannis Stavrakakis, David Howarth, Jason Glynos, and the
  work coming out of Emilia Palonen's group, HEPP, HSSH and the AC/DT team itself;
- **the parallel lineage of Critical Discourse Analysis**: Gunther Kress, Theo van Leeuwen and Teun A.
  van Dijk — a different tradition with different objects (semiosis, multimodality, ideology in text)
  and different evidentiary habits;
- **post-Marxism and post-structuralism more broadly**: Gilles Deleuze and Félix Guattari, Antonio
  Negri and Michael Hardt, Slavoj Žižek;
- **Nico Carpentier's** discourse-theoretical knot, which is where the tradition meets its own limits;
- **new materialism**: Manuel DeLanda, Bruno Latour, Karen Barad, Rosi Braidotti, Donna Haraway, Jane
  Bennett and others — the material turn that asks what a discourse-theoretical apparatus does with
  objects, infrastructures and non-human actors.

Naming this wider is not ecumenism. It is a working rule: a method that can only see articulation in
language will misread a platform, and a method that treats matter as background will misread an
algorithm. Keeping the disagreements in view is how the instrument stays honest.

## Three disciplinary homes

Discourse Machine comes out of HSSH and HEPP at the University of Helsinki, and it is built at the
intersection of three fields rather than inside one:

- **Computational Social Science** — the [Aalto CS research group](https://css.aalto.fi/) working on
  digital behavioural data, online behaviour, attitudes and simulation.
- **Social Data Science** — the [University of Helsinki Centre for Social Data Science](https://socialdatascience.helsinki.fi/)
  and its public [key concepts syllabus](https://socialdatascience.helsinki.fi/key-concepts/): data
  types, text-as-data, survey and register data, and the tools taught with them.
- **Digital Humanities** — [HELDIG](https://www.helsinki.fi/en/digital-humanities), computational
  methods for humanities and social science and the study of digitalisation as a phenomenon.

The source and tool inventory gathered from these three, with verification status per entry, is in
[`docs/SOURCES.md`](docs/SOURCES.md). The naming decision is recorded in
[`docs/NAMING.md`](docs/NAMING.md).

## Status

**Research and architecture planning only.** The consolidation plan and its approval gate are in
[issue #1](https://github.com/TomiToivio/Discourse-Machine/issues/1). There is no implementation, no
migration, no deployment and no archived repository behind this README, and there will not be one
until Tomi approves the architecture. LaclauGPT remains operational and takes precedence; the December
core work and the paper come first.

When the machine exists, its methods are expected to be plugins over a small core, and no single
method — including the Laclauian one — is compulsory for a project that does not need it.

## Related repositories

| repository | role |
|---|---|
| [LaclauGPT](https://github.com/TomiToivio/LaclauGPT) | research hub: theory, documentation, contracts, coordination |
| [LaclauGPT-Data-Collection](https://github.com/TomiToivio/LaclauGPT-Data-Collection) | acquisition and normalisation |
| [LaclauGPT-Data-Analysis](https://github.com/TomiToivio/LaclauGPT-Data-Analysis) | multimodality, discourse theory, optional analytical strategies |
| [LaclauGPT-Data-Visualization](https://github.com/TomiToivio/LaclauGPT-Data-Visualization) | dashboards and public-facing views |

Restricted research data (EP24 and anything equivalent) stays in the private repositories and never
enters this one. Discourse Machine is an apparatus; it is not a licence to move data.

## Licence

See [`LICENSE`](LICENSE).
