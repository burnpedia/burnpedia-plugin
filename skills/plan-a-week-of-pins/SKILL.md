---
name: plan-a-week-of-pins
description: Plans a week of Pins for the person's blog with their own Burnpedia account (their boards, their queue, Burnpedia's suggested posting times), then adds the Pins they approve to their Burnpedia queue, one Pin per call. Use when someone asks to plan a week of pins for my blog, what to pin this week, or a Pin schedule for their posts.
---

# Plan a week of Pins for my blog

This skill works only through the Burnpedia connector that comes with this plugin. Its tools are `list_boards`,
`list_queue`, `suggest_posting_times`, `suggest_pin_text` and `add_pin_to_queue`. The first time one of them runs,
the person is asked to sign in with Burnpedia and press Allow.

## 1. Ask for the posts

Ask which blog posts the person wants on Pinterest this week. For each post you need:

- its link (the page the Pin will open);
- its title, or a few words on what it is about;
- the address of an image for its Pin: the post's own photo, or an image the person hosts.

This skill never makes, edits or picks an image. If the person has no image yet, say that Pin images are made in
Burnpedia itself (https://burnpedia.app/dashboard), and plan that post without one for now.

## 2. Read the account

Call each of these once:

1. `suggest_posting_times`: the hours Burnpedia suggests for each day of the week, the account's time zone, and one
   sentence saying where the hours come from. Give the person that sentence as it is written.
2. `list_queue` with `limit` 25: the Pins already waiting to go out, so the week is planned around them.
3. `list_boards`: the person's boards. Match each post to the board whose name is closest to it, and ask when two
   could fit or none does.

## 3. Write the plan

Show the week as one table: day, time (in the account's time zone), post, board, Pin title.

- Use only the suggested hours from step 2.
- Keep each day to 5 Pins or fewer, counting the Pins already queued for that day.
- Never put the same link on the same day twice; spread a post's Pins over the week.
- Pin text: offer to draft it with `suggest_pin_text` (one call per Pin, with the post's title, link and board name).
  Each call uses one of the account's AI writing points, so say how many calls the plan needs and ask before the
  first one. The person may also write the text, or ask you to write it without the tool.

## 4. Add what the person approves

Show the whole plan, then ask: "Add these Pins to your Burnpedia queue?"

Only after a clear yes, call `add_pin_to_queue` once for each Pin, one Pin per call, with every field taken from the
approved plan: `image_url`, `board_id` (or `board_name`), `title`, `description`, `link`, and `scheduled_at` as an
ISO 8601 date and time with the account's time zone offset (for example 2026-12-08T20:00:00-05:00).

- Never add a Pin the person has not approved, and never one without its image address.
- Never ask for a Pin to go out at once: every Pin waits in the queue until its time.
- After each call, tell the person what the tool answered. If a call is refused, stop, give the tool's answer as it
  is written, and ask before trying again.

End with the queue link the last answer gave. Every Pin can still be edited or deleted in the Burnpedia queue before
it goes out.

## What this skill does not do

It does not search Pinterest or read anyone else's Pins, it does not delete or change Pins already in the queue, and it
sends nothing anywhere except through the Burnpedia connector's tools named above.
