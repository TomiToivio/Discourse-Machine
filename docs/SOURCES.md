# Sources and tools

The inventory behind Discourse Machine (AC/DT): where the project's disciplines live, what they teach,
what the theory half reads, and what has actually been checked.

**How to read the status column.** `DOI ✓` means Crossref resolved the identifier and the title,
container and year matched. `ISBN ✓` means OpenLibrary or the publisher resolved the edition. `page ✓`
means the page was fetched on the date in the verification log. `supplied` means the author named or
linked it and it has **not** been checked here. `not verified` is exactly that — not a soft yes.

Nothing in this file is a reading list recommendation. It is an inventory with its evidence attached.

---

## 1. Disciplinary homes

Discourse Machine is built at the intersection of three fields, from two institutes.

| source | what it is | status |
|---|---|---|
| [HSSH — Helsinki Institute for Social Sciences and Humanities](https://www.helsinki.fi/en/helsinki-institute-social-sciences-and-humanities) | the institute; hosts a Datafication Research Program, a Methodological Unit, Interlab, research-data-management handbooks | page ✓ |
| [HEPP — Helsinki Hub on Emotions, Populism and Polarisation](https://www.helsinki.fi/en/researchgroups/emotions-populism-and-polarisation) | the research hub this project's discourse-theoretical work comes from | supplied |
| [Computational Social Science, Aalto University](https://css.aalto.fi/) | CS-department group on digital behavioural data, online behaviour, attitudes, simulation; teaches Computational Social Science and a research seminar | page ✓ |
| [Social Data Science, University of Helsinki](https://socialdatascience.helsinki.fi/) | the Centre for Social Data Science and the SDS teaching programme; projects include FinnSurveyText, LATA (Trust in Algorithms in the Age of AI) and Neurodiversity at Work | page ✓ |
| [Key Concepts in Social Data Science](https://socialdatascience.helsinki.fi/key-concepts/) | public syllabus: social research and digitalisation, types and shapes of data, scientific practice, technical bootcamp | page ✓ |
| [Digital Humanities / HELDIG](https://www.helsinki.fi/en/digital-humanities) | computational methods for humanities and social sciences, and digitalisation as a phenomenon; tiered teaching from BA introductory courses to a master's track | page ✓ |

## 2. Tools named by the Social Data Science syllabus

Recorded as *what is taught*, not as an endorsed stack. Our own pipeline choices are made elsewhere and
for their own reasons.

| tool | role in the syllabus |
|---|---|
| [RStudio](https://www.rstudio.com/) | local R environment |
| [Jupyter Notebook](https://jupyter.org/) | local notebook environment |
| [University of Helsinki VDI](https://vdi.helsinki.fi/) | cloud desktop when local memory or installs run out |
| [CSC Notebooks](https://notebooks.csc.fi/) | cloud R notebooks on national HPC infrastructure |
| [Overleaf](https://www.overleaf.com/) | LaTeX writing; UH account gives premium |
| [Mendeley](https://mendeley.com/) | reference management; UH account gives premium |
| [Zotero](https://www.zotero.org/) | reference management, open source |
| [tidyverse](https://www.tidyverse.org/) — `dplyr`, `ggplot2` | data manipulation and visualisation taught in the bootcamp |

Notable for us: the syllabus teaches **R first** and treats Python notebooks as the alternative. Our
repositories are Python-first, which is a divergence from the local teaching convention and should be
stated as one whenever we claim alignment with SDS practice.

## 3. Data-science reading list from the same syllabus

Every DOI below was resolved against Crossref on 2026-12-11.

| work | why it is here | status |
|---|---|---|
| Bail, *Taming Big Data* (2016), *Sociological Methods & Research* 46(2) — [10.1177/0049124115587825](https://doi.org/10.1177/0049124115587825) | what computational social science can and cannot infer | DOI ✓ |
| Lazer & Radford, *Data ex Machina* (2017), *Annual Review of Sociology* 43 — [10.1146/annurev-soc-060116-053457](https://doi.org/10.1146/annurev-soc-060116-053457) | digital trace data as an object | DOI ✓ |
| Lazer, Kennedy, King & Vespignani, *The Parable of Google Flu* (2014), *Science* 343 — [10.1126/science.1248506](https://doi.org/10.1126/science.1248506) | the canonical failure case for big-data inference | DOI ✓ |
| Brady, *The Challenge of Big Data and Data Science* (2019), *Annual Review of Political Science* 22 — [10.1146/annurev-polisci-090216-023229](https://doi.org/10.1146/annurev-polisci-090216-023229) | the political-science framing | DOI ✓ |
| Ackland, *Social Network Services as Data Sources…* (2009), *Social Science Computer Review* 27(4) — [10.1177/0894439309332291](https://doi.org/10.1177/0894439309332291) | platforms as research infrastructure | DOI ✓ |
| Lewis, *Three fallacies of digital footprints* (2015), *Big Data & Society* 2(2) — [10.1177/2053951715602496](https://doi.org/10.1177/2053951715602496) | the inferential traps in trace data | DOI ✓ |
| Evans & Aceves, *Machine Translation: Mining Text for Social Theory* (2016), *Annual Review of Sociology* 42 — [10.1146/annurev-soc-081715-074206](https://doi.org/10.1146/annurev-soc-081715-074206) | text-as-data as social theory | DOI ✓ |
| Grimmer & Stewart, *Text as Data* (2013), *Political Analysis* 21(3) — [10.1093/pan/mps028](https://doi.org/10.1093/pan/mps028) | the validity framework our measurement claims answer to | DOI ✓ |
| Gonzalez-Bailon & Paltoglou, *Signals of Public Opinion…* (2015), *The ANNALS* 659(1) — [10.1177/0002716215569192](https://doi.org/10.1177/0002716215569192) | comparing methods and data sources | DOI ✓ |
| Jurafsky & Martin, *Speech and Language Processing*, 3rd ed. draft | the NLP reference the syllabus points to | supplied |
| Goldberg, *Neural Network Methods for NLP* (2017) | chapter-level reading in the syllabus | supplied |
| Brynjolfsson & McAfee, *Big Data: The Management Revolution* (2012), *HBR* | the management framing the syllabus starts from | supplied |

## 4. Discourse theory and its neighbourhood

The theory half is deliberately wider than one author. See [`NAMING.md`](NAMING.md) for why.

### The tradition itself

| work | role | status |
|---|---|---|
| Laclau & Mouffe, *Hegemony and Socialist Strategy* (1985) | co-authored foundation — the reason the tradition is not "Laclau's theory" | edition not verified here |
| Palonen, *Democracy vs. demography* (2021), *Thesis Eleven* — [10.1177/0725513620983686](https://doi.org/10.1177/0725513620983686) | politics and "the people" as debate | DOI ✓ |
| Palonen, *Nationalism, populism or peopleism?* (2022), *Nations and Nationalism* — [10.1111/nana.12920](https://doi.org/10.1111/nana.12920) | keeping nationalism and populism distinct | DOI ✓ |
| Palonen, *Protecting the future 'Us'* (2023), *Visual Studies* — [10.1080/1472586X.2023.2249430](https://doi.org/10.1080/1472586X.2023.2249430) | rhetoric-performative multimodal analysis — the closest published method to ours | DOI ✓ |
| HEPP publication inventory, University of Helsinki research portal | where the group's output is listed | supplied |
| Palonen (OAPEN handle 20.500.12657/104915) | the author's own link; automated access returned HTTP 403, so nothing is claimed about its contents | supplied, unread |

### The AC/DT article

| work | role | status |
|---|---|---|
| Palonen, *Studying the 2024 European Elections through Short Videos: An AC/DT Approach* (2026), Croatian Political Science Association — [hrcak.srce.hr/352155](https://hrcak.srce.hr/352155) | the published statement of the AC/DT approach this project is named after | page ✓ (title, author, date, publisher from the article metadata) |

### Named in the founding directive, not itemised to an edition here

Ancestors: **Saussure**, **Althusser**, **Lacan**, **Foucault**.
Interlocutors and disagreements: **Judith Butler**, **Antonio Negri**, **Slavoj Žižek**.
Later work in the tradition: **Yannis Stavrakakis**, **David Howarth**, **Jason Glynos**.
Critical Discourse Analysis: **Gunther Kress**, **Theo van Leeuwen**, **Teun A. van Dijk**.
Post-Marxism and post-structuralism: **Gilles Deleuze & Félix Guattari**, **Antonio Negri & Michael Hardt**.
The discourse-theoretical knot: **Nico Carpentier**.
New materialism: **Manuel DeLanda**, **Bruno Latour**, **Karen Barad**, **Rosi Braidotti**, **Donna
Haraway**, **Jane Bennett**.

Each of these is a named influence with a body of work, not a single citable title. Itemising them to
editions and page ranges is intake work, and it is deliberately not faked here: an edition written from
memory would be a fabricated citation with a real author's name on it.

### Social contract, ontological security and the NHI framing

| work | role | status |
|---|---|---|
| *The European Social Contract — A Discursive Tool to Imagine Europe and Manage Existential Anxieties* (2026), *European Law Journal* — [10.1111/eulj.70026](https://doi.org/10.1111/eulj.70026) | the discursive-contract framing | DOI ✓ |
| Mitzen, *Ontological Security in World Politics* (2006), *European Journal of International Relations* 12(3) — [10.1177/1354066106067346](https://doi.org/10.1177/1354066106067346) | security of identity, not only of territory — the frame under "ontological shock" | DOI ✓ |

## 5. Simon Lindgren

The name comes from here.

| work | role | status |
|---|---|---|
| *Data Theory: Interpretive Sociology and Computational Methods* (Polity, 2020; ISBN 9781509539284) | main influence on the anarcho-computational side | ISBN ✓ (OpenLibrary) |
| *Handbook of Critical Studies of Artificial Intelligence*, ed. (Edward Elgar, 2023; ISBN 9781803928555) — [10.4337/9781803928562](https://doi.org/10.4337/9781803928562) | key influence on AI26 | DOI ✓, ISBN ✓ |
| *Discourse Machines: Power and Knowledge in the Age of Large Language Models* (Polity, 2026; ISBN 9781509575121) | the name, and an open question | ISBN ✓ (OpenLibrary); **not read** |

The open question is recorded in [`NAMING.md`](NAMING.md): whether our apparatus is a discourse machine
in Lindgren's sense is a comparison nobody has made yet, and it cannot be made from a title.

## 6. What is deliberately absent

- **No full texts.** This inventory records what exists and how it was verified, not what it says. Claims
  about a work's argument require reading it.
- **No HEPP Working Paper volumes.** Earlier reconnaissance found the series contains no AI-related
  volumes; that finding is recorded elsewhere and is not repeated as a source here.
- **No licence analysis.** Whether a work may be redistributed is a separate question from whether it is
  a source, and it is answered per use, at use.
- **No EP24 or restricted material of any kind.** That boundary is in `AGENTS.md` §5 and is not
  negotiable by an inventory.

## 7. Verification log

- **2026-12-11** — Crossref: 14 DOIs resolved (Bail, Lazer & Radford, Google Flu, Brady, Ackland, Lewis,
  Evans & Aceves, Grimmer & Stewart, Gonzalez-Bailon & Paltoglou, Palonen ×3, European Social Contract,
  Mitzen). OpenLibrary: *Data Theory* (2020) and *Discourse Machines* (2026). Crossref: Lindgren handbook
  (DOI + ISBN). Pages fetched: HSSH, Aalto CSS (incl. `/teaching/`), SDS root, SDS key concepts
  (root, `/data/`, `/tools/`, `/bootcamp/`), HELDIG (incl. `/teaching`), Hrčak 352155. Blocked: OAPEN
  handle (HTTP 403), Wiley product page for *Discourse Machines* (HTTP 404).
- Method: DOI resolution against `api.crossref.org/works/{doi}`, edition lookup against
  `openlibrary.org/search.json`, pages fetched with a plain HTTP client and read as text. Nothing in
  this file was written from memory.

**Editing regime: HUMAN-IN-THE-LOOP.** This document is collaboratively written and maintained by a
collective-intelligence assemblage consisting of Tomi Toivio (tomi.toivio@helsinki.fi) + LaclauGPT +
Language + Internet. Human participants retain agency, editorial authority and responsibility.
AI-assisted contributions are attributed to LaclauGPT.
