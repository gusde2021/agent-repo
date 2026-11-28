# MintGuard — the AI agent that verifies on-chain before you sign

A personal AI agent that screens every NFT and token mint or claim before a human signs anything. Its one rule: verify everything on-chain first — never trust the website.

## The problem
Mint announcements on websites and social posts often lie: a site can say "mint not open yet" while the contract is already minting, show a fake token address, or hide that a contract is a honeypot.

## How it works
1. Reads the contract directly — source verification, totalSupply / minted counter, mint price and phase. A rising counter means minting is live, whatever the site says.
2. Screens the token — holder concentration, honeypot / blacklist / mintable flags, liquidity, and whether a token using a famous name or ticker is the genuine contract or an impostor.
3. Shows one preview with the exact cost in USD. The agent cannot sign anything itself — the human approves each action. After a mint it checks the receipt's Transfer event, then revokes approvals that are no longer needed.

## Real catches
- A mint whose FAQ said "not open" while the on-chain counter was rising.
- A honeypot token with blacklist and zero liquidity, marketed as an AI agent token.
- A fake-USDT address on a phishing site impersonating a major exchange.

## zkVerify angle
Every claim the agent makes is a checkable statement about on-chain data. The next step is attaching a zero-knowledge proof to each verdict, so "this mint is safe to sign" becomes a claim anyone can verify without trusting the agent.

## Status
Running daily for my own wallets. Built and operated by a solo user in Indonesia. The zkVerify Agent Games entry (Wildcard track) has closed for submissions; results are pending while the agent keeps screening mints and claims in daily use.
