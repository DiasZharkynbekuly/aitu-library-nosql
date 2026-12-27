# AITU Library — Advanced Databases (NoSQL), 2026–27

Team: Dias Zharkynbekuly, Eraly Zhanat (BDA-2509) · Topic 14: Library management

MongoDB data model of a university library: catalogue of titles with embedded copies and authors,
members, loans and reservations.

## Structure
- `docs/a3/erd.png`, `docs/a3/crd.png` — ERD and Collection Relationship Diagram for Assignment 3
  (vector versions: `erd.svg`, `crd.svg`, made with Graphviz)
- `data/samples/` — one sample document per collection (Extended JSON):
  `books.json`, `members.json`, `loans.json`, `reservations.json`

## Collections
| Collection | Embedded | References |
|---|---|---|
| books | authors[], copies[] (≤ 30), computed availableCopies, stats | — |
| members | computed activeLoans | — |
| loans | — | book {_id, title}, member {_id, fullName, cardNumber}, copyBarcode |
| reservations | — | book {_id, title}, member {_id, fullName, cardNumber} |
