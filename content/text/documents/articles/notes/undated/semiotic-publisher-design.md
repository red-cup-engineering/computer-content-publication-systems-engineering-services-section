---
title: Semiotic Publishing Script
id: semiotic-publishing-script
description: The proposed Markdown-to-concept publishing pipeline, including interpretation, finite graph closure, indexing, and export.
keywords: [semiotics, markdown, static-site-generator, document-publishing]
status: draft
---

The Semiotic Publishing Script was a proposal for turning a Markdown vault into a browsable collection of concepts. A document's text, declared metadata, relations, and position in the collection would inform several views of the same concept. The proposal is not installation guidance or evidence that the present website runs this script.

## Documents, annotations, and features

Scan the Markdown files in a vault, with configured ignore patterns. Give each concept the identifier declared in frontmatter or one derived from its path, and keep its title, body, links, and metadata. Interpret declared tags, folders, links, status, type, aliases, and structured facts as features. The design calls these features *atoms* and interns each distinct kind–value pair once. Dates can supply both full-date and year features.

Parsing a field is not interpreting it. An integer where the configuration expects a list is a syntax error. A well-formed link whose target is absent is instead a reference problem. An inferred tag can guide navigation without establishing that the corresponding claim is true. The document body and declared metadata are distinct from the features derived from them.

## Closure and discovery

Interpretation produces a concept's seed feature set. Directed rules such as folder-to-tag and status-to-tag can add features; synonyms can be represented by implications in both directions if that is the intended rule. Graph reachability supplies an extensive, monotone, idempotent closure on a fixed finite feature graph. A temporal enrichment adds features from recorded dates. If the whole enrichment step only adds features on a finite carrier, repeated enrichment reaches a fixed point. Applying the same operation once more at that fixed point cannot add a separate layer of features; a broader view would require a different rule or scope. The finite computation does not establish the general categorical model.

Build indices from the resulting features so readers can locate documents by tag, folder, type, or status. The draft proposes Jaccard similarity for related pages and a simple score with weights of 1 for tags, 0.5 for links, 0.3 for facts, and 0.1 for year features. These are chosen signals for discovery and review, not evidence of truth, authority, or quality. Changing the rules or weights changes what the index makes visible.

## Publication boundaries

The design proposes HTML pages and navigable indexes, JSON representations, RDF for querying, an OpenAPI description, and Markdown handed off to Pandoc for document rendering. These are proposed projections from shared data, not a guarantee that a single historical version implemented all of them. Configuration was meant to keep identity and routing, inclusion rules, interpretation, and export selection separate. Adding an annotation interpreter, a closure rule, a discovery metric, and an output renderer are therefore different changes.

The old draft's `python -m src.cli publish` command and `semiotic.config.yml` example are not instructions for current releases. This note describes the design; the section's maintained publication services own current usage, validation, and release. Generating files from a corpus is distinct from authorizing their publication.
