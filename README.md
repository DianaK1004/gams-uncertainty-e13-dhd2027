# Uncertainty as Data: E13-based examples

> **Work in progress.** This repository is under active development alongside
> the paper; examples, structure, and documentation might continue to evolve.

Companion repository for a submission to **DHd 2027**: "Uncertainty as Data: A
Shared Model for Editions and Research Data in GAMS" (Korol, Galka, Tambuscio,
Hadden, Vogeler).

This repo contains two RDF examples illustrating the paper's shared pattern
for representing uncertainty using CIDOC-CRM's `E13 Attribute Assignment`,
drawn from two active GAMS projects:

- **GuDiE** — the digital edition of Philipp Gumpenhuber's theatre chronicles
- **Tartinians in Europe** — a prosopographical dataset on Giuseppe Tartini's
  circle, illustrated here with a Naumann–Tartini contact example

## What's here
```
examples/
  croner_teaching_example.ttl
  gumpenhuber_example.ttl       # mutually exclusive alternatives (Section 2.1)
  tartini_naumann_example.ttl   # graded/qualified uncertainty + preferred
                                # claims + selective flattening (Section 2.2, 3)
```
## Note on the data
Person identities, dates, and source references in `tartini_naumann_example.ttl`
are illustrative placeholders built around a real historical figure (Johann
Gottlieb Naumann) for demonstration purposes; they do not reproduce internal
GAMS project data or identifiers. `gumpenhuber_example.ttl` is adapted
similarly from the GuDiE project's modelling pattern.

**Affiliation:** Department of Digital Humanities, University of Graz.

## License 
CC-BY 4.0
