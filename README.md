# Burnpedia Pin Planner

Two skills that plan Pins with your own [Burnpedia](https://burnpedia.app) account, a Pin scheduler for bloggers,
creators and small marketing teams:

- **Plan a week of Pins for my blog**: your posts, your boards and Burnpedia's suggested posting times, as one week's
  plan.
- **Turn this post into 5 Pins**: five angles on one post, each on its own day.

You see the whole plan first. A Pin is added to your Burnpedia queue only after you say yes, one Pin per request, and it
waits there until its time: you can edit or delete it in Burnpedia before it goes out.

## What it runs, sends and fetches

The plugin is the two skills and a reference to Burnpedia's connector, `https://burnpedia.app/mcp` (the same connector
listed in Claude's directory). Nothing else runs and nothing is sent anywhere else. The skills use the connector's five
tools:

- `list_boards`: the names and ids of the boards on the Pinterest account you connected to Burnpedia.
- `list_queue`: the Pins waiting in your Burnpedia queue.
- `suggest_posting_times`: the hours Burnpedia suggests for each day, in your time zone, and where they come from.
- `suggest_pin_text`: a draft Pin title, description and keywords. It uses one of your account's AI writing points.
- `add_pin_to_queue`: one Pin you approved, with its image address, board, title, link and time.

It makes no images: you give each Pin's image address (your post's photo, or an image you host), and Pin images are
made in Burnpedia itself. It does not search Pinterest, read anyone else's Pins, or delete anything.

## Signing in

The first time a tool runs, Claude asks you to sign in with Burnpedia and press Allow. The plugin never sees your
password or your Pinterest login. Disconnect any time in Burnpedia's Dashboard › API, or by removing the plugin.

## Install in Claude Code

```
/plugin marketplace add burnpedia/burnpedia-plugin
/plugin install burnpedia-pin-planner@burnpedia
```

Help: https://burnpedia.app/contact · Privacy: https://burnpedia.app/privacy · Terms: https://burnpedia.app/terms

Burnpedia is not affiliated with or endorsed by Pinterest.
