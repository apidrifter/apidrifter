# Public API conformance survey

Read-only GET requests against public APIs that publish their own OpenAPI document, checked with `apidrifter run`.

Columns: **body** = successful responses whose body does not match the documented schema;
**hard** = the subset a typed client would break on (wrong type, missing required field, forbidden field, disallowed null, wrong media type);
**media** = successful responses in an undocumented media type; **errors** = undocumented 3xx/4xx statuses, usually
auth or not-found cases the spec omits; **server** = 5xx, transient until reproduced; **input** = our own request
values were wrong, not the API's fault. Counts are distinct schema locations, not raw occurrences.

| API | Spec | Ops in spec | GET sent | 2xx | body | hard | media | errors | server | input | Reviewer note |
|-----|------|-------------|----------|-----|------|------|-------|--------|--------|-------|---------------|
| PeerTube (cpy.re) | [spec](https://api.apis.guru/v2/specs/cpy.re/peertube/5.1.0/openapi.json) | 186 | 25 | 8 | 72 | 3 | 0 | 16 | 0 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2023-03-06. 26 operations skipped for lack of example values. |
| BC Gov News API Service 1.0 (gov.bc.ca) | [spec](https://api.apis.guru/v2/specs/gov.bc.ca/news/1.0/openapi.json) | 27 | 11 | 8 | 32 | 30 | 0 | 2 | 1 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2021-06-21. 16 operations skipped for lack of example values. |
| Contribly (contribly.com) | [spec](https://api.apis.guru/v2/specs/contribly.com/1.0.0/openapi.json) | 44 | 14 | 11 | 51 | 9 | 0 | 1 | 1 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2023-03-06. 12 operations skipped for lack of example values. |
| CROssBAR Data API (ebi.ac.uk) | [spec](https://api.apis.guru/v2/specs/ebi.ac.uk/1.0/swagger.json) | 13 | 13 | 13 | 49 | 49 | 0 | 0 | 0 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2021-06-21. |
| U.S. EPA Enforcement and Compliance History Online (ECHO) - All Data (epa.gov) | [spec](https://api.apis.guru/v2/specs/epa.gov/echo/2019.10.15/swagger.json) | 16 | 3 | 2 | 20 | 19 | 0 | 0 | 0 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2021-07-05. 5 operations skipped for lack of example values. |
| API Reference - Ideal Postcodes (ideal-postcodes.co.uk) | [spec](https://api.apis.guru/v2/specs/ideal-postcodes.co.uk/3.7.0/openapi.json) | 26 | 12 | 4 | 4 | 0 | 0 | 5 | 0 | 4 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2023-03-06. 7 operations skipped for lack of example values. |
| Clubhouse API (clubhouseapi.com) | [spec](https://api.apis.guru/v2/specs/clubhouseapi.com/1/openapi.json) | 41 | 10 | 1 | 0 | 0 | 0 | 9 | 0 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2021-06-21. |
| ElevenLabs API Documentation (elevenlabs.io) | [spec](https://api.apis.guru/v2/specs/elevenlabs.io/1.0/openapi.json) | 19 | 9 | 2 | 37 | 7 | 0 | 7 | 0 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2023-04-12. |
| Zalando Shop (zalando.com) | [spec](https://api.apis.guru/v2/specs/zalando.com/v1.0/swagger.json) | 20 | 7 | 7 | 0 | 7 | 7 | 0 | 0 | 0 | Unreviewed, automated run. Spec is the apis.guru mirror updated 2018-09-27. 13 operations skipped for lack of example values. |

**7 of 9 APIs** returned at least one successful response whose body does not match their own spec. Strict count, hard violations only: **7 of 9**, 124 distinct schema locations. Totals: 265 body, 7 media, 40 error-documentation, 2 server, 4 input.

Dropped for lack of any successful response (usually an API that needs credentials after all): dnd5eapi-co ({"301":25}), twitter-com-legacy ({"400":19,"404":3,"410":3}), reverb-com ({"400":15,"404":4,"406":2}), mermade-org-uk-openapi-converter ({"404":4}), watchful-li ({"301":14}), telematicssdk-com ({"401":8,"404":1}).

Method: one GET request per operation, values from the spec's own examples or a small hand-written set, a delay between requests, a named User-Agent, and no credentials. Operations that needed values we could not supply were skipped. Each row's findings file in this directory lists every finding with the fix the engine suggests for the spec and for the implementation, and the observations file lists every request sent and the status it got.
