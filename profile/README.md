# OregonAI — Civic Corpus Platform

Public, AI-agent-friendly knowledge bases of government rules, processes, and
data — each corpus is a Markdown/graph repository with strict provenance
guardrails and an MCP server speaking a common interface contract.

> ⚠️ **Everything here is unofficial and non-authoritative.** Every document
> links to its authoritative source; always verify there.

## Platform

| Repo | Purpose |
|---|---|
| [corpus-toolkit](https://github.com/OregonAI/corpus-toolkit) | Shared schemas, CI workflows, validators, MCP framework, reference architecture |
| [corpus-template](https://github.com/OregonAI/corpus-template) | Template repo — start every new corpus here |

## Corpora

| Corpus | Jurisdiction | Archetype | MCP | Status |
|---|---|---|---|---|
| [executive-regulatory-frameworks](https://github.com/OregonAI/executive-rehttps://github.com/OregonAI/.github/new/main?profile_readme=1gulatory-frameworks) | Oregon (executive) | document | ✅ | Active |
| oregon-records-retention | Oregon | document | — | Planned |
| oregon-legislature | Oregon | api | — | Planned |
| oregon-budget | Oregon | hybrid | — | Planned |

## The graph we're building

bill → statute → rule → policy → standard → dollars → audit → revision.
Each corpus adds nodes and edge types; the shared `resolve_citation` contract
lets agents walk across corpora.
