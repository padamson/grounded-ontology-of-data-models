# Domain and Scope

This chapter works **Step 1** of [*Ontology Development 101*](https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html)
(Noy & McGuinness, 2001 — "N&M") for GODM. Step 1 is scoping, not
modeling: no classes go in yet. The output is a set of decisions (what the
ontology is about, what it is for, the questions it must answer, who
maintains it, and what it leaves out), the competency questions written as
data, and the empty schema those decisions will fill.

```admonish quote title="Noy & McGuinness 2001 — §Step 1"
We suggest starting the development of an ontology by defining its
domain and scope. That is, answer several basic questions:

- What is the domain that the ontology will cover?
- For what we are going to use the ontology?
- For what types of questions the information in the ontology should
  provide answers?
- Who will use and maintain the ontology?

The answers to these questions may change during the ontology-design
process, but at any given time they help limit the scope of the model.
```

## The domain

Data modeling is the discipline of formally specifying the structure,
meaning, and integrity constraints of data. Every data model separates
the **model** (the rules and vocabulary describing what records may
exist) from the **datasets** that conform to it.

In practice, data models are organized across three classical levels of
abstraction (following the ANSI/SPARC architecture and standard
modeling practice):

- **Conceptual models** state the domain's entities and relationships
  independent of any storage engine or serialization format (an entity-
  relationship diagram or a domain ontology).
- **Logical models** formalize those concepts into classes or record
  types, attributes, keys, cardinality, and validation rules in a
  schema language (LinkML, OWL, SHACL, JSON Schema).
- **Physical models** specify engine-specific storage structures,
  column types, constraints, and migrations (Postgres DDL).

Models also differ by representation paradigm (graph/RDF, relational,
document/hierarchical, frame/object) and by **world assumption**. OWL
operates under the **open-world assumption (OWA)**: a missing fact is
unknown, not an error, so OWL is suited to inference and classification.
SHACL, JSON Schema, Postgres DDL, and `panschema verify` operate under
the **closed-world assumption (CWA)**: a missing required value or a
dangling reference is a violation, so they are suited to validation and
storage. That split is why one conceptual or logical schema is routinely
projected into several target models, and why each projection drops
constraints the target language cannot express.

Within that discipline, GODM's domain is **data models as artifacts**:
an OWL ontology, a LinkML schema, a JSON Schema, a SHACL shapes graph,
and a relational (DDL) schema are all data models in this sense. GODM
covers four things about them:

- **The models themselves**: the language each is written in, its
  abstraction level (conceptual, logical, or physical), and its world
  assumption (open-world or closed-world).
- **The elements and constraints they are made of**: classes, slots
  (relations and attributes), enumerations and their permissible values,
  types, rules, and the structural and value constraints that make a
  model prescriptive (identifiers, cardinality, regex patterns,
  referential integrity, and containment).
- **The relations between models**: one model *derived from* another (a
  JSON Schema or Postgres DDL projected from a LinkML schema, or a
  migration derived for schema evolution), one *a version of* another,
  an element of one model *projected into* or *aligned with* an element
  of another, and an element *grounded in* a term of an upstream
  ontology.
- **The datasets that conform to them**, and the verification that says
  whether one does.

The subject is the data model as a kind of thing, whatever language or
paradigm it uses. That puts GODM beside the LinkML metamodel, the OWL
vocabulary, and OMG's Ontology Definition Metamodel rather than in
competition with them: those define how to author a model in a given
formalism, whereas GODM describes models, their elements, their
lineage, and their conformance once they are written.

## What it is for

GODM has two uses, and they pull on different halves of the ontology.

The first is a **shared vocabulary for data-modeling tools**. The first
consumer is [panschema](https://github.com/padamson/panschema), which
renders documentation pages for LinkML and OWL schemas and uses the same
handful of words on every page: schema, class, slot, enumeration, dataset,
instance, conformance. Those words need one definition each, held
somewhere other than the tool's templates. That use draws on GODM's classes
and their descriptions, the half of the ontology written before any data
exists.

The second is **statements about particular models**: that this JSON Schema
was generated from that LinkML schema at that release, that this dataset
conforms to it, that this class is grounded in that CCO term. Other schemas
can make these statements in GODM's terms instead of in free text. That use
draws on instance data, and it is the one the competency questions below
test.

<a id="jargon-tbox-and-abox"></a>

```admonish note title="Jargon: T-box and A-box"
The **T-box** is the terminological part of an ontology: its classes, its
slots, and the constraints between them. The **A-box** is the assertional
part: records about particular things, stated in the T-box's terms. In
LinkML the schema is the T-box and an instance data file is an A-box. GODM's
first use reads its T-box; its second writes A-boxes.
```

```admonish quote title="Noy & McGuinness 2001 — §Step 1, Competency questions"
One of the ways to determine the scope of the ontology is to sketch a
list of questions that a knowledge base based on the ontology should
be able to answer, **competency questions** ([Gruninger and Fox 1995](http://www.eil.utoronto.ca/wp-content/uploads/enterprise-modelling/papers/gruninger-ijcai95.pdf)).
These questions will serve as the litmus test later: Does the
ontology contain enough information to answer these types of
questions? Do the answers require a particular level of detail or
representation of a particular area? These competency questions are
just a sketch and do not need to be exhaustive.
```

## Competency questions

A competency question needs a knowledge base to be asked of, so the first
decision is the **worked example**: the A-box GODM is built to describe, and
the one Appendix A will hold. It is the wine package, the worked example of
the [ontology-authoring-template](https://github.com/padamson/ontology-authoring-template)
this repository was created from, taken at its `v0.2.1` release. The
package has most of what the domain section lists:

- a LinkML schema with three releases (`v0.1.0`, `v0.2.0`, `v0.2.1`);
- three models panschema generates from it and the package publishes: an
  OWL ontology in Turtle, a SHACL shapes graph, and a JSON Schema;
- nine classes, eight of them grounded in BFO or CCO terms, slots that
  point at other classes and slots that hold values, five enumerations,
  and one rule;
- datasets that conform to the schema, five that deliberately do not, and
  a benchmark that conforms to a different schema altogether.

It has no relational schema. Panschema generates Postgres DDL from the same
release, and a first migration that creates it, so the worked example adds
both. Neither is published by the wine package; both are generated from
its `v0.2.1` release with panschema 0.6.0.

The questions are data from the start. Each one is a record of the
[cqa contract](https://github.com/padamson/cqa-schema) for
competency-question benchmarks, paired with the specification of its
correct answer.

<a id="jargon-cqa"></a>

```admonish note title="Jargon: a cqa benchmark"
**cqa** is a small LinkML schema for competency questions with their
answers. A record holds the question, its `ground_truth` in prose, the
`answer_kind` (a lookup, a comparison, a closed-world negative, and so on),
and the `expected_anchors`: the records in the target graph that a correct
answer has to reach. A file of these records is a benchmark that a
retrieval system, or a person, can be scored against.
```

{{#include listings/godm-benchmark-v1.yaml caption="Sketching thirteen competency questions as records, with the anchors each answer owes"}}

The pins at the top {{#callout target}} fix the claims to one graph at one
version. Every anchor is written bare and expands against GODM's namespace,
so `wine-schema-v0.2.1` names a GODM record *about* the wine schema, not a
record in wine's own graph. Each question names the check a correct answer
must survive {{#callout kind}}, and the anchors {{#callout anchor}} are the
records it has to reach. None of those records exists yet. Every anchor is
a promise that the worked example will mint a record under that id by
Chapter 7, which makes the anchor lists the first inventory of what
Appendix A must contain.

Read together, the thirteen questions are a demand signal for the rest of
the build:

- **Models, languages, levels, and world assumptions** (cq-01, cq-02,
  cq-12), and **versions** as records in their own right (cq-09, cq-10).
  cq-12 forces GODM to distinguish open-world from closed-world models
  and logical from physical ones, not only list format names.
- **Derivation and schema evolution** between models (cq-01, cq-11), and
  **projection** of elements across formats: what the wine schema's `Wine`
  class becomes in each derived model (cq-07). Derivation is not lossless,
  and GODM has to be able to say so: of the four derived models, only the
  SHACL shapes graph keeps wine's rule that an exceptional or poor verdict
  carries a rationale (cq-08).
- **Elements, constraints, and facets**: a slot whose range is a class
  relates one record to another, and a slot whose range is a type or an
  enumeration holds a value (cq-06) — the line OWL draws between object
  and datatype properties, asked of a LinkML schema. cq-13 adds
  identity, cardinality, referential integrity, and regex pattern
  constraints (`id` and `made_from_grape`).
- **Grounding** of an element in an upstream term (cq-05).
- **Conformance**, both ways. A dataset conforms to a schema at a version
  (cq-02, cq-03); a dataset that does not has a finding that says why. The
  finding is the outcome of a verification some tool performed, and the
  answer has to cite it {{#callout cite}} (cq-04). That commits GODM to
  modeling verification as an act, not as a property of the dataset.
- A **closed-world negative** (cq-09): nothing joins the verdict rule to
  the `v0.1.0` release {{#callout absence}}. The question can only be
  answered if an element and a release are separate records with a
  relation between them, and whether a rule that persists across releases
  is one record or one per release is a decision for Chapter 4.

Two questions are missing from the file on purpose: "What is a slot?" (or
any other term a tool prints a definition for) and "Which kinds of data
model does GODM distinguish?" GODM's schema answers both before any
instance exists. They are the first use from the section above, and there
is no record to anchor them to, so they stay prose and the file says so in
a comment.

## Who uses and maintains it

I maintain GODM. Its first user is panschema, which reads the T-box for the
words on its pages; after that, any schema in the same ecosystem that wants
to record where its artifacts came from and what they conform to, in terms
another tool can read. It is maintained the way any versioned schema is:
the `version:` field is the source of truth, each release is a matching git
tag, and a consumer pins a release and upgrades deliberately.

## What it does not model

The questions bound the scope as much by what they leave out as by what
they ask. Deliberately out:

- **Packaging and publication.** Manifests, dependencies, lockfiles, and
  versioned documentation sites are how tools move schemas around, not part
  of what a data model is. cq-03 mentions that the wine package depends on
  cqa, and the anchor is the conformance, not the dependency. (Schema-level
  import, such as `imports: [linkml:types]` or `owl:imports`, is a
  different relation — between models, not packages — and waits for a
  worked example that imports another domain schema.)
- **The tools themselves.** A tool appears only as the thing that performed
  a derivation or a verification. Its commands, options, and output file
  layout stay out.
- **The contents of datasets.** GODM describes a dataset, what it conforms
  to, and what a verification found. It does not restate the records
  inside it; cq-04's ground truth names the wine `mystery-red`, and no
  anchor does.
- **Running databases, physical tuning, and queries.** A migration is a
  schema-evolution artifact derived from a schema. Applying it, the state
  of the database it was applied to, indexes, partitioning, storage
  engines, and runtime views or queries stay out.
- **Data governance and row-level lineage.** Stewards, access policies,
  SLAs, and data-quality profiling belong in a governance or provenance
  companion ontology, not here.

Four terms are not out but wait for a worked example that needs them: a
**key** (unique within one dataset) as distinct from an **identifier**
(unique everywhere), since every wine record carries an identifier and
none a key; **incremental migrations**, since panschema 0.6.0 writes only
the first one; a **type** defined by the schema rather than built into
LinkML, since wine defines none; and **semantic alignment** (exact, close,
narrow, or broad mappings between two independently authored models), as
distinct from the derivation projection cq-07 tests.

What GODM borrows from the ontologies that already cover part of this
ground, and where it has to stand alone, is Chapter 2's subject.

```admonish quote title="Noy & McGuinness 2001 — §3, three fundamental rules"
1. There is no one correct way to model a domain — there are always
   viable alternatives. The best solution almost always depends on
   the application that you have in mind and the extensions that you
   anticipate.
2. Ontology development is necessarily an iterative process.
3. Concepts in the ontology should be close to objects (physical or
   logical) and relationships in your domain of interest. These are
   most likely to be nouns (objects) or verbs (relationships) in
   sentences that describe your domain.
```

## On iteration

The first rule bites early here. Whether a schema's release is a separate
data model or the same model at a different version, whether an element is
one record across releases or one per release, and whether conformance is a
relation or the outcome of an act all have viable answers, and the
questions above already lean on some of them (cq-04 on the act, cq-09 on
separate records). The anchors are promises against the model as it is
imagined now. When a later chapter changes the model, the anchors change
with it, and the change is recorded in the chapter that makes it.

The third rule matters more for GODM than for most ontologies, because its
users print its terms. The words in the questions (schema, slot, dataset,
conforms) are the words tools already use, and Chapter 3 starts from them.

## The starting point

Step 1 touches the schema only enough to record the decisions above.

{{#include listings/godm-yaml-v1.yaml caption="Recording the domain and purpose while every section stays empty"}}

The domain and purpose live in the schema's own `description`
{{#callout domain}}, and only there: the BFO and CCO prefixes already show
the grounding, and the method is this book's story, not the artifact's. The
`classes`, `slots`, and `enums` sections {{#callout empty}} are present and
empty, and everything after this chapter adds to this one file, one N&M
step at a time.
