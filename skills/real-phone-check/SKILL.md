---
name: real-phone-check
description: Check a web page on a real iPhone with an AI visitor who does an errand on it. Use it before you say that a page you built or changed is finished, or when something doesn't work on a phone although it looks right in a desktop browser. Also for testing a voice agent with a call.
---

# Try it on a real iPhone first

A page can look right in a desktop browser and still not work under a thumb: something invisible lies over the button, the page slides sideways, the keyboard covers the field. First Use opens the page in Safari on a real iPhone, and an AI visitor does an errand on it. Then the phone touches up to 120 links, buttons and fields. You get back how far the visitor came, what was in the way and a fix for each fault.

## Check a page

1. **The page needs a public address.** The phone can't see `localhost`. For a page on this machine, a tunnel gives it one, for example `cloudflared tunnel --url http://localhost:3000`. Anyone who has that address can open the page while the tunnel runs, so ask the person you work for before you open it, and close it afterwards.
2. **Choose the errand most people would come for,** in a visitor's words and with what a visitor would know: "Book a table for two on Friday evening", not "Test the booking form".
3. **Call `check_website`** with `url` and `errand`. It takes five to fifteen minutes. Go on with other work, and call `get_check` with the `id` until `status` is `done` or `failed`.
4. **Read `visit.outcome` first.**
   - `done`: only the last button is left, and the visitor was told to leave it alone.
   - `stuck`: something we measured was in the way. This is the fault to fix first.
   - `held`: First Use stopped it, because the page was about to send something or the way led to another site. `held` says which.
   - `unfinished`: the visitor lost its way. That says nothing about the page, and it costs nothing.
5. **Fix every finding whose `level` is `problem`.** Look at `elements`, `detail` and the screenshot, and find the cause in the code before you change it. A `note` is worth a look and is no fault.
6. **Then send the visitor once more,** after all the fixes and not after each one. Every check uses up one of the checks on the account.
7. **Tell the person what the visitor did,** what broke and what you changed, and give them the address in `report`. The film is there.

## Before you order one

- Only check pages that belong to the person you work for, or that they may test.
- The visitor uses the page for real: it types, chooses and puts things in a cart. It is told to stop before the last button, and First Use tries to hold back whatever looks like an order, a booking or a form. That can fail. If a real order would be a problem, use a test page.
- Anyone who has the address of a report can open it. Don't send the visitor to a page that shows something secret.
- If the account has no checks left, say so. What to do then is for the person to decide.

## Call a voice agent

`check_voice_assistant` rings an ElevenLabs agent, or a server that speaks the OpenAI Realtime protocol. An AI caller pauses in the middle of a sentence, reads out a number slowly, interrupts and stands in a noisy café. You get the recording, what was said and where it went wrong. It takes a few minutes and costs one check.

Ask first: the agent's provider bills its owner for the call, and tools on the agent's server can really run. If the server needs a secret, make a short-lived one and send it as `token`. Never send a permanent key.
