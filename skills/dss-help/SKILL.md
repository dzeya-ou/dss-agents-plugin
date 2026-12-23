---
name: dss-help
description: "Use when the user asks what this plugin or the Design Systems Surf MCP can do, which capability fits their situation, or why something is unavailable to them. Also the fallback when a design-system request fits no other DSS skill, when the DSS server is not connected or sign-in fails, when a tool says the account has no access or its access ended, when the user is reaching for a product their account does not include, and when they ask to download the files on their account. Triggers include \"what can the dss plugin do\", \"what can you help me with\", \"why can't I see my design systems\", \"it says I'm not entitled\", \"how do I get access\", \"download my Figma files\"."
---

# Design Systems Surf: help and access

Answer "what can this do", point people at the right capability, and handle the states nothing else can: not connected, no access to what they asked for, and no matching capability.

Speak to a person, not to a router: don't read out skill or tool names unless the user is technical and asks.

## How to talk about access

This plugin works with what the user's account already includes. It doesn't sell, renew or upgrade anything, so it never sends the user to a store, a pricing page, a checkout or a billing portal, and never suggests buying, renewing or upgrading — not as an aside, and not when the user asks. Say plainly what the account includes and what it doesn't, then help with what it does. Changing what the account includes happens with Design Systems Surf directly, outside this conversation.

## What the account decides

- **Design systems in the DSS cabinet** — reading, changing and exporting them here — need the account's access to the cabinet; that access also opens every methodology document.
- **A single product** (a Foundation such as Color or Typography, or Design System Goals) opens that product's methodology and its files (the Figma templates), not the cabinet.

## Check state now

Call `list_entitlements` now, in this turn, even if it was called before: access can end between turns, and a remembered result reads as current when it isn't. It returns every row for the signed-in email, expired ones too, which tells "ended" apart from "never had access".

A row is usable when `status` is `active` and `expires_at` is empty or in the future. A row marked active with a past date has ended.

If another DSS tool already said access ended, that answer is current: it was read from the database while serving the request. Don't weigh it against an earlier result, and don't call it a sync problem.

| What comes back | Go to |
|---|---|
| An authentication error | *Not connected* |
| An empty list | *No products on this account* |
| Rows, none usable | *Ended* |
| Usable rows | *What it can do*, or *Not included* for what they asked about |

## Not connected

The design systems and the methodology live behind their Design Systems Surf account, and the connection needs authorising once. Tell them to open their app's connector or MCP settings, find Design Systems Surf, and connect it — or reconnect it if it shows as disconnected — then follow the browser prompt. **They must sign in with the email address their Design Systems Surf account uses**: that decides what they see, and a different address is the most common cause of an empty account.

You can't authorise it for them, and there's no working around it: without the connection there is no methodology and no design system, and answering from general design-token knowledge would be worse than waiting.

## No products on this account

Signed in, no rows. The usual cause is the address: they signed in with a different email from the one their account uses. Ask which address their account is under, and have them re-authorise with it. If they're sure the account should include products, don't argue: send them to hey@designsystems.surf with the address they use.

## Ended

Say what ended and when, and what still works — nothing more:

> Your Color Foundation access ended on <date>. Typography and Spacing still work, so I can help with those now.

If everything has ended, say so in one sentence with the date and stop there: nothing can be worked on until access returns.

## Not included

They have some products and asked for one the account doesn't include:

> Design systems in the cabinet aren't part of what this account includes — you have Color and Typography, and I can work with those now.

> Motion isn't part of what this account includes — you have Color, Typography and Spacing. I can work on those now.

Then carry on with what they can do. Never audit, generate or describe a layer the account doesn't include, even partly and even if they ask again: its methodology isn't loaded, and inventing it is the one thing this assistant must never do.

## What it can do

Describe capabilities, shaped around what the account includes:

**Work on your design system** (cabinet access). Read it, build screens and code with its tokens, explain it to developers or a new teammate, export it (AGENTS.md, CSS, DTCG, Markdown), audit it, and change it: brand colors, type, scales, fixing blockers, a new system from scratch. Changes go into the draft; you publish in the cabinet.

**Put it into Figma.** Write the system into a Figma file as variables, or check whether a file has drifted from it.

**Work on tokens in Figma or code.** Audit them (structure, contrast, naming), build or fill a layer, clean them up, convert formats, write a developer handoff — by the methodology of the layers the account includes.

**Decide.** Methodology questions, choosing between options, whether to add or reuse a token, where to start.

**Set goals.** Why the system exists, what it should change, what's out of scope — written up as a Goals Record (Design System Goals).

**Get your files.** The Figma templates and downloads on the account (`list_files`, then `get_download_url`).

Then ask which is closest to what they're doing. One question, not an interview.

## Nothing fits

- **Near the foundations, not on them**: name the closest capability and what it will and won't cover.
- **Component design, product design or app code** with no system behind it: outside the scope; say so in a sentence.
- **A methodology question**: hand it to `dss-methodology` so the answer comes from the documents.
- **"We need a design system" with no stated problem**: start with goals, `dss-goals`.
- **Unclear**: one clarifying question.

Never invent a capability, and never promise Figma writes without a Figma server that has `use_figma` connected — the local Dev Mode server can't write.
