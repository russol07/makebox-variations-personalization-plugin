# Save options

1. Show the full grid as it will be after the change: each combination, price, stock, on or off. Up to 30 rows; for more give the rule, the lowest and highest price, the total stock and every exception. Mark what is new, changed or gone.
2. Name the listing and say whether it is a draft or active. On an active listing buyers see the change at once. Ask for a clear yes.
3. After the yes, `set_listing_variations` with `publish: false`, only if a kind or a choice changes. Send **all** kinds. Set `affects_price: true` for a kind that changes the price.
4. `set_listing_offerings` with `publish: false` and **every** combination, each with `combo`, `price`, `quantity` and `enabled`. A combination that you leave out gets the base price and a stock of 1.
5. `push_listing_variations` once with `confirm: true`.
6. Only `sync_status: verified` means that it is on Etsy. With `unconfirmed` read `get_listing_variations` once and compare. Do not send again by yourself.

If the answer names SKUs that were dropped, tell the seller which.

A refusal because of a third kind of option: Etsy has not opened it for this shop. Suggest two kinds and the third as a personalization dropdown, or separate listings.

If photos were linked to options, check the links after a change of choices. See [photos for options](../skills/option-photos/SKILL.md).

Undo is the same steps with the old grid. Keep it in the conversation.

Not signed in: give the grid as a table so that the seller can type it in the listing editor on Etsy.
