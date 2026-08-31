# Kalo OpenAPI Extensions Standard

## Overview

The Kalo OpenAPI Extensions standard defines vendor extension features (`x-` prefixed properties) for enriching OpenAPI schemas within the Kalo ecosystem. These extensions carry metadata between plugins that produce and consume OpenAPI specifications, enabling richer downstream generation without coupling plugins to each other.

## Standard Versions

Version | Status | Description
--------|--------|------------
1.0.0   | Draft  | Initial release with `x-ref-model` feature

## Features

### `x-ref-model`

Marks a foreign key property with the name of the target entity. Enables type-agnostic FK resolution without relying on naming conventions or field format.

**Scope:** OpenAPI schema property

**Example:**

```yaml
components:
  schemas:
    Task:
      type: object
      properties:
        assignee_id:
          type: string
          format: uuid
          x-ref-model: Membership
        project_id:
          type: string
          format: uuid
          x-ref-model: Project
```

When a downstream plugin encounters a property with `x-ref-model`, it knows the field is a foreign key referencing the named entity. This is particularly valuable for aliased relationships where the field name does not match the target entity (e.g., `assignee_id` references `Membership`, not `Assignee`).

## Declaring Support

Plugins that emit or consume these extensions declare support in their `plugin.yaml` using the features mechanism (see ADR-005, ADR-007):

```yaml
features:
  "@kalo-build/standard-kalo-openapi-extensions":
    - x-ref-model
```

## standard.yaml

The canonical machine-readable definition lives in [`standard.yaml`](standard.yaml).

## Related

- **ADR-004** -- Standards as an Ecosystem Primitive (`kalo-plugin-registry/docs/decisions/004-standards-ecosystem-primitive.md`)
- **ADR-005** -- Features Mechanism (`kalo-plugin-registry/docs/decisions/005-features-mechanism.md`)
- **ADR-007** -- Unified Feature Identifiers in Standards (`kalo-plugin-registry/docs/decisions/007-unified-feature-identifiers-in-standards.md`)

## License

This project is licensed under the MIT License.
