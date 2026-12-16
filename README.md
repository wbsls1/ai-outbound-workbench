# AI Outbound Call Workbench

An open-source AI outbound calling workbench for small businesses: FreeSWITCH handles the calls, a Python bridge orchestrates ASR, LLM dialogue and TTS, and a local web console manages scenarios, schedules and compliance checks.

## Why

Small local businesses (gyms, clinics, shops) still make reminder and follow-up calls by hand. This project explores a self-hosted, low-cost stack that keeps call data on your own machine instead of a SaaS platform.

## Architecture

- **FreeSWITCH** — SIP calling only (dialplan + gateway config templates)
- **bridge/** — Python service: call sessions, ASR client, LLM client, TTS providers, scenario engine, scheduler, compliance checks
- **scripts/** — health checks, daily sync, start/stop helpers (Windows + shell)
- **tests/** — unit tests for compliance, scenarios, scheduler and phrase library

## Status

Early stage, actively developed. The public repository is being cleaned up and documented; configuration is provided via `.env.example` (copy to `.env` and fill in your own keys — never commit real credentials).

## Getting started

```bash
cp .env.example .env   # fill in your own API keys and SIP settings
docker compose up -d
```

## Compliance note

Outbound calling is regulated. This project includes compliance checks (calling windows, do-not-call handling) and is intended for legitimate business use with proper consent. You are responsible for complying with local laws.

## License

MIT
