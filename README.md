# Notes on SLM — English edition

![cadence](https://img.shields.io/badge/cadence-monthly-555555)
![scope](https://img.shields.io/badge/scope-Small%20Language%20Models-555555)
![language](https://img.shields.io/badge/language-English-555555)
[![spanish edition](https://img.shields.io/badge/spanish%20edition-notes--on--slm--es-555555)](https://github.com/alexandrarrdg/notes-on-slm-es)
![licence](https://img.shields.io/badge/licence-CC%20BY%204.0-555555)

> Curated monthly notes on **Small Language Models**: papers,
> releases, regulation and technical explainers, with editorial
> commentary framed around adoption and governance.
>
> By **Alexandra Rodríguez**. Part of *Notes on AI and Data*.

---

## Contents

- [Why this repository](#why-this-repository)
- [What you will find here](#what-you-will-find-here)
- [What an entry looks like](#what-an-entry-looks-like)
- [Sources on the radar](#sources-on-the-radar)
- [Recurring topics](#recurring-topics)
- [Editorial criteria](#editorial-criteria)
- [Cadence](#cadence)
- [How to follow](#how-to-follow)
- [About the author](#about-the-author)
- [Suggestions](#suggestions)
- [Licence](#licence)

---

## Why this repository

Small Language Models now cover an increasing share of production
use cases that used to require a frontier model. The relevant
literature is scattered: arXiv papers, ACL proceedings, vendor
release notes, European regulatory documents and benchmarks that
age fast. Tracking it month by month is time-consuming, and most
public lists are automated aggregators with no editorial filter.

This repository solves one concrete problem: **a single page each
month with three to five readings that earn your attention, and
why**, with verifiable citations and commentary aimed at people
who have to adopt — not at people who want to keep up with the
hype cycle.

## What you will find here

- **Monthly watches** (`watches/`) — three to five curated readings
  of the month with editorial commentary. Published on the last
  working day of each month.
- **Technical explainers** (`explainers/`, planned) — background
  notes on recurring concepts: what an SLM is, when to distil, how
  these models are evaluated and where common benchmarks fall
  short.
- **Templates** (`templates/`) — [`WATCH-template.md`](./templates/WATCH-template.md)
  and [`header-template.svg`](./templates/header-template.svg).
  Anyone wanting to run their own watch on another topic is welcome
  to start from here.

Newsworthy items go into the relevant monthly watch. There is no
separate `news/` folder: if a news item does not clear the monthly
filter, it does not earn a place in this repository.

## What an entry looks like

Every reading in the watch follows this fixed structure:

```markdown
### 1. {{Entry title}}

![type]   paper · release · regulation · blog
![nature]   real · theoretical
![origin]   Europe · US · other
![topic]   evaluation · governance · deployment · …

**Why it matters.** {{Three to four lines. Editorial commentary
framed around adoption or governance. Not an abstract summary —
an angle.}}

**For whom.** {{role 1}} · {{role 2}} · {{role 3}}.

<details>
<summary>Full citation and metadata</summary>

> {{Lastname, F.; Lastname, F.}} ({{year}}). *{{Full title}}*.
> {{Venue}}, pp. {{xxx-yyy}}. {{DOI or arXiv}}. <{{persistent URL}}>.

(BibTeX available on expand.)

</details>
```

The full citation is always available on expand — the quick read
stays scannable, the rigour sits underneath. Literal template:
[`templates/WATCH-template.md`](./templates/WATCH-template.md).

## Sources on the radar

The monthly watch is built on a curated set of sources I review
weekly. Not everything that surfaces is published — only what
clears the editorial filter.

**Papers and preprints**

- arXiv — categories `cs.CL` and `cs.LG`, with filtered queries.
- Hugging Face Papers — daily community-curated selection.
- ACL Anthology — proceedings of major venues.
- Papers With Code — *Language Models* section.

**Industry and labs**

- Microsoft Research blog (Phi family).
- Hugging Face blog.
- Mistral AI news.
- Meta AI blog.
- Google Research blog.
- Allen Institute for AI — OLMo and derivatives.

**European regulation and oversight**

- *EU AI Office* — communications and codes of practice.
- Spanish Data Protection Authority (AEPD) — technical guidance.
- ENISA — AI security reports.
- *Boletín Oficial del Estado* (BOE) — alerts filtered for AI.

Missing a source? [Suggest a source](https://github.com/alexandrarrdg/notes-on-slm-en/issues/new?labels=source-suggestion&title=Source+suggestion%3A+&body=URL+of+the+primary+source%3A+%0A%0AWhat+it+publishes+%28papers%2C+releases%2C+blog%2C+regulation%29%3A+%0A%0AWhy+it+deserves+to+be+on+the+radar%3A+).

## Recurring topics

Themes that come up regularly in the watch:

- **Evaluation.** What standard benchmarks measure and what they
  miss, especially outside English.
- **On-premise deployment.** Cost, latency and operational
  requirements for regulated environments.
- **Specialisation.** Fine-tuning, distillation, vertical-domain
  adaptation.
- **Technological sovereignty.** European models, open-source
  alternatives, vendor dependency.
- **Governance and risk.** Controls, assessment, alignment with
  the AI Act, the Spanish *Esquema Nacional de Seguridad* (ENS)
  and the GDPR.

## Editorial criteria

Four rules applied to every entry:

1. **Full citation.** Authors, title, venue and persistent
   identifier (DOI, arXiv or stable URL).
2. **Real vs. theoretical.** Each entry states whether it refers
   to a deployed model or to a preprint proposal.
3. **Europe vs. US.** The origin of the work is made explicit.
   Regulatory asymmetry between jurisdictions changes the adoption
   calculus.
4. **Adoption-framed commentary.** Not an abstract summary but an
   angle: what does this change for data leaders, compliance
   officers or AI architects?

No "revolutionary", no "state of the art", no "must read".
No decorative emojis.

Every watch includes a brief section on noisy releases that did
not clear the filter, with a short explanation. That is what
distinguishes an editorial selection from an automated aggregator.

## Cadence

| Piece | When |
|---|---|
| Monthly watch | Last working day of the month |
| Semi-annual synthesis | June and December, as long-form articles in *Notes on AI and Data* (Medium) |
| Technical explainers | As content warrants |

## How to follow

- **GitHub:** *Watch* button on the top right → *Custom* →
  *Releases*. Notifications fire only when a new watch is out.
- **LinkedIn:** the last week of each month I publish a post that
  summarises the watch and links back to this page.
- **RSS / Atom:** GitHub exposes a commit feed at
  `https://github.com/alexandrarrdg/notes-on-slm-en/commits/main.atom`.
- **Notes on AI and Data (Medium):** long-form pieces and the
  semi-annual syntheses live there.

## About the author

I have worked on AI projects in regulated sectors for several
years. I am writing my doctoral thesis on the governance of Small
Language Models with a risk-based approach.

This repository is a personal project, with no link to any
employer or client. The views expressed here are my own.

## Suggestions

Is there a source, paper or release you think deserves to be on
the radar?

[**Suggest a source**](https://github.com/alexandrarrdg/notes-on-slm-en/issues/new?labels=source-suggestion&title=Source+suggestion%3A+&body=URL+of+the+primary+source%3A+%0A%0AWhat+it+publishes+%28papers%2C+releases%2C+blog%2C+regulation%29%3A+%0A%0AWhy+it+deserves+to+be+on+the+radar%3A+) — opens an *Issue* with the label
and a basic template pre-filled.

No product or service recommendations.

## Licence

Text under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Citations and links to primary sources retain their original
licence.
