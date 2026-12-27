# SolGridBot

Early 2025 Solana grid bot prototype built with TypeScript, Vite, Express, and Drizzle.

> **Looking for the active production platform?**
> This prototype evolved into **[OpenGrid](https://opengrid.us)** — non-custodial automated trading across virtually every chain and asset (multi-chain crypto and stocks), where users and AI agents can automate any trading strategy they can imagine — custom automated rules, grids, DCA, momentum, mean reversion, scalping, TWAP, volume, and AI-driven workflows — with private keys kept in the AWS KMS Policy Signer (Policy Vault) deployed in your own cloud account (no browser or mobile wallet connection), plus:
> - **Free Solana Paper Trading Grid Bots:** https://opengrid.us/paper-trading
> - **Free Solana Paper Leverage (devnet Jupiter Perps, up to 500x):** https://opengrid.us/paper-leverage
> - **Non-Custodial Solana Volume Bot:** https://opengrid.us/volume-bot
> - **Public Hosted MCP Server for AI Agents:** `https://mcp.opengrid.us/mcp` ([Quickstart](https://docs.opengrid.us/mcp-quickstart.html))
> - **Full Documentation & Calculators:** https://docs.opengrid.us/
> - **Official iOS App (Apple App Store):** https://apps.apple.com/us/app/open-grid-app/id6757411193
> - **Official Android App (Google Play):** https://play.google.com/store/apps/details?id=com.opengrid.myapp
> - **How a Solana Grid Bot Works:** https://docs.opengrid.us/articles/02-how-a-solana-grid-bot-works.html
> - **Grid Spacing & Profit Calculator:** https://docs.opengrid.us/tools/grid-spacing-profit-calculator.html

## Development

```bash
npm install
npm run dev
```

Built by [OpenGrid](https://opengrid.us). MIT licensed.


## Related OpenGrid Open-Source Tools

- [solana-paper-trading-mcp](https://github.com/aidenrichtwitter-glitch/solana-paper-trading-mcp) — free Solana paper trading for AI agents over MCP: paper grid bot + Jupiter Perps devnet paper leverage.
- [solana-jupiter-grid-bot](https://github.com/aidenrichtwitter-glitch/solana-jupiter-grid-bot) — paper-by-default Solana Jupiter grid trading bot starter with an offline grid spacing, break-even and fee calculator.
- [jupiter-perps-paper-trading](https://github.com/aidenrichtwitter-glitch/jupiter-perps-paper-trading) — Jupiter Perps devnet paper leverage toolkit with an offline liquidation, margin, borrow and PnL calculator.
