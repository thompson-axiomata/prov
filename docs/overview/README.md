# PROV-O at a glance

![PROV-O overview: Starting point; Expanded terms; Qualified relations](overview.svg)

Drawn from W3C PROV-O, 30 April 2013. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Starting point | Entity (3), Activity (1), Agent (4) |
| Expanded terms | Plan and bundle (2), Location (1), Role (1), Instantaneous event (4) |
| Qualified relations | Entity influence (5), Activity influence (4), Agent influence (4) |

## Relationships on the map

- Entity → `wasGeneratedBy` → Activity
- Activity → `used` → Entity
- Activity → `wasAssociatedWith` → Agent
- Entity → `wasAttributedTo` → Agent
- Agent influence → `hadPlan` → Plan and bundle
- Entity → `qualifiedDerivation` → Entity influence
- Entity → `qualifiedGeneration` → Activity influence
- Activity → `qualifiedAssociation` → Agent influence
- Instantaneous event → `hadRole` → Role
- Instantaneous event → `atLocation` → Location

## Specializations on the map

- Plan and bundle is mostly a kind of Entity
- Activity influence is mostly a kind of Instantaneous event

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
