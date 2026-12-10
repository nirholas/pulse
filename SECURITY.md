# Security policy

Report vulnerabilities privately through GitHub Security Advisories on this repository. Do not open a public issue for a security problem. Expect an acknowledgement within a few days.

Pulse stores only public on-chain and public market data. It holds no private keys. Keep API keys and the Telegram bot token in environment variables, never in the repo.

The JSON API is read-only but has no authentication and allows CORS from any origin. Do not expose it publicly without an authenticated proxy in front. Token names, symbols and descriptions come from the chain and are untrusted: they are escaped in the dashboard and never executed, and agents reading them should treat them as data.
