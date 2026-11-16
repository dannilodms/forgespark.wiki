# My Software Factory Manager wiki

This wiki teaches two things:

- **[[Deploy your own instance]]**: how to put the system on a server, from an empty account at each provider to a first login.
- **[[Switch a provider]]**: what each outside service has to offer, and what changes when you replace it with another.

## State of this wiki

The repository has no application code yet, and nobody has deployed the system. The guides say what is already decided, in the order it will be done. Each step carries one of these marks:

| Mark | Meaning |
| --- | --- |
| **Ready** | You can do it today. |
| **Decided** | What to do is decided. The file or the command that does it is not written yet. |
| **Open** | A choice is still to be made. The step says which. |

A step moves to **Ready** when the file it uses is merged into `main`. Its commands are added here then.

## Where the rules live

This wiki explains how to do things. The repository says what is true and why:

| What | Where |
| --- | --- |
| Every outside service, why it was chosen, what it costs and what is set there | [`docs/providers.md`](https://github.com/dannilodms/software-factory-manager/blob/main/docs/providers.md) |
| What each environment runs, the servers, secrets and backup | Environments, in [`CODING_STANDARDS.md`](https://github.com/dannilodms/software-factory-manager/blob/main/CODING_STANDARDS.md) |
| How a change reaches `main` and the servers | Pipeline, in [`CODING_STANDARDS.md`](https://github.com/dannilodms/software-factory-manager/blob/main/CODING_STANDARDS.md) |
| The reasons behind the environments | [ADR-0019](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0019-three-environments-with-staging-on-a-server-created-on-demand.md) |
| The reasons behind backup and production files | [ADR-0020](https://github.com/dannilodms/software-factory-manager/blob/main/docs/adr/0020-postgresql-backed-up-by-pgbackrest-and-production-files-in-backblaze-b2.md) |
| Build, configuration and local development | [`README.md`](https://github.com/dannilodms/software-factory-manager/blob/main/README.md) |

When this wiki and the repository disagree, the repository is right and the wiki is fixed.

## Rules for editing

- **No secret.** This wiki is public. It never holds a key, a token, a password or a passphrase, and no value that works as one. Addresses, host names, regions and bucket names are fine.
- **Nothing untried written as tried.** A step that nobody has run keeps the mark **Decided**, even when its command looks obvious.
- **One home for a fact.** A price, a plan or a version stays in the repository. This wiki links to it.

The wiki is a Git repository of its own:

```
git clone https://github.com/dannilodms/software-factory-manager.wiki.git
```
