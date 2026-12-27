---
name: check-options
description: Check the variations and personalization of an Etsy listing for mistakes such as sold-out options, odd prices, confusing names or unclear instructions. Use when a seller asks to review options, or buyers often ask questions or order the wrong thing.
---

# Check the options

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing options on your listings are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [option rules](../../references/option-rules.md).

## Read

One listing: `get_listing_variations` and `get_listing_personalization`, once each. Up to five listings in one go. This check changes nothing.

## Look for

| Check | Why |
|---|---|
| Choices with no stock or switched off in all combinations | the buyer sees a choice that cannot be bought |
| A price that breaks the pattern, such as M above L | often a typing mistake |
| The same price for all, though the seller said sizes differ | the price was set only on the listing |
| Names that say the same: "Grey" and "Gray" | the buyer does not know the difference |
| Codes instead of words | the same |
| Sizes without a measurement | leads to questions |
| A personalization field without a limit or example | leads to unclear orders |
| A required field that is not needed for the item | makes ordering harder |

A finding is a question, not a fault. The seller may have a reason for a price.

## Answer

The most important finding first, with the exact choice and figure. Then a proposal for each. If everything is fine, say so in one sentence and do not search for small things.

Ask which ones to fix. Prices and stock: [change-option-prices](../change-option-prices/SKILL.md). Fields: [add-personalization](../add-personalization/SKILL.md).

Do not say that a finding costs sales.
