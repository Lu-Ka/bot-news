# Bot-News — Design Summary

## Overview

A daily AI-powered news aggregator that crawls Reddit and X (Twitter), filters and synthesizes relevant content using Claude Sonnet, and delivers concise briefings via Telegram.

## Architecture

| Decision | Choice |
|----------|--------|
| **Delivery** | Telegram (one message per topic) |
| **Sources** | Reddit (official API, free) + X (RSS bridge/search, best-effort) |
| **AI processing** | Hybrid filter (engagement threshold → Claude Sonnet scoring → synthesis) |
| **Hosting** | GitHub Actions (public repo, unlimited minutes) |
| **Language** | Python with `uv` package manager |
| **Config** | YAML file (topics, keywords, subreddits) |
| **State** | GitHub Actions cache (deduplication, last-run timestamp) |
| **Dependencies** | Renovate (auto-merge minor/patch, PR for major) |
| **Secrets** | `.env` for local dev + GitHub Actions secrets for prod |
| **Testing** | Smoke test (full pipeline with mocked API responses) |

## Schedule

| Trigger | Cron (UTC) | Purpose |
|---------|-----------|---------|
| Daily digest | `30 6 * * *` | Morning briefing at ~8:30 AM Paris |
| Breaking check | `*/30 * * * *` | Alert if urgency ≥ 8/10 |
| Manual | `workflow_dispatch` | On-demand via GitHub UI/CLI |

## Pipeline Flow

```
Fetch (Reddit API + X RSS search)
  → Pre-filter (Reddit: ≥5 upvotes; X: pass all)
  → LLM scoring (relevance 1-10 + urgency 1-10)
  → Synthesize briefing (group by topic, concise + detail)
  → Deliver to Telegram
  → Update cache (mark seen items)
```

## Topics (Day One)

```yaml
topics:
  - name: "Claude Code"
    reddit:
      subreddits: [ClaudeCode, AI_Agents, ClaudeAI]
      keywords: ["claude code", "claude cli", "anthropic"]
    x_rss:
      search_terms: ["claude code", "claude cli", "anthropic claude"]

  - name: "Security Vulnerabilities"
    reddit:
      subreddits: [netsec, Purpleteamsec, cybersecurity]
      keywords: ["CVE", "0day", "RCE", "vulnerability"]
    x_rss:
      search_terms: ["CVE-2025", "CVE-2026", "0day", "critical vulnerability"]
```

## Message Format (per topic)

```
🔒 Security Vulnerabilities — May 16

• Critical RCE in OpenSSH (CVE-2025-XXXX) — Pre-auth remote code
  execution affecting versions 9.x+. Patch released, exploitation
  in the wild reported by multiple researchers. [link]

• npm supply-chain attack targeting @azure packages — Malicious
  typosquatted packages discovered on r/netsec, removed within
  4 hours but ~2k downloads. [link]

• New Kubernetes privilege escalation via service account tokens —
  Affects default GKE configs, mitigation involves RBAC changes. [link]

⚠️ X source unavailable (RSS bridge timeout)
```

## Project Structure

```
bot-news/
├── .github/
│   └── workflows/
│       └── digest.yml
├── src/
│   ├── __init__.py
│   ├── sources/
│   │   ├── __init__.py
│   │   ├── reddit.py
│   │   └── x_rss.py
│   ├── scoring.py
│   ├── synthesis.py
│   └── delivery/
│       ├── __init__.py
│       └── telegram.py
├── tests/
│   └── test_smoke.py
├── config.yaml
├── main.py
├── pyproject.toml
├── .env.example
├── .gitignore
└── renovate.json
```

## Key Design Principles

1. **Resilient** — X failure never blocks the digest; missing sources noted in footer
2. **Cheap** — ~$5/month max (Claude Sonnet API), zero infra cost
3. **Low maintenance** — Renovate handles deps, GitHub handles scheduling
4. **Extensible** — new sources or delivery channels are one module away
