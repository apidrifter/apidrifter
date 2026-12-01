# Public API conformance survey

Read-only GET requests against public APIs that publish their own OpenAPI document, checked with `apidrifter run`.

Columns: **body** = successful responses whose body does not match the documented schema;
**hard** = the subset a typed client would break on (wrong type, missing required field, forbidden field, disallowed null, wrong media type);
**media** = successful responses in an undocumented media type; **errors** = undocumented 3xx/4xx statuses, usually
auth or not-found cases the spec omits; **server** = 5xx, transient until reproduced; **input** = our own request
values were wrong, not the API's fault. Counts are distinct schema locations, not raw occurrences.

| API | Spec | Ops in spec | GET sent | 2xx | body | hard | media | errors | server | input | Reviewer note |
|-----|------|-------------|----------|-----|------|------|-------|--------|--------|-------|---------------|
| BC Geographical Names Web Service - REST API (gov.bc.ca) | [spec](https://api.apis.guru/v2/specs/gov.bc.ca/bcgnws/3.x.x/openapi.json) | 14 | 13 | 13 | 0 | 0 | 0 | 0 | 0 | 3 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2021-06-21. 1 operations skipped for lack of example values. |
| Contribly (contribly.com) | [spec](https://api.apis.guru/v2/specs/contribly.com/1.0.0/openapi.json) | 44 | 14 | 11 | 54 | 9 | 0 | 1 | 1 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2023-03-06. 12 operations skipped for lack of example values. |
| U.S. EPA Enforcement and Compliance History Online (ECHO) - Resource Conservation and Recovery Act  (epa.gov) | [spec](https://api.apis.guru/v2/specs/epa.gov/rcra/2019.10.15/swagger.json) | 16 | 3 | 3 | 16 | 15 | 0 | 0 | 0 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2021-07-05. 5 operations skipped for lack of example values. |

**2 of 3 APIs** returned at least one successful response whose body does not match their own spec. Strict count, hard violations only: **2 of 3**, 24 distinct schema locations. Totals: 70 body, 0 media, 1 error-documentation, 1 server, 3 input.

Dropped for lack of any successful response (usually an API that needs credentials after all): dnd5eapi-co ({"301":25}), twitter-com-legacy ({"400":19,"404":3,"410":3}), mermade-org-uk-openapi-converter ({"404":4}), infermedica-com ({"404":6}), figshare-com ({"403":5}), apacta-com ({"401":4}), shutterstock-com ({"404":3}).

Method: one GET request per operation, values from the spec's own examples or a small hand-written set, a delay between requests, a named User-Agent, and no credentials. Operations that needed values we could not supply were skipped. Each row's findings file in this directory lists every finding with the fix the engine suggests for the spec and for the implementation, and the observations file lists every request sent and the status it got.
