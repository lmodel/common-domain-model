---
type: Service
id: https://w3id.org/lmodel/common-domain-model/knowledge/workflows/main
title: Build and test (main.yaml)
description: The workflow that lints the schema, runs the tests on Python 3.10 to 3.14 and checks the adapt copy, on every pull request and push to `master`.
genre: reference
resource: .github/workflows/main.yaml
about:
  - https://w3id.org/lmodel/common-domain-model/knowledge/datasets/common-domain-model-linkml-schema
  - https://w3id.org/lmodel/common-domain-model/knowledge/datasets/adapt-copy
sources:
  - id: main.yaml
    resource: .github/workflows/main.yaml
generated:
  by: process:ktl-librarian
  at: "2026-12-21T12:38:46Z"
status: draft
---

# Build and test (main.yaml)

The job runs in `.linkml/`, installs from `uv.lock`, lints the schema on Python 3.13, runs `just test` on Python 3.13 alone, and `just _test-python _test-examples` on the other four, and checks the adapt copy.[^main.yaml]

[^main.yaml]: .github/workflows/main.yaml
