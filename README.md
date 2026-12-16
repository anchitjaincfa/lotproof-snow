# LotProof Snow

A mobile-first proof-of-service app for small snow removal crews, based on the [December 15 Ideabrowser email](https://mail.google.com/mail/u/?authuser=anchit.jain%40berkeley.edu#all/1a279fea032b9731).

## User and job
An owner/operator with 1-10 drivers needs a searchable record of each commercial lot visit. A driver records arrival and departure photos, work performed, and times in seconds. A client receives a concise account of the visit. Photos document observations; they do not conclusively prove that plowing or salting occurred.

## Build sequence
1. **Interactive device-only preview:** Mobile driver capture, desktop-friendly log, client/site setup, real photo selection, local times, search, visit detail, and JSON export. Data stays in this browser. SMS opens a draft in the user's messaging app; the app never labels it sent. Pass when a visit survives reload and can be found and exported.
2. **Durable capture:** Organization-scoped accounts and roles, server database, private object storage, immutable original photos, append-only audit events, and an IndexedDB upload outbox with idempotent retries. Record device and server times, optional GPS and accuracy, source, and SHA-256. Flag large timestamp gaps and captures outside configured site radius. Pass when a visit made offline syncs once, with matching photo hashes, and cross-organization reads fail.
3. **Client delivery:** Expiring, revocable proof links; server-side SMS; explicit recipient consent; STOP/HELP; quiet-hours policy; callbacks, failure, and retry. Begin US business-text registration before production SMS. Pass when an opted-in recipient gets a working link and revoked links fail.
4. **Evidence and operations:** Export original images, hashes, metadata, delivery events, and corrections. Define retention with counsel, monitor failures, and test camera/location on real iPhone and Android devices. Pass when export opens offline and includes the full revision history.

## Data
Organization, user/role, crew, client, site (address/timezone/radius), visit (state/services/notes), photo (phase/object key/device and server times/hash/GPS/source), delivery (recipient/consent/provider status), append-only audit event. Server access must be scoped by organization. Corrections create versions rather than replacing original evidence.

## Release boundaries
The initial Vercel deployment is a product preview. It has no shared backend, automated SMS, or insurance-grade evidence. Preview and production must use separate resources. A private GitHub repository does not make a Vercel URL private. Billing, routing, continuous GPS tracking, and a native app are outside v1. The email's $49 per crew monthly price is a hypothesis.
