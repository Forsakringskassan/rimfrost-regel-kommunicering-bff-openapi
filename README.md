# OpenAPI-specifikation för kommunicering BFF

Beskriver API:t mellan `rimfrost-regel-kommunicering-fe` och `rimfrost-regel-kommunicering-bff`.

- BFF:en ska implementera det genererade interfacet från `rimfrost-regel-kommunicering-bff-openapi-jaxrs-spec` (Maven).
- FE:n ska generera TypeScript-typer med `openapi-typescript` från `openapi.yaml` på en release-tagg.
