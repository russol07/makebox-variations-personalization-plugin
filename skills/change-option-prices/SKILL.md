---
name: change-option-prices
description: Change the price or stock of variations on an Etsy listing, for one option, one combination or the whole grid. Use when a seller wants a size to cost more, restocks a colour, turns off a sold-out option, or raises option prices by a percentage.
---

# Change option prices and stock

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing options on your listings are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [option rules](../../references/option-rules.md).

A new price for the listing itself does not change the price of its options. Buyers pay the option price.

## Read and calculate

1. Read the options once.
2. Apply only the change the seller asked for. Everything else stays exactly as it was, also combinations that are off.
3. For a percentage, round to cents, and say so. If the seller likes prices that end in a certain way, use that.
4. Turning off is not deleting: `enabled: false` hides a combination and keeps its price. Stock 0 shows it as sold out. If the seller says "remove", ask which one they mean only if it matters.

At least one combination must stay on with stock, or the listing cannot be bought. Say so if the change would end there.

## Answer

A table with before and after for the changed combinations only, and one line for the rest: "The other 18 stay the same". Then show the result in [the window](../../references/window.md) if this app can.

Then follow [save options](../../references/save-options.md). Choices do not change here, so step 3 is not needed, unless prices start to depend on a kind of option that had no effect on the price before.

Several listings: one after the other, each with its own table and its own yes.
