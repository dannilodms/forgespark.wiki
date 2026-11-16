# Switch a provider

What each outside service has to offer, and what changes when you replace it with another. The providers this project chose, with the reasons and the prices, are in [`docs/providers.md`](https://github.com/dannilodms/software-factory-manager/blob/main/docs/providers.md).

**No switch has been done yet.** Each section says what is decided. What nobody has tried is said as such.

## How hard each switch is

| Provider | A switch changes |
| --- | --- |
| [LLM provider](#llm-provider) | Configuration only, when the new one speaks the Chat Completions format |
| [File storage](#file-storage) | Configuration and the settings of the new bucket. The files have to be moved |
| [Backup storage](#backup-storage) | The configuration of pgBackRest |
| [E-mail](#e-mail) | Configuration when the new one is reached over SMTP, without bounce reports. Code for anything else |
| [Login providers](#login-providers) | Configuration for the three that exist. Code for a new one |
| [Server](#server) | `deploy/cloud-init.yaml`, the workflows that create a server, and the DNS records |
| [Domain and DNS](#domain-and-dns) | Records set by hand, and every place that holds the address |
| [Hosted monitor](#hosted-monitor) | Two checks at the new service and one configuration value |

## Every switch

Whatever the provider, a switch has the same four parts:

1. **Create what is needed at the new provider**, with the settings its section lists.
2. **Change the values in the GitHub Environments**, `staging` and `production`: a secret for what is secret, a variable for the rest. When the name of a variable changes, `.env.example` changes in the same pull request, and the new value is set in both environments before the merge.
3. **Update [`docs/providers.md`](https://github.com/dannilodms/software-factory-manager/blob/main/docs/providers.md)** in the same pull request: the section of the provider and its row in the summary table.
4. **Record the decision.** When an ADR names the provider you are leaving, the new choice is a decision too, written in [`docs/adr`](https://github.com/dannilodms/software-factory-manager/tree/main/docs/adr).

Close the old account only after production has run on the new provider.

## LLM provider

**What the system needs.** A provider that answers in the OpenAI Chat Completions format, streamed answers included. It should also offer a call that spends no tokens, such as listing its models, which the health report uses to check it.

**What you change.** Three configuration values: the base address, the key and the model. No code.

**When that is not enough.** A feature that exists only in the native API of a provider, such as fine control of prompt caching, needs an adapter written for that provider.

**Also.** The scheduled tests of the LLM adapter use a key of their own. Development, the pipeline and staging never call a real provider: they use the stand-in written in the repository.

Reasons: [ADR-0004](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0004-llm-providers-and-agents-over-http.md).

## File storage

**What the system needs.**

- The S3 API, and nothing that one server alone offers. The backend uses the AWS SDK for Go v2.
- Signed URLs that expire, for uploads and downloads, and a signed URL for each part of an upload in parts.
- One private bucket that accepts cross-origin requests from the origin of the app only.
- Object versioning, with old versions removed after 30 days. Production relies on it to recover a file deleted or overwritten.
- A host name that the browser can reach. The bytes never pass through the API.

**What you change.**

- The configuration of the backend: the endpoint, the bucket, the key and the public host name of the storage. The backend signs each URL for that host name.
- The Content-Security-Policy that Caddy sets. It takes the host name of the storage from configuration, so it follows the value above.
- The settings of the new bucket: private, versioning, the rule that removes old versions, and the cross-origin rule.

**Not written yet.** How to move the files that already exist from the old bucket to the new one.

**Not proven yet, for any provider.** The default checksum of the AWS SDK for Go v2, a signed URL for each part of an upload in parts, and the lifecycle rule set through the S3 API. The walking skeleton tries them against Backblaze B2. If one fails there, this project moves to Scaleway or OVHcloud.

Reasons: [ADR-0017](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0017-files-in-garage-reached-directly-by-the-browser.md) and [ADR-0020](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0020-postgresql-backed-up-by-pgbackrest-and-production-files-in-backblaze-b2.md).

## Backup storage

**What the system needs.** An S3-compatible bucket that pgBackRest can write to, at a company other than the one that hosts the server.

**What you change.** The configuration of pgBackRest: the endpoint, the bucket and the key. The passphrase that encrypts the backups stays the same, and is never stored in the bucket.

**Mind the 30 days.** A new bucket starts with no history. The old one holds the only way back to a moment before the switch until 30 days have passed.

**Not written yet.** The steps of this switch, and how the monthly restore test is pointed at the new bucket.

Reasons: [ADR-0020](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0020-postgresql-backed-up-by-pgbackrest-and-production-files-in-backblaze-b2.md).

## E-mail

The backend sends through one interface with two adapters, chosen by configuration:

| Adapter | Used in | Reports a bounce |
| --- | --- | --- |
| `smtp` | Development, tests and staging, pointed at Mailpit | No |
| `resend` | Production, through the API of Resend | Yes, to an operation under `/api` |

**To a provider reached over SMTP.** Choose the `smtp` adapter in the configuration and give it the server of the new provider. No code. You lose the bounce reports: no e-mail is ever marked as `bounced`.

**To a provider reached through its own API.** A new adapter, which is code. To keep what `resend` does, it sends the identifier of the e-mail record as the idempotency key, stores the identifier the provider returns, and has an operation that receives bounces and verifies their signature.

**Also.** The new provider asks for its own DNS records to prove that the domain may send e-mail. The login code depends on e-mail: while e-mail is down, people log in through the login providers only.

## Login providers

**What exists.** Google, Microsoft and GitHub, each with one registered application for each environment. The backend runs the OAuth 2.0 authorization code flow and validates the ID token. GitHub issues no ID token, so its verified e-mail is read from its API.

**Changing an application** (a new client secret, a new redirect address): the client identifier and secret in the configuration. No code.

**Adding a provider other than the three.** Not decided. It is code.

**What happens to the people.** The system stores, for each user, the stable identifier each provider gives the account. A user can have several providers linked. A person who loses one provider logs in through another with the same verified e-mail, or with a login code.

Reasons: [ADR-0011](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0011-login-through-external-providers-with-a-server-side-session.md).

## Server

**What the system needs.**

- A Linux virtual machine that runs Docker, prepared by a cloud-init file.
- A command-line tool that creates and destroys a server, because three workflows do it: staging, the staging sweep and the monthly restore test.
- Billing by the hour, so the staging server costs money only while it exists.
- A reserved IP address that moves from one server to the next, for staging.
- A firewall that opens ports 22, 80 and 443, and no other.

**What you change.**

- `deploy/cloud-init.yaml`, where the system image is recorded.
- The workflows that create a server. Each installs the command-line tool of the provider at an exact version, written in the workflow file.
- The secret that lets those workflows create a server, and the SSH key of the deploy user.
- The A records, which point at the new addresses.

**Moving production.** The files are not on the server, so only the database moves. Create the new server from `deploy/cloud-init.yaml`, restore the latest backup there, publish, and then point the A record at it. Each staging server is a rehearsal of the first part: it comes up from the same file.

**Not written yet.** The steps to restore by hand, which this move depends on.

Reasons: [ADR-0019](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0019-three-environments-with-staging-on-a-server-created-on-demand.md).

## Domain and DNS

**What the system needs.** A registrar and a DNS host. Neither needs an API: the records are set once, by hand, because the staging server keeps a reserved IP address.

**Changing the registrar or the DNS host.** Create the same records at the new one. They are listed in [`docs/providers.md`](https://github.com/dannilodms/software-factory-manager/blob/main/docs/providers.md).

**Changing the domain.** The address is held in more places than the DNS:

- The host names in the configuration: the app and, in staging, the files and the e-mail.
- The redirect address of every login application.
- The sending domain at Resend, with its DNS records, and the address of the bounce webhook.
- The cross-origin rule of the files bucket, which names the origin of the app.
- The HTTP check of the monitor.

Caddy gets the certificates of the new host names by itself.

## Hosted monitor

**What the system needs.** An HTTP check, a check that waits for a signal and warns when the signal does not come, and a warning by e-mail.

**What you change.**

- At the new service: the HTTP check on `/up` at the production address, and the check that waits for the signal of each backup.
- In the configuration: the address each backup signals when it ends.

## Not covered

- **GitHub.** The repository, the pipeline, the container registry and the secrets are all there. Leaving it is not planned.
- **Let's Encrypt.** Caddy gets and renews the certificates by itself. Nothing is configured.
- **Telemetry.** Production runs no telemetry containers yet. When it does, the OpenTelemetry Collector stands between the system and what stores the telemetry, so moving to another backend changes the configuration of the collector and no code ([ADR-0012](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0012-opentelemetry-for-observability-and-a-separate-audit-log.md)).
