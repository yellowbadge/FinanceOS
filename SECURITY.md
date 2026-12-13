# Security Policy

FinanceOS is a local-first desktop app: the backend binds to loopback only and
is not designed to be exposed to a network. Most classes of remote attack
don't apply, but we still want to hear about anything that does.

## Reporting a Vulnerability

Please report security issues privately using GitHub's
[private vulnerability reporting](https://github.com/yellowbadge/FinanceOS/security/advisories/new)
rather than opening a public issue. This repository has it enabled, so you
can file an advisory directly from the Security tab.

Include:
- A description of the issue and its impact
- Steps to reproduce (a minimal repro is ideal)
- The version/commit you tested against

We'll acknowledge reports as soon as we can and follow up once a fix is
confirmed.

## Scope

In scope: the FastAPI backend (`services/api`), the Tauri desktop shell
(`apps/desktop`), and this repository's CI/release pipeline.

Out of scope: third-party dependencies (report those upstream), and anything
requiring local code execution on a machine that's already compromised — the
backend trusts its own local filesystem and the Tauri sidecar handshake by
design.
