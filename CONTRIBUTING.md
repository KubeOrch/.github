# Contributing to KubeOrch

Welcome! KubeOrch is a canvas-first workspace for designing, validating, and
operating applications on Kubernetes. This guide applies to every repository
in the [KubeOrch organization](https://github.com/KubeOrch) unless a
repository has its own `CONTRIBUTING.md`.

> **Interested in Point Blank Winter of Code 2026?** KubeOrch is
> taking part in PBWoC 2026; see the
> [project ideas and key dates](https://github.com/KubeOrch/community/tree/main/pbwoc/2026).
> Everything below applies either way.

## Repositories

| Repo | What it is | Stack |
|---|---|---|
| [core](https://github.com/KubeOrch/core) | API server, validation, templates, cluster access | Go 1.25, Gin, MongoDB |
| [ui](https://github.com/KubeOrch/ui) | Canvas and dashboard | Next.js, React, TypeScript, ReactFlow |
| [cli](https://github.com/KubeOrch/cli) | `orchcli`: local runtime and developer CLI | Go 1.25, Cobra |
| [docs](https://github.com/KubeOrch/docs) | [docs.kubeorch.dev](https://docs.kubeorch.dev) | Astro, Starlight |
| [community](https://github.com/KubeOrch/community) | Roadmap, governance, proposals, mentorship programs | Markdown |

## Set up your environment

Prerequisites:

- Go **1.25+** (core, cli)
- Node.js **22.19+** and npm (ui, docs)
- Docker with Docker Compose
- Optional for cluster work: [kind](https://kind.sigs.k8s.io/) or minikube

The fastest path for core and ui uses `orchcli`
([install instructions](https://github.com/KubeOrch/cli#installation)):

```bash
# Clone core and ui (or point at existing checkouts with --ui-path/--core-path)
orchcli init --fork-ui --fork-core

# Start MongoDB in Docker
orchcli start -d

# Terminal 1: Core API (http://localhost:3000/v1/api)
cd core && cp config.yaml.example config.yaml && go run .

# Terminal 2: UI (http://localhost:3001)
cd ui && npm install && npm run dev
```

Per-repository checks you should run before opening a PR:

| Repo | Checks |
|---|---|
| core | `make lint` and `make test` |
| cli | `go vet ./...` and `go test ./...` |
| ui | `npm run lint` and `npx vitest run` |
| docs | `npm run build` |

If setup fails, open an issue (or comment on the one you're working on) with
the exact command and error output. Setup problems are bugs too.

## Find something to work on

- **`good first issue`** marks small, well-scoped tasks for newcomers.
- **`help wanted`** marks tasks where maintainers would welcome help.
- **`pbwoc`** marks issues that are open to Point Blank Winter of Code
  contributors. It is a scope marker only and carries no points or rewards.
- **`size/xs` … `size/xl`** is a rough effort estimate, not a score.

Issues labelled `sprint/current`, `priority/critical`, or `area/security` are
usually already being handled by maintainers; ask before starting on them.

## Claim an issue

1. Read the issue and make sure you understand the acceptance criteria. Ask
   questions on the issue if anything is unclear.
2. Comment `/assign` to assign yourself. You can hold **one open assignment
   per repository** at a time. Comment `/unassign` if you can't continue.
3. You don't need to be assigned to explore or prototype, but if someone else
   already has an open PR for the issue, talk to them on the issue first.
4. If an assigned issue sees no activity for 7 days, maintainers may
   unassign it so someone else can pick it up.

Other bot commands: `/help` adds `help wanted`, `/cc @user` mentions someone.
`/close`, `/reopen`, `/label`, and assigning other people are maintainer-only.

## Make your change

- Keep each PR focused on one issue. Small PRs get reviewed faster.
- Add or update tests. Untested features do not exist.
- Update docs when you change behavior users can see.
- Follow the existing code style; run the linters listed above.
- Use [conventional commit](https://www.conventionalcommits.org/) messages,
  for example `fix(validator): reject empty container image`.
- Sign off your commits (`git commit -s`) to certify the
  [Developer Certificate of Origin](https://developercertificate.org/):
  `Signed-off-by: Your Name <your.email@example.com>`.

## Open a pull request

- Link the issue with `Fixes #123` in the PR description.
- Fill in the PR template, including the AI-usage checkbox.
- Open it as a draft if you want early feedback.
- CI for first-time contributors may need a maintainer's approval to run.

Maintainers aim to give a first response on issues and PRs within **three
working days**. If you haven't heard back after that, a single polite
follow-up comment on the PR is welcome. Please don't send direct messages
unless a maintainer asks you to.

## AI usage

AI tools are allowed, but you are the author of everything you submit. Read
the [AI Usage Policy](AI_POLICY.md) before opening your first PR.

## Code of Conduct

All contributors must follow our [Code of Conduct](CODE_OF_CONDUCT.md).
Report concerns to maintainers@kubeorch.dev.

## Security

Do not open public issues for vulnerabilities. Follow [SECURITY.md](SECURITY.md).

## Becoming a member

Contributors who make consistent, high-quality contributions, understand the
project's goals, and work well with others may be invited to join the
organization. See the
[contributor ladder](https://github.com/KubeOrch/community/blob/main/CONTRIBUTOR_LADDER.md).

Thank you for contributing to KubeOrch!
