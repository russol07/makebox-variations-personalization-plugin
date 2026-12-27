# Variations & Personalization for Etsy

Give buyers clear choices and give yourself orders you can make without asking back.

## Start

1. Install the plugin and connect MakeBox: in Claude open Customize, Connectors, MakeBox, Connect. In Claude Code use `/mcp`, choose `makebox`, then Authenticate.
2. Create or open your MakeBox account and connect your Etsy shop.
3. See what each plan includes and choose one, or stay on the free allowance.
4. Come back to the chat and ask.

## What you can do

- **Add variations.** Sizes, colours or styles with the price and stock for each combination.
- **Change prices and stock.** One option, one combination or the whole grid.
- **Add personalization.** A name, a choice from a list or a photo from the buyer, with an optional extra price.
- **Plan the options.** Decide what is a variation, what is personalization and what needs its own listing.
- **Link photos.** The right photo for each colour or style.
- **Check a listing.** Find sold-out options, odd prices and unclear instructions.

## Try it

- "Add sizes S, M and L to my Etsy listing, with a higher price for L."
- "Set the stock of all black options to 5."
- "Add a personalization field for a name of up to 12 letters."
- "My mug comes in 3 sizes, 8 colours and with a name. How should I set this up on Etsy?"
- "Check the variations on this listing for mistakes."

## The window in the chat

The full grid of your options with price, stock and on or off for each combination. Change a cell or fill many at once. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Nothing until you approve the full grid or the full set of fields. Then Claude saves it to that listing on Etsy. On an active listing buyers see it at once. Prices and stock of the options are replaced as a whole, so Claude reads what is there first and carries it over.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/mcp`. That server also has tools this plugin does not use, such as deleting listings, changing shop settings, working with orders and using your MakeBox AI allowance. Claude can use them only if you ask for that work.

## What you need

A MakeBox account with your Etsy shop connected, and a listing that already exists as a draft or live. Without it Claude can still plan the options and give you a table to type in on Etsy.

Sign in once: in Claude open Customize, Connectors, MakeBox, Connect. In Claude Code use `/mcp`, choose `makebox`, then Authenticate. MakeBox has a free allowance and paid plans. Your account page shows your plan and limits: https://app.makebox.ai/account

This plugin is part of the MakeBox app and uses the same account as the other MakeBox plugins. Choose this one for options and custom fields. To write a new listing, use Create Listing for Etsy.

## Data

Claude sends MakeBox the request it needs: the listing ID and the options, prices, stock and personalization fields you approved. MakeBox reads and updates Etsy with the permission you gave when you connected your shop. When it reads or updates a listing from your connected shop, it also keeps a copy in your MakeBox account. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://makebox.ai/privacy) and [terms](https://makebox.ai/terms).

## Good to know

Etsy allows up to 70 choices for each kind of option. One listing holds up to 400 combinations when price or stock depends on more than one kind of option, or when some combinations are turned off. If one kind alone sets the price and the stock, more are possible. Three kinds of options are not open to every shop yet. One edit of variations is saved in steps and can count as more than one change in your plan.

Help: https://makebox.ai/contact

The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc.
