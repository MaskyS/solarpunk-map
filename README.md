# The Solarpunk Orbit

Who is building a solarpunk future, and who supports their work? [Explore the interactive map](https://maskys.com/solarpunk-map/) or browse the public research data below.

**[Suggest a correction or addition](https://github.com/MaskyS/solarpunk-map/issues/new)** · [Contribute a data change](CONTRIBUTING.md) · [Download all tables](https://github.com/MaskyS/solarpunk-map/archive/refs/heads/main.zip)

## Explore the data

Start with [projects.csv](projects.csv). Find a project, look up its name in [ties.csv](ties.csv) to see who is involved, then check [funding.csv](funding.csv) for evidence of financial backing.

| Table | What one row represents |
| --- | --- |
| [Projects](projects.csv) | A project, organization, fund or initiative, with its theme, website, description, scale and sources |
| [People](people.csv) | A person and their public role, with evidence of their own use of “solarpunk” where available |
| [Ties](ties.csv) | A person's role in a project, with up to five project sources |
| [Portfolio](portfolio.csv) | A documented relationship between a fund or foundation and a project |
| [Reviews](reviews.csv) | An assessment of a fund's thematic fit and selected work |
| [Funding](funding.csv) | A documented backing relationship that may span several payments |
| [Sources](sources.csv) | A reference from the project, portfolio or funding research and the entries it supports |

## Interpret the evidence

Inclusion reflects an editorial judgment about specific work. Only people with a sourced statement are marked as using “solarpunk” themselves. A connection shows involvement. Environmental outcomes need their own evidence.

For example, [MakeSoil](https://www.makesoil.org/) has a donation total in the projects table. Its founder also appears as a lender in the funding table. The loan is repayable and stays separate from donations.

- Read each project's `scale` and `funding_type` together. A value can represent money raised, assets managed, a target or another measure. Repeated project totals in the ties table refer to the same project.
- Columns ending in `_usd_m` use millions of US dollars. A blank amount means the figure is unavailable. Check `reported_amount` for other currencies and qualifiers. Keep estimates separate.
- Avoid summing the funding table. A pledge and a later grant can describe the same money. A joint contribution occupies one row.
- A fund review covers selected examples. Zero links means the review established no qualifying relationship.

## Join the tables

The CSV files use UTF-8 with a byte order mark. Use a CSV reader to preserve quoted commas. People and projects have stable IDs. Funding uses `p-` for people and `x-` for projects, including funds. Split multiple sender IDs on a semicolon followed by a space. The portfolio table uses unprefixed project IDs. Ties and reviews use display names.

The public dataset and the interactive site are updated separately. A merged correction can appear here before it appears on the map.
