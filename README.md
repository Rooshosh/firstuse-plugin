# First Use

Your coding agent says the page is finished. Has anyone tried it on a phone?

This plugin gives the agent one more step. Before it says "done", it can send an AI visitor to the page, on a real iPhone. The visitor does an errand, such as booking a table or ordering a loaf of bread, and says what it's doing. It is told to stop before the last button. Then the phone touches the rest of the page: up to 120 links, buttons and fields.

Your agent gets back how far the visitor came, what was in the way and how to fix it. You get the film.

It looks for what is easy to miss in a desktop browser: a button with something invisible on top, a tap that does nothing, a page that slides sideways, a field behind the keyboard, a dead link.

It can also call a voice agent. An AI caller pauses, interrupts and stands in a noisy café, and you hear where the agent cuts in, waits too long or gets a number wrong.

Examples, all of them real visits: https://firstuse.dev/examples

## Set it up

**Claude Code**

```
claude plugin marketplace add Rooshosh/firstuse-plugin
claude plugin install firstuse@firstuse
```

Then type `/mcp`, choose firstuse and sign in.

**Everything else that speaks MCP:** the server is at `https://firstuse.dev/mcp`. Codex, Cursor (now Grok Build) and Claude's own apps are on https://firstuse.dev/docs.

## Use it

Ask for it: "Send First Use's visitor to our booking page and fix what it finds." Or let the agent think of it by itself, with one line in `CLAUDE.md` or `AGENTS.md`:

> Before you say a web page is finished, send First Use's visitor to its public address with the errand most people would come for, and fix every problem it reports.

## What it costs

Signing in makes an account with three free checks. After that you buy checks in packs, paid once, without a subscription: https://firstuse.dev/pricing. A check that can't be finished costs nothing.

## Good to know

- The page needs a public address. For one on your own machine, open a tunnel first.
- The visitor uses the page for real. First Use tries to hold back whatever looks like an order, a booking or a form, but no such net is perfect. If a real order would be a problem, use a test page.
- Anyone who has the address of a report can open it.
- What is stored, where and for how long: https://firstuse.dev/privacy

Questions: hello@firstuse.dev

First Use isn't affiliated with Anthropic, OpenAI, xAI or Apple. The files in this repository are under the MIT licence.
