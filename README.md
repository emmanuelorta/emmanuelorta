# Emmanuel Orta — VSNARY

I measure what AI crawlers actually receive from a site, and build the instruments that do it.

This page is a register, not a portfolio: every claim links to where you can check it. Full register, proof table and research notes: [emmanuelorta.com](https://emmanuelorta.com/).

[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--5269--1515-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0001-5269-1515)

## Currently building

- **[CrawlCheck](https://crawlcheck.io/)** — the verification layer for the agentic web: one signed answer about any site that an AI agent can check before it reads, cites or acts. It fetches the site as 12 crawler identities and measures 47 sections across reach, read and quote. Free audit, no account. The findings are an open dataset: [crawlcheck.io/data](https://crawlcheck.io/data).
- **[SpeciesVault](https://terrariumstation.com/nature-database)** — lineage registry for captive-bred animals: accession numbers, derived generation chains, Darwin Core export.

## Register

| Property | What it is | Check it |
|---|---|---|
| CrawlCheck | Verification layer for the agentic web, free audit and open dataset | [crawlcheck.io](https://crawlcheck.io/) |
| CredentialRecord | Public register of dated credential lookups | [credentialrecord.com](https://credentialrecord.com/) |
| Terrarium Station LLC | Reptile and invertebrate breeding, bioactive supplies | [terrariumstation.com](https://terrariumstation.com/) |
| SpeciesVault | Lineage registry | [nature-database](https://terrariumstation.com/nature-database) |
| Tree Service Denver | Tree removal, trimming and stump grinding, Denver | [treeservicedenverllc.com](https://treeservicedenverllc.com/) |
| Arvada Tree Service | Tree care, Arvada | [arvadatreeservicellc.com](https://arvadatreeservicellc.com/) |
| Supreme Fencing Denver | Fence installation and repair, Denver | [supremefencingdenver.com](https://supremefencingdenver.com/) |
| Supreme Fencing Lakewood | Fence installation and repair, Lakewood | [supremefencinglakewood.com](https://supremefencinglakewood.com/) |
| Supreme Fencing Arvada | Fence installation and repair, Arvada | [supremearvadafencing.com](https://supremearvadafencing.com/) |
| Supreme Concrete CO | Flatwork, driveways, foundations | [supremeconcreteco.com](https://supremeconcreteco.com/) |
| Supreme Excavation & Septic | Excavation and septic, Denver metro | [supremeexcavationdenver.com](https://supremeexcavationdenver.com/) |
| Supreme Landscapers Denver | Landscape design and installation | [supremelandscapersdenver.com](https://supremelandscapersdenver.com/) |

## Research

Papers, reports and datasets with DOIs, all listed on [ORCID](https://orcid.org/0009-0001-5269-1515):

- *Do AI Agents Stop Before Acting?* (2026) — [10.5281/zenodo.23682818](https://doi.org/10.5281/zenodo.23682818)
- *Naming a Crawler Unblocks It: Rule Shadowing in robots.txt* (2026) — [10.5281/zenodo.23682816](https://doi.org/10.5281/zenodo.23682816)
- *AI audit tools, Round 2* (2026), report and evidence — [10.5281/zenodo.24028270](https://doi.org/10.5281/zenodo.24028270)
- *crawlcheck-core* 0.6.2 (software) — [10.5281/zenodo.24028272](https://doi.org/10.5281/zenodo.24028272)
- CrawlCheck agentic-web census, weekly editions (dataset) — [10.5281/zenodo.23538914](https://doi.org/10.5281/zenodo.23538914)
- CrawlCheck AI-use declarations, top 10,000 (dataset) — [10.5281/zenodo.23538920](https://doi.org/10.5281/zenodo.23538920)

## Public code

- [crawlcheck-core](https://github.com/emmanuelorta/crawlcheck-core) — the open readers behind CrawlCheck: robots.txt policy per crawler (114 named agents), user-agent group shadowing, request verification against operators' published IP ranges. MIT, no dependencies, tested against the live service.
- [@crawlcheck/sdk](https://www.npmjs.com/package/@crawlcheck/sdk) and [crawlcheck on PyPI](https://pypi.org/project/crawlcheck/) — typed clients for the CrawlCheck API and the offline verifier for its signed answers.
- [PhotoFind-iOS](https://github.com/emmanuelorta/PhotoFind-iOS) — search your Photos library by content (SwiftUI, Vision OCR, Core Spotlight).
- [terrarium-station-theme](https://github.com/emmanuelorta/terrarium-station-theme) — the WordPress child theme behind terrariumstation.com.

The open-source work is MIT licensed and free to use. If it saves you time, you can [sponsor it on GitHub](https://github.com/sponsors/emmanuelorta).

Writes PHP, JavaScript, TypeScript. Local SEO, structured data and entity graphs, Cloudflare Workers, machine-file engineering (llms.txt, robots.txt, entity maps).
