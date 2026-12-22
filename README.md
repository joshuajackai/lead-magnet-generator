# Lead magnet generator

A free tool for firms that serve one profession. Answer a few questions about the profession you sell to and get 10 ranked lead magnet ideas, with the best one written out in full.

**Open the tool:** https://spiffy-eclair-08d608.netlify.app

> The source code is not in this repository yet. This page describes the tool until it is added.

## What it does

1. Asks which profession you serve, what you sell them, their main problem and where you will use the lead magnet.
2. Returns 10 ideas, ranked by how fast each one is to build and how well it qualifies a buyer.
3. Writes the top idea in full: outline, opt-in copy, 3 delivery emails and install steps.
4. Asks for an email address to unlock the full set.

## How it is built

- **Front end:** one HTML file, no framework
- **Back end:** a Netlify edge function that streams the answer from Claude Sonnet, so the visitor sees text as it is written
- **Leads:** saved to a Google Sheet through Apps Script
- **Limits:** per-visitor rate limits, an allowed-sites list and a daily ceiling

## Setting it up

The edge function needs an `ANTHROPIC_API_KEY` environment variable in Netlify. Without it the page loads, but it cannot generate ideas.

Built by [Joshua Jackai](https://github.com/joshuajackai) of [Demand Designer](https://demanddesigner.com).
