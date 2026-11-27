# OWLAPI 5 migration

The `protege-6` branches target **SWRLAPI 2.1.5-SNAPSHOT / OWLAPI 5.5.1**.
Use JDK 17 and Maven 3.9 for validation; the libraries compile to Java 11 bytecode.
This snapshot is separate from published Protégé 5 releases.

The [versioned migration guide](https://github.com/protegeproject/swrlapi-project/blob/protege-6/docs/owlapi5-migration.md) covers public API
compatibility, dependency ownership, literal normalization, reasoner lifecycle,
contributed libraries and supported reasoning boundaries. Use the
[sibling build guide](https://github.com/protegeproject/swrlapi-project/blob/protege-6/README.md) to build current producers and consumers
together. The core gate needs no Protégé installation.

The plugin targets unmodified Protégé 6.0.0-alpha-1; see its
[build and validation procedure](https://github.com/protegeproject/swrlapi-project/blob/protege-6/ops/runbook.md#prot%C3%A9g%C3%A9-6-plugin-experiment).
[Validation evidence](https://github.com/protegeproject/swrlapi-project/blob/protege-6/ops/runbook.md#last-validation) and the
[remaining roadmap](https://github.com/protegeproject/swrlapi-project/blob/protege-6/ops/roadmap.md) are maintained with the sources.

[BSD 2-Clause license](https://github.com/protegeproject/swrlapi-project/blob/protege-6/license.txt).
