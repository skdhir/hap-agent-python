# hap-agent (Python SDK)

Python SDK for the HTTP Agent Profile (HAP) gateway.

- Signs requests with your agent’s private key
- Sends `Sec-Client-Class: agent` + HAP headers
- Handles 402 Payment Required + credits + autopay
