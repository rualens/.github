<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rualens/rualens/main/docs/brand/rualens-horizontal-dark.svg">
    <img src="https://raw.githubusercontent.com/rualens/rualens/main/docs/brand/rualens-horizontal.svg" alt="RuaLens" height="56">
  </picture>
</h1>

**Open-source, self-hosted DMARC report analysis.**

RuaLens collects the DMARC aggregate (RUA) and failure (RUF) reports that mailbox providers send about your domains,
and turns them into dashboards that show who is sending mail as you, whether it passes SPF and DKIM, and what
receivers do with the mail that fails.

[Website](https://www.rualens.app) · [Documentation](https://docs.rualens.app) · [Live demo](https://demo.rualens.app) · [Roadmap](https://www.rualens.app/roadmap)

## What it does

- **Collects reports** from IMAP mailboxes or file uploads, and parses RFC 7489 / DMARCbis aggregate reports and
  RFC 6591 failure reports.
- **Shows your senders**: DMARC, DKIM and SPF pass rates over time, message volume, top sources with reverse DNS,
  country and ASN.
- **Guides the policy rollout** from `p=none` to `p=reject`, with DNS checks that flag common DMARC and SPF mistakes.
- **Works for teams**: organizations with owner, admin and viewer roles, and single sign-on through any OIDC provider.
- **Runs on your servers** with Docker Compose. Your reports never leave your infrastructure.

## Get started

```sh
git clone https://github.com/rualens/rualens.git
cd rualens/deploy
./setup.sh
docker compose up -d
```

Then open <http://localhost:8080>. The [documentation](https://docs.rualens.app) covers configuration, sources and
upgrades.

## Repositories

| Repository | Description |
|---|---|
| [rualens](https://github.com/rualens/rualens) | The application: core, worker, web UI and Docker Compose deployment |
| [docs](https://github.com/rualens/docs) | The documentation site, [docs.rualens.app](https://docs.rualens.app) |

## Contributing

Issues, ideas and pull requests are welcome. Read the
[contributing guide](https://github.com/rualens/rualens/blob/main/CONTRIBUTING.md) before you start, and report
vulnerabilities privately as described in the [security policy](https://github.com/rualens/rualens/blob/main/SECURITY.md).

RuaLens is licensed under the [AGPL-3.0](https://github.com/rualens/rualens/blob/main/LICENSE).
