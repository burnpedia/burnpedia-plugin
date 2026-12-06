---
name: turn-a-post-into-pins
description: Turns one blog post into 5 different Pins with the person's own Burnpedia account, each with its own angle, board and day at Burnpedia's suggested posting times, then adds the Pins they approve to their Burnpedia queue, one Pin per call. Use when someone asks to turn this post into 5 pins, make Pins from a blog post, or get more Pins out of one post.
---

# Turn this post into 5 Pins

This skill works only through the Burnpedia connector that comes with this plugin. Its tools are `list_boards`,
`list_queue`, `suggest_posting_times`, `suggest_pin_text` and `add_pin_to_queue`. The first time one of them runs,
the person is asked to sign in with Burnpedia and press Allow.

## 1. Ask for the post

You need:

- the post's link (every Pin opens it);
- its title, or a few words on what it is about (the tools do not open the page);
- the address of each Pin's image: the post's photos, or images the person hosts. Up to 5 different images make the
  5 Pins look different in the feed; one image for all 5 also works.

This skill never makes, edits or picks an image. If the person has no image yet, say that Pin images are made in
Burnpedia itself (https://burnpedia.app/dashboard), and come back to the post when they have one.

## 2. Five angles

Write 5 angles for the same post, each a different reason to open it, for example: the main promise, a how-to or list,
a question the post answers, one quick tip from it, and the result a reader gets.

Offer to draft each Pin's title and description with `suggest_pin_text`: one call per angle, with the post's title and
link and the angle in `topic`. The 5 calls use 5 of the account's AI writing points, so say so and ask before the first
one. The person may also write the text, or ask you to write it without the tool.

## 3. Boards and days

Call each of these once:

1. `list_boards`: pick the board that fits each Pin. One board for all 5 is fine; up to 5 boards if several fit. Ask
   when unsure.
2. `suggest_posting_times`: the suggested hours for each day, the account's time zone, and the sentence saying where
   they come from (give it to the person as written).
3. `list_queue` with `limit` 25: the Pins already waiting, so no day goes over 5 Pins.

Put the 5 Pins on 5 different days, at suggested hours: the same link never goes out twice on one day.

## 4. Add what the person approves

Show the 5 Pins (angle, title, description, image, board, day and time), then ask: "Add these 5 Pins to your
Burnpedia queue?"

Only after a clear yes, call `add_pin_to_queue` once for each Pin, one Pin per call, with every field from the approved
list: `image_url`, `board_id` (or `board_name`), `title`, `description`, `link`, and `scheduled_at` as an ISO 8601
date and time with the account's time zone offset (for example 2026-12-08T20:00:00-05:00).

- Never add a Pin the person has not approved, and never one without its image address.
- Never ask for a Pin to go out at once: every Pin waits in the queue until its time.
- After each call, tell the person what the tool answered. If a call is refused, stop, give the tool's answer as it
  is written, and ask before trying again.

End with the queue link the last answer gave. Every Pin can still be edited or deleted in the Burnpedia queue before
it goes out.

## What this skill does not do

It does not search Pinterest or read anyone else's Pins, it does not delete or change Pins already in the queue, and it
sends nothing anywhere except through the Burnpedia connector's tools named above.
