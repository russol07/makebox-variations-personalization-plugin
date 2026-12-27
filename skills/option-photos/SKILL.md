---
name: option-photos
description: Link listing photos to variations on Etsy, so the picture changes when the buyer chooses a colour or style. Use when a seller wants variation photos, or says the photo does not match the chosen option.
---

# Photos for options

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the seller sent. Add one short note in the seller's language, outside the text they will paste: MakeBox is installed but not signed in, so reading and changing options on your listings are paused. Claude: Customize → Connectors → MakeBox → Connect. Claude Code: `/mcp` → `makebox` → Authenticate. Say it once. Other cases: [connection and limits](../../references/connection.md).

The photos and the options must already be on Etsy. Photos can be linked to **one** kind of option, for example colour. One choice gets one photo.

## Read

Use the Etsy listing ID.

1. `etsy_get_listing_inventory`: `property_values` holds `property_id`, `property_name`, `value_ids` and `values`.
2. `etsy_get_listing_images`: `listing_image_id`, order and alt text.
3. `etsy_get_listing_variation_images`: the links that exist now.

No options: say so and stop. Two kinds: ask which one gets the photos, unless it is clear.

## Match

Match by what you can see in the photos or by their alt text. If neither helps, show the photo numbers and ask. Never guess a colour. A choice without a photo stays without a link.

## Change

`etsy_update_variation_images` replaces **all** links of the listing. Send the old links to keep together with the new ones, all with the same `property_id`.

1. Show a table: choice, photo now, photo after. Name links that would go.
2. Say that buyers see it at once on an active listing, and ask for a clear yes.
3. Send once. Read the links again once and report what the read shows.

This plugin does not upload photos. If one is missing, say for which choice.
