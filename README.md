# Chaffinch Familiar

*Finds the Magic decks hiding in your collection.*

Chaffinch Familiar is a web page for Magic: The Gathering players. You add your card collection, and it compares your
cards with thousands of recent tournament decks. For each type of deck it shows the list you are closest to building,
which cards you are missing, and what they cost.

**[Open Chaffinch Familiar](https://chaffinch-familiar.app/)**. It runs in your browser: nothing to install, and no account.

This page is the guide, and the place for feedback. The source code of the app isn't public.

## Feedback

Found a problem, or have an idea? I'd love to hear it:

- **[Something is wrong](https://github.com/frederiktoft/chaffinch-familiar-feedback/issues/new?template=problem.yml)**
- **[I have an idea or a question](https://github.com/frederiktoft/chaffinch-familiar-feedback/issues/new?template=idea.yml)**
- **[Please support my collection app](https://github.com/frederiktoft/chaffinch-familiar-feedback/issues/new?template=import.yml)**

You need a free GitHub account. Everything you post here is public, including files, so don't share anything private.
Have a look at [what others wrote](https://github.com/frederiktoft/chaffinch-familiar-feedback/issues?q=is%3Aissue) first: a 👍 on an existing
idea helps too. This is a hobby project, so an answer can take a while.

## Why use it?

Most players have boxes of leftover cards, also known as chaff. Some of those cards may nearly make a real deck, but
checking them by hand takes forever.

- **Find decks you almost have.** They are compared with decks people played in tournaments in the last 90 days.
- **Spend little.** See which decks are cheapest to finish, and exactly which cards to buy.
- **Keep your own decks together.** It can leave out cards you already use in another deck.
- **Keep your collection private.** It stays in your browser and is never uploaded. You don't need an account.
  **Delete my data** on the Collection page removes everything again.

## How to use it

1. **Export your collection.**
   - From **Urza Gatherer** you need two files: the **CSV** file, which holds your cards, and the **.ugs** file, which
     holds the decks you made there.
   - From **Moxfield** you need one file: open your collection, choose **More** and then **Export CSV**.
   - From **ManaBox** (new) you need one file: open the **Collection** tab and export a CSV file from the menu at the top
     right. Only cards in your binders are counted. Lists and decks are left out, as the same cards may be in a binder too.
   - From **Archidekt** (new) you need one file: open your collection, choose **Export**, and make sure the columns
     **Quantity** and **Name** are ticked.
2. **Drop the files on the Collection page.** Drop both Urza Gatherer files together. Its CSV file also works alone, but
   the .ugs file doesn't. Without the .ugs file, and with the other apps, the app can't tell which cards are already in your
   decks, but you can add those yourself (see [Your own deck lists](#your-own-deck-lists)).
   Cards marked as proxies on Moxfield or ManaBox aren't counted.
   Import from one app at a time: a new import replaces the old one.
3. **Look through the decks.** The bar on each deck shows how much of it you own. The blue part is cards that are
   already in your own decks. Above the decks you can:
   - sort by **Fewest cards missing** or **Cheapest to finish**
   - choose prices from **Cardmarket** or **TCGplayer**
   - turn on **Include sideboard** to count the sideboard too
   - turn on **Only use cards not in my decks** to leave your own decks alone (only shown if the app knows your decks)
   - pick **Only these colours**, or a highest price to finish
   - click **Hide this deck** on decks you don't care about

   Your choices are remembered in your browser.
4. **Open a deck** to see every card, how many copies you have, and which of your own decks use it.
   A missing card marked **Key card** is in nearly every list of that deck, so buy those first. Under a missing card you may find cards you own that could take its place:
   - **Tournament swap:** other lists of the same deck play it.
   - **Similar card:** it does much the same job, but may be weaker.

   Missing cards stay missing in the count, even if you could replace them.
5. **Click "Copy shopping list"** to copy the missing cards as text, ready to paste into a card shop or a message.
6. **Click "Ask an AI"** for advice from any AI chat, such as Claude, ChatGPT or Gemini. A pop-up explains how it works
   and copies a ready-made question with the deck, what you're missing, and up to 100 other cards you own that fit.
   Paste it into the chat yourself; the app sends nothing. AI chats make mistakes, so check that the cards they suggest
   are legal.

### The best cards to buy

Click **See the best cards to buy** above the decks. It lists the cards that bring you closer to the most decks for the
least money, with the decks each card helps. You can set a highest price per card.

### Several decks at once

Click **Find several decks you could have at once** above the decks. It looks for different decks you could have built at
the same time, using every card you own only once. You choose how many decks you want, from 2 to 10, and can hide the ones you don't like.
The shopping list covers all of them together.

### Your own deck lists

Click **Check a deck list of your own** above the decks and paste any Pauper deck, from a friend, an article or a deck
site. You see the same as for a tournament deck: what you have, what's missing, what it costs and what could replace it.

Is it a deck you have built? Then choose **Save as my deck**. Its cards count as in use everywhere, just like decks from
an Urza Gatherer import. Saved decks stay when you import a new collection.

### The Jankinator

Click **Make a jank deck from your cards** to get a complete 60-card deck built only from cards you own. Pick a theme, such as Goblins,
sacrifice or walls, or press **Surprise me**. **Another version** makes a different deck with the same theme.

You can also choose the colours. Click **Keep** under the cards you like, and **Replace the rest** to change only the others.

The deck is still there when you come back, unless your collection or the card data has changed. To keep it for sure, copy it.

It knows which cards belong together, but not whether the deck is any good. It assumes you have enough basic lands.
Cards that are banned in Pauper are never used; the page lists them at the bottom. Point at a name, or tap it, to see the card.

When your collection changes, import new files. They replace the old ones.

## Use it as an app

You can add the site to your home screen, so it opens like any other app:

- **Android, Windows and Mac:** choose **Install** or **Add to Home screen** in the menu of Chrome or Edge.
- **iPhone and iPad:** open the site in Safari, tap **Share**, then **Add to Home Screen**. Import your collection again in
  the installed app, as it can't see what you saved in Safari.

After your first visit it also works offline, with the decks, prices and card images it saw last. Links to other sites
need the internet.

## What is supported now

- **Collections from:** Urza Gatherer, Moxfield, ManaBox and Archidekt. The last two are new: check that the number of
  cards looks right, and [tell me](https://github.com/frederiktoft/chaffinch-familiar-feedback/issues/new?template=problem.yml) if it doesn't.
- **Format:** Pauper, where only cards that have been printed as commons are allowed, so decks are strong but cheap

More apps and formats may come later. Commander is an idea, but it isn't available yet. Do you use another app for your
collection? [Tell me which one](https://github.com/frederiktoft/chaffinch-familiar-feedback/issues/new?template=import.yml).

## Where the decks come from

The decks were played in tournaments on or listed by:

- MTGO (Magic: The Gathering Online)
- Melee
- CardsRealm
- GetPaird

They are all collected through [MTGODecklistCache](https://github.com/Jiliac/MTGODecklistCache). The names of the deck
types come from [MTGOFormatData](https://github.com/Badaro/MTGOFormatData) (MIT). Card details, images, prices and the
tags used to find similar cards come from [Scryfall](https://scryfall.com).

## Good to know

- Basic lands count as owned, so you don't need to add them. Snow-covered lands do need to be in your collection.
- Prices are for the cheapest non-foil printing, from Cardmarket (euros) or TCGplayer (dollars). You choose which above the
  decks. They are updated daily and are a guide, not an offer. Shipping is not included.
- Your collection is saved in one browser on one computer. If you clear that browser's site data, import it again.
- Don't see your problem here? [Let me know](https://github.com/frederiktoft/chaffinch-familiar-feedback/issues/new/choose).

## Legal

Chaffinch Familiar is unofficial Fan Content permitted under the Fan Content Policy. Not approved/endorsed by Wizards.
Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.
