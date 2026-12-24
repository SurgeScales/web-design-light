---
name: web-design-light
description: Designs a website from reference sites the user pastes in, on a Claude Design board first, then builds it once they approve the look. Use when someone wants a new website, landing page or store page, wants a site redesigned, or says their site looks generic or AI-generated.
---

# Web design, light

Sites look AI-generated when the build starts before anyone has decided how it should look. This skill fixes the order: brief, references, design board, approval, build.

Do not write site code until the user has approved a design. If they say to skip ahead, shorten the steps (one first screen, shorter cards), but never skip the references or the approval.

## Step 1. Get the brief and the references

Ask for everything in one message, and skip anything they already told you:

1. What is the business, and who is the site for?
2. What is the one thing a visitor should do (book, buy, call, fill out a form)?
3. **Paste 2 to 5 websites you like the look of.** They can be from any industry. For each one, say what you like about it, even if it's just "the top of the page".
4. What do you already have: logo, colors, photos, copy, a current site?

If they paste no references, ask one more time and explain why: references are the biggest difference between a site that looks designed and one that looks generated. If they don't have any, suggest kinds of places to look (sites of brands they buy from, the best business in their field in another city, website galleries) and let them pick. Choose for them only if they ask you to. In that case use real sites you can open, and list them.

## Step 2. Study the references

Open every link. If a page won't load, or you can only read its text and not see it, ask for screenshots: one of the top of the page, one further down, one on a phone. Never describe the look of a page you haven't seen.

For each reference, write a short card:

| Look at | Write down |
| --- | --- |
| First screen | What's there, in what order, and how much space it gets |
| Type | Font name if you can tell, or the closest free match. How big the headline is next to the body text |
| Color | Background, text, accent, and where the accent shows up |
| Layout | Wide or narrow, even or uneven columns, how sections change |
| Images | Photos, product shots, illustration, how they're cropped |
| Motion | What moves, when, and how fast (only if you can see it) |
| **Take** | The one or two ideas worth using |
| **Leave** | What doesn't fit this business |

Take ideas such as structure, pacing and proportion. Never take the logo, photos, wording, illustrations or code. If the result could be mistaken for one of the references, it's too close: change it.

Then write the direction in three lines: what it feels like, which idea came from which reference, and what makes it this brand's own. Combine at least two references. Name real fonts and hex colors, and one signature move a visitor would remember, such as an oversized headline or one strong off-center photo. If the direction could describe any business, rewrite it.

## Step 3. Design it in Claude Design

The design happens on a board, not in code.

- **If you have a Claude Design tool here,** in a chat or in Claude Code, make one design with everything listed below. A coded web page is not the board.
- **If you don't,** write a prompt for the user to paste into a new Claude chat, where they start a design with `/design`. Fill in every part from the brief and cards, leave no blanks, and tell them to paste their reference screenshots along with it. Use this shape:

```
Design a website for [business], for [audience].
The one action: [action].
Feel: [direction in one line].
From my references: [idea] from [site], [idea] from [site].
Don't copy their logos, photos, wording or exact layouts.
Type: [headline font and size], [body font].
Colors: background [hex], text [hex], accent [hex], used only on [where].
Sections in order: [section: what it says], [section: what it says] ...
Rules: solid-color headlines, no purple gradients, no sparkle or emoji icons,
no grid backgrounds, no cards inside cards, accent color only on small things,
no made-up reviews or numbers.
Show me two different first screens at desktop size. After I pick one,
do the full page at desktop and phone size.
```

Then ask them to bring back the finished design, as a link or screenshots, before you build.

The board needs:

1. The brief and direction
2. The reference cards
3. **Two different first screens** at 1440 wide. Different layouts, not one layout in two colors
4. After they pick one: the full page at 1440 and at 390 wide
5. Colors, fonts, button styles, and form states (empty, error, sent)

Check the design against the rules in step 4 and fix what breaks. **Then stop and get a yes.** Ask what they'd change, revise, and only then build.

## Step 4. Check it against these rules

Fix anything that breaks one before showing the board, and again after the build:

1. Headlines are one solid color. No gradient or highlighted words
2. No purple gradients, sparkle icons, emoji as icons, or grid backgrounds
3. Buttons say what happens next: "Book a free estimate", not "Learn more"
4. No card inside a card, and no row of boxed stats
5. Sections aren't all the same height or padding. The most important thing gets the most room, and everything still lines up
6. Forms ask for 2 to 4 things
7. The accent color stays on small things: buttons, links, icons
8. Never invent reviews, client names, numbers, awards or guarantees. Leave it out, or ask for the real one

## Step 5. Build what was approved

- Use the project's existing stack if there is one. If not: one HTML file for a single page, or Next.js with Tailwind for more than one page or anything with a backend.
- Match the approved board. If something has to change, say so and why.
- Real text, real buttons, no placeholder copy. List anything not connected yet, such as the form or the booking link.
- Respect reduced motion. Text contrast is at least 4.5 to 1. Form fields are at least 16px so phones don't zoom.

## Step 6. Compare and finish

If you can take screenshots, take them at 390 and 1440 wide and put them next to the approved board. Fix what's plainer, tighter or missing. If you can't, ask the user to send them.

Before you say it's done:

- [ ] Nothing scrolls sideways at 390 wide
- [ ] Every link and button goes somewhere
- [ ] The form only says "sent" after it really sent
- [ ] Page title, description, share image and favicon are set
- [ ] Nothing on the page is invented

Finish with the link or file, what isn't connected yet, and the one thing you'd improve next.
