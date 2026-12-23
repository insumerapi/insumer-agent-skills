# InsumerAPI plugin for Claude

InsumerAPI is wallet auth for AI agents. It answers one question: does this wallet meet this condition right now? The answer is a signed yes or no, and balances are never returned. Ask Claude things like "does this wallet hold at least 100 USDC on Base", "does it own an NFT from this collection", "is it a registered ERC-8004 agent", "build a trust profile for this wallet" or "what discount does this wallet get at this merchant".

Every attestation and trust profile is signed twice: ES256 and a post-quantum ML-DSA-65 signature. Anyone can check it against the published keys without calling InsumerAPI again.

## What it contains

**MCP server `insumer`**: connects the hosted InsumerAPI MCP server at `https://api.insumermodel.com/mcp`. It needs no account and no API key. Its eleven tools are the public signing keys, condition attestation, compliance templates, wallet trust profiles (single and batch), the merchant and token directories, a discount check, discount-code validation, and `insumer_ask`, which answers questions about using InsumerAPI from its public documentation (its answers are written by an AI model, Claude, run by Anthropic). None of them writes to a blockchain or moves funds. The server is shared, so the three tools that produce signed results (`insumer_attest`, `insumer_wallet_trust`, `insumer_batch_wallet_trust`) draw on a daily limit that resets at 00:00 UTC.

**Skills** (instructions only; no scripts):

| Skill | What it does |
|---|---|
| `insumer-hosted-tools` | How to call the eleven hosted tools well: chain IDs, display-unit thresholds, reading the signed result, and what to do when the shared daily limit runs out |
| `insumer-jwks-verify` | How to verify a signed InsumerAPI response offline against the public keys, with code recipes for JavaScript and Python |

## Network endpoints and data

The plugin itself contacts one place: the hosted MCP server.

| Component | Calls | Sends |
| ------ | ----- | ----- |
| MCP server `insumer` | `https://api.insumermodel.com/mcp` | The tool arguments Claude passes: wallet addresses, conditions (chain, contract address, threshold), merchant IDs, discount codes, and any question passed to `insumer_ask` |

The skills contain no code that runs on their own. The verification recipes in `insumer-jwks-verify`, if you choose to run them, fetch the public key set from `https://insumermodel.com/.well-known/jwks.json` and send nothing else.

The plugin reads nothing from your machine, asks for no API key and stores nothing. Nothing in it sends a transaction, makes a payment, signs anything with the user's wallet, or moves funds.

InsumerAPI does not store wallet addresses or conditions from verification requests. A question passed to `insumer_ask` is sent to Anthropic, whose AI model Claude writes the answer; InsumerAPI does not store the question or the answer. No other tool uses an AI model. Privacy policy: https://insumermodel.com/privacy-policy/

## Links

- Documentation and REST API reference: https://insumermodel.com/developers/
- MCP server source (MIT): https://github.com/insumerapi/mcp-server-insumer
- Open-source verifier for JavaScript and Python (MIT): https://github.com/insumerapi/insumer-verify
- Support: support@insumermodel.com

## License

MIT
