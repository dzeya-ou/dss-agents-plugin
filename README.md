# Design Systems Surf

An [Agent Plugin](https://agent-plugins.org) for working on design systems with the DSS methodology: **your own system in the Design Systems Surf cabinet** — reading it, building with it, changing it, exporting it, putting it into Figma — and **tokens anywhere else**, in a Figma file or in code: auditing them, building a foundation layer, cleaning them up, handing them off. Plus the step before any of it: **deciding why the system exists**.

It works from the DSS methodology and the DSS editor's own engine, not from generic design-token advice. Changes to a cabinet system are made by the same engine the editor uses, so they follow its rules and run its checks.

Works in **ChatGPT**, **Codex** and **Cursor** — one package, read by all three.

## Requirements

- **A Design Systems Surf account.** The plugin works with what that account includes: design systems in the cabinet, and the methodology and files of the products on it — Design System Goals and the Foundation layers are separate products.
- **A Figma MCP server** — optional. Figma's **remote** server (`https://mcp.figma.com/mcp`, what the Figma app or plugin in your client's directory connects) can read and write, so it is the one you want if you expect variables written into your file. The **local Dev Mode** server that Figma Desktop binds is read-only.

  Without either, everything still works: you paste your token values and get text and code back to apply yourself.

## Install

**Codex and the ChatGPT desktop app** — install from this repository with the Codex CLI, then restart the app:

```
codex plugin marketplace add dzeya-ou/dss-agents-plugin
codex plugin add design-systems-surf@dss-agent-plugin
```

**Cursor** — put this repository in `~/.cursor/plugins/local/design-systems-surf` and run **Developer: Reload Window**.

**Any other MCP client** — the server on its own is `https://my.designsystems.surf/mcp/common`. You get the same tools without the guided workflows.

On first use the client asks to connect the `design-systems-surf` server. It opens a browser, you enter **the email address your Design Systems Surf account uses**, and confirm the code sent to it. That is the whole setup — no API keys, no configuration files.

## What it does

Ask in your own words.

**Your design system**
- *"Build this settings screen with our design system"* — reads the system's AGENTS.md and builds with its tokens
- *"Make our primary color #0057FF and fix whatever that breaks"* — changes the draft with the editor's engine and reports the checks before and after
- *"Create a design system for our banking app"* — a new system in your cabinet, set up from your brand inputs
- *"Audit our system"* — blockers, warnings, contrast and AI-readiness gaps, with the most important fix named
- *"Is it safe to change our base radius from 8 to 12?"* — what would move and which checks would fire, before you change it
- *"Explain our color system to the engineering team"* — a briefing built from the real tokens
- *"Export our tokens as CSS"* — AGENTS.md, CSS, DTCG or a Markdown spec, from the draft or a published version

**Figma**
- *"Put our design system into Figma"* — writes it as variables (collections, modes, aliases) after you confirm
- *"Is our Figma file in sync with the cabinet?"* — the differences, value by value

**Tokens in Figma or code**
- *"Audit my Figma variables"* — structural report by severity; contrast and naming on request
- *"Build a color foundation, my Figma file is empty"* — generated from your brand inputs, written after you confirm
- *"Clean up and restructure my tokens"* — a reviewed old→new map, applied only after you approve it
- *"Convert these tokens to DTCG"* / *"Generate a developer handoff"* — flags anything the target can't represent

**Questions and goals**
- *"Should this be a primitive or a semantic token?"* — options weighed against the methodology, with a recommendation
- *"Where do I start?"* — which foundations first, and in what order, for your product
- *"Help us set our design-system goals"* — the seven Goals decisions, stress-tested, compiled into a Goals Record

## How it behaves

**It never invents a value — or a direction.** A missing brand color or typeface is asked for. In the goals stage the same rule covers your problems, priorities and metrics.

**It says what it will change before a broad change**, and shows a large change as a plan you approve first. Every change to a cabinet system can be undone, and only the draft changes: you publish in the cabinet.

**It confirms before writing to Figma**, and afterwards reports exactly what was written.

**It measures contrast instead of assuming it**, and leaves the decision on a pair that falls short to you.

**Reference configurations are examples, not rules.** Your system's shape comes from your product, not from a template's counts.

## Privacy

The plugin's tools work only on your own account. Most of them read: your design systems, the products the account includes, their files and methodology documents, and 60-second download links. The rest change a design system you own, and only its draft: a published version never changes, and every change can be undone. Nothing is sent anywhere else. Sign-in is OAuth against your Design Systems Surf account; your client keeps the token. See the [privacy policy](https://designsystems.surf/privacy-policy).

## Troubleshooting

**"No products on this account."** The email you signed in with has no Design Systems Surf products attached. It is usually a different address from the one your account uses — reconnect the server and sign in with that one. If the address is right, write to hey@designsystems.surf.

**Something says your account does not include it.** Expected if your account has some products and not others — design systems in the cabinet, each Foundation layer and Design System Goals are included separately.

**Figma writes fail.** The local Dev Mode server cannot write — it exposes read tools only. Writing tokens into a file needs Figma's remote server (`mcp.figma.com`). Without any Figma server the plugin falls back to pasted values automatically, so nothing is blocked, it just becomes manual.

**Answers look generic.** They should never be. If the plugin answers a methodology question without loading the documentation first, that is a bug — please report it.

## Updating

The methodology and the tools are served, not bundled, so they update on their own. Plugin updates ship through this repository.

## License

Apache License 2.0 — see [LICENSE](LICENSE). The license covers this package (skills and manifests). The DSS methodology served by the MCP server is not part of it. "Design Systems Surf" and its logo are trademarks of Design Systems Surf and are not licensed for use by forks.

## Support

hey@designsystems.surf · [designsystems.surf](https://designsystems.surf)
