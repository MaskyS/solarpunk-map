# The Solarpunk Orbit

Public research data behind [The Solarpunk Orbit](https://maskys.com/solarpunk-map/), mapping the people, organizations, and money behind projects in clean energy, land and ocean restoration, food, housing, robotics, culture, and open science. Every connection links to a public source.

**[Open an issue](https://github.com/MaskyS/solarpunk-map/issues/new)** · [Contribute a change](CONTRIBUTING.md) · [Download all CSVs](https://github.com/MaskyS/solarpunk-map/archive/refs/heads/main.zip)

## Tables

Start with [projects.csv](projects.csv), look up a project in [ties.csv](ties.csv) to see who is involved, and check [funding.csv](funding.csv) for backing records.

| File | One row per |
| --- | --- |
| [projects.csv](projects.csv) | Project, organization, or fund, with its theme, website, summary, scale, and sources |
| [people.csv](people.csv) | Person and public role, plus a cited "solarpunk" statement where available |
| [ties.csv](ties.csv) | Person's tie to a project, with up to five project sources |
| [portfolio.csv](portfolio.csv) | Documented link between a fund or foundation and a project |
| [reviews.csv](reviews.csv) | Fund review assessing thematic fit and selected holdings |
| [funding.csv](funding.csv) | Documented backing relationship (investment, grant, pledge, loan, or in-kind gift) |
| [sources.csv](sources.csv) | Cited URL and the entries it supports |

## Reading the data

Inclusion is an editorial judgment. A tie documents involvement, not environmental impact, and people are only marked as using the term "solarpunk" when there is a cited public statement.

- Read `scale` and `funding_type` together in `projects.csv`: figures may be capital raised, assets managed, grants paid, or a target. Repeated project totals in `ties.csv` refer to the same project.
- Columns ending in `_usd_m` are in millions of US dollars; blank means undisclosed. Non-USD amounts and lower bounds are kept in `reported_amount`, and UK filing estimates stay separate in `estimated_amount`.
- Don't sum `funding.csv`: a row can cover multiple payments over time, both a pledge and the grant fulfilling it can appear, loans are repayable, and joint contributions share one row.
- Fund reviews cover selected qualifying examples rather than entire portfolios; a zero count means no qualifying link was verified.

## Format and joins

All files are UTF-8 CSVs with a BOM (use a proper CSV parser for quoted fields):

- `people.csv` and `projects.csv` use stable IDs (`person_id`, `project_id`).
- `funding.csv` prefixes those IDs with `p-` for people and `x-` for projects and funds, with multiple senders separated by `; `.
- `portfolio.csv` uses unprefixed `fund_id` and `project_id`; `ties.csv` and `reviews.csv` match by display name.

These tables and the interactive map are updated separately, so merged corrections may appear here before going live on the site.
