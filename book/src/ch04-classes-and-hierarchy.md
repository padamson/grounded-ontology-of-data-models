# Classes and Hierarchy

This chapter applies **Step 4** of *Ontology Development 101* (Noy &
McGuinness, 2001) to GODM.

```admonish quote title="Noy & McGuinness 2001 — §Step 4"
There are several possible approaches in developing a class hierarchy
(Uschold and Gruninger 1996): A *top-down* development process starts
with the definition of the most general concepts in the domain and
subsequent specialization of the concepts. A *bottom-up* development
process starts with the definition of the most specific classes, the
leaves of the hierarchy, with subsequent grouping of these classes into
more general concepts. A *combination* development process [...] defines
the more salient concepts first and then generalizes and specializes
them appropriately.
```

<!--
CHARTER: Promote the Step 3 terms into classes and an is_a hierarchy,
each domain class grounded in its BFO/CCO category via subclass_of
(rdfs:subClassOf to the external term — the Biolink-established
pattern), not a wrapper class.

SECTION OUTLINE:
  - Foundational anchors (abstract classes grounded in BFO/CCO).
  - The is_a hierarchy (domain classes specialize the anchors).
  - The grounding pattern (subclass_of to the external URI).

CARRIED-IN DEFERRALS -> this step:
  [ ] from ch01 cq-09/cq-10: decide whether a schema's release is a
      separate data model or the same model at a version, and whether an
      element that persists across releases (wine's verdict rule) is one
      record or one per release; cq-09's negative needs an element and a
      release to be separate records joined by a relation
  [ ] from ch01 (the two prose-only questions, "What is a slot?" and
      "Which kinds of data model does GODM distinguish?"): the schema
      answers both, so every class's description is one sentence a tool
      can print as the term's definition
  [ ] from ch01 (shared vocabulary for tools): decide whether a tool's
      surface list (`applies_to` — which surfaces print a term) lives as
      an annotation in GODM or in a wrapper schema in the consuming tool
  [ ] from ch01 cq-12 / cq-13: decide how abstraction level (conceptual,
      logical, physical), world assumption (open-world, closed-world),
      and slot constraints (identifier, multivalued, pattern) are
      modeled (enums/slots on DataModel and Slot vs. separate classes)

AUTHORING CHECKLIST:
  [ ] freeze a new godm-yaml-vN listing tag in the same change
  [ ] {{#diff}} from the prior tag, with context=N sized so each hunk
      shows its enclosing class/section header (note: stripped # CALLOUT
      lines consume context, so add a couple extra)
  [ ] jargon blocks at first use; every # CALLOUT gets a {{#callout}}
  [ ] LESSON (Step 4): verify upper-ontology CATEGORY fit, not just IRI
      existence (the Quality-in-ICE error); build the graph viz and
      treat island nodes as bugs.
  [ ] demand check: what does the worked example need at this step?
-->
