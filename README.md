<p align="center">
  <img src="assets/banner.svg" alt="Abzarino Security Labs — open-source security and DevSecOps tooling" width="100%">
</p>

<h3 align="center">Defensive, zero-dependency security tools for developers who ship fast 🛡️</h3>

<p align="center">
  <img alt="Focus" src="https://img.shields.io/badge/focus-AppSec%20%C2%B7%20DevSecOps%20%C2%B7%20AI%20security-8A2BE2">
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white">
  <img alt="SARIF" src="https://img.shields.io/badge/SARIF-2.1.0-blue">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

Hi 👋 — this is the home of **Abzarino Security Labs**. We build small, sharp, **open-source security tools** that run anywhere Python runs, need no extra packages, never send your code anywhere, and plug straight into **GitHub Code Scanning** via SARIF.

## 🚀 Open-source tools

| Tool | What it does | Highlights |
|---|---|---|
| 🧠 **[mcp-warden](https://github.com/iliyaghobady403-ops/mcp-warden)** | Security auditor for **MCP servers, AI-agent skills and tool schemas** | Tool-poisoning & prompt-injection detection, Unicode tag-character smuggling decoder, leaked API keys, unpinned `npx`/`uvx`, Docker-socket mounts · GitHub Action |
| 🔐 **[repo-sentinel](https://github.com/iliyaghobady403-ops/repo-sentinel)** | Scanner for **leaked secrets, git history, GitHub Actions & Dockerfiles** | 55 secret detectors + entropy, `--staged` & `--history` modes, pwn-request / script-injection checks, Dockerfile hardening, HTML & SARIF |
| 🏅 **[secgrade](https://github.com/iliyaghobady403-ops/secgrade)** | **A+ → F** security grade for your **website or API** | Headers, CSP quality, cookies, CORS reflection, TLS, SPF/DMARC/CAA, copy-paste fixes for Nginx, Cloudflare, Express & Next.js |
| 🧭 **[envdrift](https://github.com/iliyaghobady403-ops/envdrift)** | Catch **.env drift** before it breaks your deploy | Cross-checks code (8 languages) ↔ `.env.example` ↔ `.env.*` ↔ docker-compose ↔ GitHub Actions · client-bundle secret leaks · test keys in prod · `.env.example` generator |
| 🔒 **[lockguard](https://github.com/iliyaghobady403-ops/lockguard)** | **Supply-chain review** for dependency changes | Typosquats, hijacked releases, install scripts, git/HTTP sources, dependency confusion, license conflicts · npm / PyPI / Cargo / Go · PR diff mode |
| ⚡ **[hookshield](https://github.com/iliyaghobady403-ops/hookshield)** | **Sign, replay & attack-test webhooks** locally | Stripe, GitHub, Slack, Shopify, Svix, Twilio · forged/tampered/stale/replayed delivery probe with A+→F grade · "why is my signature invalid?" diagnosis · handler code audit |

## ⚡ Try them in 30 seconds

~~~bash
pip install git+https://github.com/iliyaghobady403-ops/mcp-warden.git    && mcp-warden --user-configs
pip install git+https://github.com/iliyaghobady403-ops/repo-sentinel.git && repo-sentinel . --history
pip install git+https://github.com/iliyaghobady403-ops/secgrade.git      && secgrade https://your-site.com --fix nginx
pip install git+https://github.com/iliyaghobady403-ops/envdrift.git      && envdrift .
pip install git+https://github.com/iliyaghobady403-ops/lockguard.git     && lockguard . --base origin/main
pip install git+https://github.com/iliyaghobady403-ops/hookshield.git    && hookshield probe stripe http://localhost:3000/webhook
~~~

## 🧭 Principles

- **Defensive only** — read-only checks for systems you own or are authorised to assess.
- **Zero dependencies** — pure standard library, installs in seconds, easy to audit.
- **CI-native** — SARIF 2.1.0, exit-code gates, composite GitHub Actions, pre-commit hooks.
- **Actionable** — every finding comes with a concrete fix, not just a warning.

## 🤝 Contribute

Found a false negative, a new attack pattern, or want another platform in the fix generators? Issues and PRs are very welcome — every rule ships with a positive and a negative test.

⭐ If these tools save you from a leaked key, a poisoned agent, a broken deploy or a forged webhook, a star helps others find them.
