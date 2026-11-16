# Deploy your own instance

How to put the system in production: one server that is always on, published by GitHub Actions every time a change is merged into `main`.

**Nobody has done this deploy yet.** The repository has no application code, and only the GitHub repository exists at the providers. The steps below are in the order each one needs the ones before it. The marks **Ready**, **Decided** and **Open** are explained in [[Home]].

## What you end up with

| Piece | Where it runs |
| --- | --- |
| Caddy, the API, the worker and PostgreSQL | Containers on one server, described by `deploy/compose.production.yaml` |
| Files that people upload | A bucket at an S3 storage provider. The browser sends and fetches them directly |
| Database backups | A second bucket, at a company other than the one that hosts the server |
| E-mail | Resend |
| Login | Google, Microsoft and GitHub, or a login code sent by e-mail |
| LLM calls | A provider that speaks the Chat Completions format |
| Publishing | GitHub Actions: it builds the images, pushes them to the GitHub container registry and restarts the services over SSH |
| Secrets | The GitHub Environment `production` |

Production runs no seed, no Dex, no Mailpit, no Garage, no LLM stand-in and, for now, no telemetry containers.

## What you need before you start

- A GitHub account that owns a copy of the repository. The publish is a workflow of that repository, and its secrets live there.
- An account at each provider in the table below. The ones this project chose, with their prices, are in [`docs/providers.md`](https://github.com/dannilodms/software-factory-manager/blob/main/docs/providers.md). To use another, read [[Switch a provider]] first.
- A password manager, for the two secrets that can never be made again (step 9).
- The tools in Prerequisites, in the [`README.md`](https://github.com/dannilodms/software-factory-manager/blob/main/README.md), and the command-line tool of the server provider.

| Used for | This project uses |
| --- | --- |
| Repository, pipeline, container images, secrets | GitHub |
| The server | Hetzner Cloud |
| Production files and database backups | Backblaze B2 |
| The addresses of the system | A domain, at any registrar |
| HTTPS certificates | Let's Encrypt, through Caddy. No account is needed |
| Sending e-mail | Resend |
| Login | Google, Microsoft and GitHub |
| Calls to language models | Not chosen |
| Warning when the system or a backup stops | A hosted monitor, not chosen |

## 1. Prepare the repository on GitHub

**Ready.**

Set the repository as the GitHub section of [`docs/providers.md`](https://github.com/dannilodms/software-factory-manager/blob/main/docs/providers.md) lists:

- A ruleset on `main`: no direct push, a pull request with a squash merge, no force push, no deletion, and a merge only when the `Checks` check has passed.
- Secret scanning with push protection, turned on.
- Actions allowed only when pinned to a full commit hash, with a read-only token by default.
- Two environments, `staging` and `production`. `production` is restricted to `main`, so only a run of `main` can use its secrets.

The environments are filled in step 9.

## 2. Register the domain and choose the host names

**Open**: this project has not chosen a registrar. Any registrar works, because the records are set once, by hand, and nothing in the pipeline calls the registrar.

Production needs one host name, for the app, the API and MCP. The files have no record: the browser reaches them at the host name of the storage provider.

The A record is created in step 8, when the server has an address. The records Resend asks for are created in step 5.

## 3. Create the buckets

**Decided.** Not proven yet: the three things this system asks of the storage (see File storage in [[Switch a provider]]) were read in documentation and not tried against Backblaze B2.

| Bucket | Settings |
| --- | --- |
| Production files | Private. Object versioning on. Old versions removed after 30 days. Cross-origin requests accepted from the origin of the app only |
| Database backups | Private. Written by pgBackRest, which keeps 30 days |

Create one application key for each bucket, limited to that bucket. The keys are secrets: they go to step 9 and nowhere else.

The backups must be at a company other than the one that hosts the server, so losing that account does not lose them.

## 4. Register the login applications

**Decided.** The redirect address of each application is written with the login code.

Register one application at Google, one at Microsoft and one at GitHub, for the production address. Each gives a client identifier and a client secret, which go to step 9.

A login succeeds only for an e-mail that belongs to an existing user. The e-mail of the first user comes from the configuration (step 9).

## 5. Set up the e-mail

**Decided.** The sender address is not chosen, and the address of the bounce webhook is written with the e-mail code.

- Add the sending domain at Resend and create the DNS records it asks for (TXT, MX, CNAME).
- Create an API key.
- Point a webhook for bounces at the production address. Its signing secret goes to step 9.

## 6. Choose the LLM provider

**Open**: this project has not chosen one.

The provider has to speak the Chat Completions format. It is three values in the configuration: a base address, a key and a model.

## 7. Create the monitor

**Open**: the service is not chosen. It needs two kinds of check and a warning by e-mail.

- An HTTP check on `/up` at the production address. Caddy answers it with the status code of the readiness of the API and no body.
- A check that waits for a signal and warns when the signal does not come. Each backup sends that signal when it ends.

## 8. Create the server

**Decided.** `deploy/cloud-init.yaml` is not written. The region and the system image are not chosen.

Create the server with the provider's command-line tool, passing `deploy/cloud-init.yaml`. That one file prepares the server:

- Docker.
- The deploy user, with key login only. No password and no root login.
- The firewall: ports 22, 80 and 443, and no other.
- Automatic security updates.
- The timer that starts the backups.

Then point the A record of the app's host name at the address of the server. Caddy gets the HTTPS certificate by itself.

Change nothing on the server by hand without writing the same change into `deploy/cloud-init.yaml`, so a new server comes up the same.

## 9. Fill in the GitHub Environment

**Decided.** The list of variables is written with `.env.example`.

Every name in `.env.example` needs a value in the `production` environment: a **secret** for what is secret, a **variable** for the rest, such as a host name. The publish compares the names with the values it has and stops, before restarting anything, when one is missing.

What is known to be in that list:

| Value | Kind |
| --- | --- |
| The key that encrypts credential values | Secret. **Keep a copy in the password manager** |
| The passphrase of the backups | Secret. **Keep a copy in the password manager** |
| The key of the login code | Secret |
| The client identifier and secret of each login provider | Secret |
| The key of Resend and the signing secret of its webhook | Secret |
| The application key of each bucket | Secret |
| The key of the LLM provider | Secret |
| The SSH key of the deploy user | Secret |
| The e-mail of the first user | Variable |
| The host name of the app | Variable |
| The endpoint, the bucket and the public host name of the file storage | Variable |
| The base address and the model of the LLM provider | Variable |

GitHub never gives a secret back. The key that encrypts credential values and the passphrase of the backups cannot be made again: without the first, no stored credential can be read, and without the second, no backup can be restored. Neither is ever stored in the bucket of the backups.

## 10. Publish

**Decided.** The publish workflow is not written.

Merge a pull request into `main`. Once the checks pass on `main`, the workflow:

1. Builds the images, tags each with the hash of the commit and pushes it to the GitHub container registry.
2. Checks that every name in `.env.example` has a value.
3. Logs in to the server over SSH and writes the variables file, readable by the deploy user alone.
4. Pulls the images.
5. Takes a `pg_dump` when a migration is pending, and keeps the last three on the server.
6. Applies the migrations. The API starts only when they succeed.
7. Restarts the API and the worker.

A deploy restarts the single API instance. The API finishes the requests in flight before it exits, and Caddy holds new requests for up to 30 seconds until the new instance answers.

## 11. Check

**Decided.**

- `/up` at the production address answers 200.
- The monitor of step 7 shows the system as up.
- The first user logs in, through a provider or with a login code.

## After the first deploy

### Look at a branch before merging it

**Decided.** Give the pull request the `staging` label. A server is created with the branch on it, a fresh database and the seed data. It is destroyed when the label is removed or the pull request closes, and never lives longer than 24 hours.

Staging needs things of its own, set once:

- A reserved IP address, which moves from one staging server to the next.
- Three A records pointing at it: the app, the files (Garage) and the e-mail (Mailpit, behind a password).
- A private bucket that keeps Caddy's certificate data between one staging server and the next. Let's Encrypt refuses more than five identical certificates in a week.
- A second application at each login provider, for the staging address.
- The `staging` environment on GitHub, filled as in step 9.

Staging sends no real e-mail and calls no real LLM provider. A pull request from a fork is never published there.

### Go back to an earlier version

**Decided.** A manual workflow publishes an earlier commit of `main`. Migrations have no way back, so going back in the data is a restore.

### Restore a backup

**Decided.** The steps to restore by hand are written with the backup routine. Every month a scheduled workflow creates a server, restores the latest backup there, checks it and destroys the server.

### Add a configuration variable

Set its value in both environments, `staging` and `production`, before the merge. When one is missing, the publish stops before it restarts anything.

### Read the logs

In production, the output of the containers is read on the server. There are no traces or metrics of production yet.
