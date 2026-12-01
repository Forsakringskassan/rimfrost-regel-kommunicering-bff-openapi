# OpenAPI-specifikation för kommunicering BFF

Beskriver API:t mellan `rimfrost-regel-kommunicering-fe` och `rimfrost-regel-kommunicering-bff`.

- BFF:en ska implementera det genererade interfacet från `rimfrost-regel-kommunicering-bff-openapi-jaxrs-spec` (Maven).
- Ett GitHub-workflow i detta repo ska generera TypeScript-typer från `openapi.yaml` till en artefakt som FE:n använder, när API:t ändras.
