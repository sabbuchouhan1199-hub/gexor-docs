# V1 reference bridge — 2026-12-04

This repository is a reference archive, not a second active implementation authority. Keep all 15 original platform documents intact. The active Android requirements, technical decisions, implementation status, tests and version policy are maintained in [GEXOR-2.0/docs](https://github.com/sabbuchouhan1199-hub/GEXOR-2.0/tree/main/docs).

Verified historical baseline: build 122 (1.1.0), source commit 940b895, [CI run 47345525633](https://github.com/sabbuchouhan1199-hub/GEXOR-2.0/actions/runs/47345525633). Offline demo, encrypted configuration, same-signature APK updates and private build-labelled diagnostics were validated. Owner confirmed token persistence on the physical device. Live provider integration and full platform capabilities are not yet established.

The founder has directed that new V1 work starts from 1.0.1 and remains V1 through 1.10.10, including UI/UX. V2 requires separate approval. Android build codes remain increasing; older release labels remain historical. See the active [release gates](https://github.com/sabbuchouhan1199-hub/GEXOR-2.0/blob/main/docs/v1-docs/08-VERSIONING-AND-RELEASE-GATES.md).

Sanitation: all 16 pre-cleanup files scanned for common credential patterns; no matches. This is a snapshot pattern scan, not a full history audit. No documents deleted or rewritten; no secrets or device reports should be committed here.

## Foundation acceptance update — 2026-12-04
Build 123 (version 1.0.1), source 7543338, CI 47349230767: build/publish successful, 25 automated tests passed, source hygiene passed, zero advisory matches across 103 runtime components, signed upgrade retained encrypted credentials and API 26 launch passed. Physical reports under `reports/build-123/` in private GEXOR-CGDS contain 29 events across 2 batches, 19:39:50–19:40:40 IST, Android 11, two saved Gemini credential checks, one completed offline request and no recorded crash/failure. Same installation as build 122. No independent proof of GitHub token re-entry status for this specific upgrade; sync is confirmed. [Canonical acceptance record](https://github.com/sabbuchouhan1199-hub/GEXOR-2.0/blob/main/docs/v1-docs/09-FOUNDATION-ACCEPTANCE-AND-HANDOFF.md) records scope and outstanding limitations. Next development phase is 1.0.2, still V1. No historic reports or documents removed.
