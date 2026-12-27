---
name: add-variations
description: Add variations such as size, colour, material or style to an Etsy listing, with a price and stock for each combination. Use when a seller wants to add options, sizes, colours or different prices to one listing.
---

# Add variations

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing options on your listings are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [option rules](../../references/option-rules.md).

## Collect

- The kinds of options and their choices, in the order buyers should see them.
- The price: the same for all, by one kind, or for each combination.
- The stock for each combination.
- Combinations that do not exist.

Ask for what is missing in one message. If the seller gives a rule, such as "L costs 4 more", calculate the grid and show it.

## Check

Count the combinations. Over a limit: say which one and suggest a way, for example one price for each size, two listings or a personalization dropdown for a choice that does not change price or stock.

Names a buyer understands: "Large, 12 oz" is better than "L2". Use the words of the seller for real measurements.

The listing already has options: keep them and add to them. If the new set would remove some, name them.

## Save

Show the grid. Then show the result in [the window](../../references/window.md) if this app can. Then follow [save options](../../references/save-options.md).

If something must be written by the buyer, such as a name, go on with [add-personalization](../add-personalization/SKILL.md).
