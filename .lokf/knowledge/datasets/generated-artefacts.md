---
type: Dataset
id: https://w3id.org/lmodel/cis-controls/knowledge/datasets/generated-artefacts
genre: reference
title: Generated artefacts
description: "What the LinkML generators and `lokf adapt` write from the schema: `project/` (JSON Schema, OWL, SHACL, ShEx, JSON-LD, GraphQL, protobuf, SQL, TypeScript, Excel, Java, the merged-imports LinkML YAML and RDF Turtle), the Python dataclasses and Pydantic models in `src/cis_controls/datamodel/`, `docs/schema/` and `docs/elements/`, and `.lokf/schema/cis-controls.yaml`. None is edited by hand."
resource: project
isPartOf:
  - https://w3id.org/lmodel/cis-controls/knowledge/datasets/cis-controls-linkml-schema
sources:
  - id: justfile
    resource: justfile
    title: the gen-project, gen-doc and test recipes
  - id: generators.yaml
    resource: .linkml/generators.yaml
    title: the generators' settings
  - id: project
    resource: project
    title: the generated folders
  - resource: src/cis_controls/datamodel
    title: the Python models
  - resource: docs/schema
    title: the YAML gen-doc writes
  - id: pre-commit-config.yaml
    resource: .pre-commit-config.yaml
    title: the exclude pattern
  - id: project.justfile
    resource: project.justfile
    title: the gen-merged-schema and gen-rdf recipes
generated:
  by: process:ktl-librarian
  at: "2027-01-01T13:57:06Z"
status: draft
---

# Generated artefacts

Every file here is generated from `src/cis_controls/schema/cis_controls.yaml`, so a change starts in the schema and the recipes rewrite the rest.

`just gen-project` runs `gen-project` with `.linkml/generators.yaml` into `project/`, moves the Python dataclasses into `src/cis_controls/datamodel/`, and writes the Pydantic models beside them. It then runs `gen-java`, `gen-typescript` and `gen-owl` separately, because some generators ignore the configuration or cannot create their folders, as its comment says.[^justfile] `.linkml/generators.yaml` leaves out the Markdown generator and merges imports for the others.[^generators.yaml] `project/` holds a folder each for Excel, GraphQL, Java, JSON-LD, JSON Schema, OWL, the prefix map, protobuf, the merged-imports LinkML YAML, RDF Turtle, SHACL, ShEx, SQL and TypeScript.[^project] The Java folder holds one class per schema class, three in all.

`just gen-doc` writes `docs/schema/cis_controls.yaml` and the element pages under `docs/elements/`, which git ignores. `just lokf-adapt` writes `.lokf/schema/cis-controls.yaml`. `just test` regenerates the dataclasses too, and leaves no change, because the generated files carry no generation date.

Two more recipes write artefacts that `gen-project` does not: `just gen-merged-schema` writes one LinkML YAML with every import merged, into `project/linkml/`; `just gen-rdf` writes the schema as RDF Turtle into `project/rdf/`, since LinkML's own project generator has RDF switched off.[^project.justfile]

The pre-commit hooks leave these folders alone, and also the neighbours' copies, the release tools' lockfile and the sidecar's scripts, because no hook may rewrite a file the repository does not write by hand.[^pre-commit-config.yaml]

[^justfile]: justfile, the gen-project and gen-doc recipes
[^generators.yaml]: .linkml/generators.yaml, excludes and generator_args
[^project]: project, its folders
[^pre-commit-config.yaml]: .pre-commit-config.yaml, the exclude pattern and its comment

[^project.justfile]: project.justfile, the gen-merged-schema and gen-rdf recipes
