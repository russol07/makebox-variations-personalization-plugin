---
name: add-personalization
description: "Set up personalization on an Etsy listing: a text field, a dropdown or a photo upload, with clear instructions and an optional extra price. Use when a seller sells custom, engraved, printed or embroidered items, or gets orders with missing details."
---

# Add personalization

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing options on your listings are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

Follow the [option rules](../../references/option-rules.md).

## Choose the field

| The buyer gives | Field |
|---|---|
| a name, date or short text | `text_input` |
| a font, thread colour or other fixed choice without its own price or stock | `dropdown` |
| one photo or logo | `unlabeled_upload` |
| several photos with a role, such as front and back | `labeled_upload` |

A choice that changes the price or has its own stock is a variation. See [add-variations](../add-variations/SKILL.md).

## Write it

One detail in each field. A short title: "Name to engrave". Then the instruction: how many letters fit, where it goes, one example, whether capitals stay as typed. The limit comes from the seller. Ask for it if they did not say it.

Required only if the item cannot be made without it. An extra price needs a text field that is **not** required.

Do not ask buyers for private data that the item does not need.

## Save

1. `get_listing_personalization` once. Carry over the fields that stay.
2. Show all fields in order: title, type, required or not, limit, choices, instruction, extra price. Name fields that would go.
3. Say whether buyers see it at once, and ask for a clear yes to the full set.
4. `set_listing_personalization` once with `confirm: true`. Then read it once and report what the read shows.

An empty list removes all fields. Ask for a separate yes for that.

## Answer

The fields as the buyer will read them. Offer one sentence for the description that tells buyers what to write. It is a suggestion and is not saved here.

Not signed in: give the fields to type in the listing editor on Etsy.
