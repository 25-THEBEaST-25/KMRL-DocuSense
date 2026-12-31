# Security Policy

> **Note:** KMRL-DocuSense is a collaborative team project. This policy covers the public
> repository; operational deployment decisions rest with the team and the deploying organisation.

## Reporting a vulnerability

Please report security issues **privately** — do not open a public issue with exploit details.

- Preferred: GitHub's **"Report a vulnerability"** button under the **Security** tab (Private
  Vulnerability Reporting).
- Otherwise, open a minimal public issue requesting a private channel, with no exploit detail or
  sensitive data attached.

Include the affected version/commit, the issue and its impact, and reproduction steps.

## Data and secrets

- The system is designed to run **on-premises**; document embeddings use a local model so document
  content does not leave the network.
- API keys and connection settings live only in a local `.env` (git-ignored). `backend/.env.example`
  contains **placeholders only** — never commit real keys.
- Do not commit real KMRL documents, operational data, or personal information to the repository.

## Scope

This is a demonstration/engineering-initiative project. It has **not** been independently
security-audited. Deploy only in controlled environments with the team's review.
