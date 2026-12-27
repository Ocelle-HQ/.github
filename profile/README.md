<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/banner-light.svg" width="100%" alt="Ocelle. AI agents you can answer for. Every action traces back to a human.">
</picture>

Ocelle treats AI agents like junior employees. Each agent has a durable profile, a human sponsor, a job description written as policy, supervision through approval gates, and a track record. Every action an agent takes happens inside a workflow, is allowed by policy, and traces back to a named, accountable human.

We build this in two parts:

- **Open-source tools** that run on your own machine, under Apache-2.0. Each is useful on its own.
- **Hosted Ocelle**, an EU-hosted control plane that decides and records agent work. This is the paid product, and it is in development.

## Projects

| Project | The question it answers | Status |
|---|---|---|
| **[Ocelle Muster](https://github.com/Ocelle-HQ/muster)** <br> Conformance CLI for the files that define an agent, with a [GitHub Action](https://github.com/Ocelle-HQ/muster-action) | Do my agent files say what I think, and does the model follow them? | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-available.svg" height="22" alt="Available:"><br>2.0.0 in preparation |
| **[Ocelle Components](https://github.com/Ocelle-HQ/ocelle-components)** <br> Design tokens, styles and 53 web components | What should agent tooling look and feel like? | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-pre-release.svg" height="22" alt="Pre-release:"><br>Public. 1.0.0 on npm is next |
| **[Ocelle Studio](https://github.com/Ocelle-HQ/studio)** <br> Local desktop and dashboard app for spec-driven projects | What are my agents working on, and what did the checks find? | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-in-development.svg" height="22" alt="In development:"><br>Public |
| **Ocelle Workflows** <br> An open workflow format, a local runner and an editor | What process must agent work follow, and who signs off? | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-in-development.svg" height="22" alt="In development:"><br>Not public yet |
| **Ocelle Workspaces** <br> CLI that runs each agent step in a throwaway sandbox | Can the agent only touch what the process allows? | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-in-development.svg" height="22" alt="In development:"><br>Not public yet |
| **Ocelle Basket** and the **verifier** <br> Signed, pinned agent artifacts, and an offline checker for the audit trail | Is this the artifact that was approved, and can I prove it without trusting Ocelle? | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-planned.svg" height="22" alt="Planned:"><br>Ships with hosted v1 |
| **Hosted Ocelle** <br> The control plane: workflows, policy, identity, ledger | Who allowed this, who did it, and who is accountable? | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-in-development.svg" height="22" alt="In development:"><br>Closed source |

### What each one does

**Ocelle Muster** checks the plain-text files that define an agent: persona, skills, operating procedures, tool manifests, memory and agent cards. The static check runs offline and is deterministic. The behavioral check grades a model you bring against what the files declare. It is a CLI with exit codes, so it fits in CI. It asks for no login and sends no telemetry. [Documentation](https://ocelle-hq.github.io/muster/)

**Ocelle Components** is the design system behind every Ocelle interface: `@ocelle/tokens`, `@ocelle/styles` and `@ocelle/elements`. It includes the canvas, node and board elements for a workflow editor, and it is tested with visual regression, mutation testing and accessibility gates.

**Ocelle Studio** is one local application for people who work with agents. It reads your project files and has no account and no hosted part. It starts as a read-only viewer for Spec Kitty and [Spec Kit](https://github.com/github/spec-kit) projects and for Muster reports, and gains a workflow editor and live runs in later releases.

**Ocelle Workflows** lets you write, check and run a workflow yourself, for free: roles, states, steps, approval gates and [Cedar](https://www.cedarpolicy.com/) guards in one YAML document. The kernel that runs it locally is the same one hosted Ocelle uses.

**Ocelle Workspaces** is the execution side. The agent stays in a sandbox and only what policy allows gets out: egress, secrets and budget are enforced at the edge, on your own runner.

## Roadmap

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/roadmap-board-dark.svg">
  <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/roadmap-board-light.svg" width="100%" alt="Roadmap board. The tables below give the same content as text.">
</picture>

The open-source releases and hosted v1 are built side by side. We do not publish dates. The order is fixed, and each release has a concrete "ready when".

### Open-source releases

| # | Release | Ready when | Where we are |
|---|---|---|---|
| 1 | **Ocelle Muster 2.0** | `@ocelle/muster` 2.0.0 is on npm and the GitHub Action has a matching major version | Release in preparation. Muster 1.x is on npm today as `@garrison-hq/muster` |
| 2 | **Ocelle Components 1.0 and Ocelle Studio** | The three component packages are on npm at 1.0.0. Studio shows a Spec Kitty project, a Spec Kit project and a Muster report from a fresh clone | 53 elements built, publication pending. Studio's code base has landed and is moving to Ocelle components |
| 3 | **Ocelle Workflows** | The workflow contract is tagged v1. The local runner runs a starter workflow. Studio edits it | Format, schema and validators exist. Runner command line and editor are still to build |
| 4 | **Ocelle Workspaces** | Its v1 acceptance suite passes on Linux and there is a signed release | In development |

With release 3, the wire contracts and a catalog of starter workflows and policies become public too.

### Hosted Ocelle v1

v1 is a software-delivery workflow, from a feature request to a published pull request. It is done when this chain runs end to end:

1. An agent on probation picks up a feature request.
2. It runs on the customer's own runner.
3. Policy blocks an unknown network host, and the refusal is recorded.
4. Verification passes.
5. The named accountable human approves the result.
6. The pull request is published.
7. An auditor replays the ledger and verifies the signatures without trusting Ocelle.

| Building block | What it delivers | Status |
|---|---|---|
| Kernel | Workflow definitions, the decision engine, the append-only ledger, the Command API | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-built.svg" height="22" alt="Built"> |
| Identity and policy | Agent profiles with human sponsors, short-lived tokens, Cedar decisions on every transition | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-in-progress.svg" height="22" alt="In progress"> |
| Runner connection | Customer-hosted runners that connect outbound only and run signed work orders | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-in-progress.svg" height="22" alt="In progress"> |
| Basket | Only signed, pinned agent definitions can run | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-in-progress.svg" height="22" alt="In progress"> |
| Workspaces integration | A run gets exactly the egress, secrets and budget that policy allows | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-planned.svg" height="22" alt="Planned"> |
| Software-delivery workflow | The full chain above, with pull requests published through a GitHub App | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-planned.svg" height="22" alt="Planned"> |
| Tool gateway | A policy check on every tool call and its arguments | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-planned.svg" height="22" alt="Planned"> |
| Tenant isolation proof | Cross-tenant attack tests that fail when isolation is removed | <img src="https://raw.githubusercontent.com/Ocelle-HQ/.github/main/profile/assets/status-planned.svg" height="22" alt="Planned"> |

After v1: hosted runners, automatic probation and trust tracking, a decision knowledge graph, a community catalog and workflows beyond software delivery.

## Principles

1. **Agents are responsible, never accountable.** Every accountable party is a human.
2. **Fail closed.** Anything unknown, unresolved, missing or unsigned is refused.
3. **Decide once, enforce at the edge.** Policy is decided in the control plane and enforced where the agent runs.
4. **The agent never certifies its own work.** Verification steps and humans decide outcomes.
5. **Every action traces to a human.** Each recorded event names who acted and the human they acted for.

## Contributing

The open-source repositories are Apache-2.0 and take contributions under the [Developer Certificate of Origin](https://developercertificate.org/) (sign your commits off, no CLA). Start with the `CONTRIBUTING.md` of the repository you want to work on. To report a vulnerability, follow that repository's `SECURITY.md` and do not open a public issue; Studio is still getting both files.

<sub>Status as of late December 2026. "Ocelle" and the product names are trademarks and are not licensed by the code licences.</sub>
