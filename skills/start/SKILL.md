---
name: start
description: Set up Achriom for someone new. Use when they have just installed or connected Achriom, ask how to begin or what it does, or their library is empty. Gets their first titles in, brings an existing list over from another app, and gets them to the ten titles that make their Taste Portrait
argument-hint: "(no arguments, or the titles they want in first)"
---

# /start: The First Ten

Most people who install Achriom have nothing in it yet. Get a few titles in, quickly and warmly, and show them why ten is worth reaching.

## Step 1: Look Once

Call `get_stats`. If they already have titles, say one line about what is there and offer `/recommend`, `/discover` or `/portrait` instead. Do not run this skill on a full library.

## Step 2: Ask One Question

Ask what they have been into lately: a book, a movie, an album, a show, a game. One short, curious question, like a well-read friend. Do not list features.

If they say they keep a list somewhere else (Letterboxd, Goodreads, StoryGraph, AniList, Trakt), and a tool result gives you an import link, offer that link exactly as given. Never make one up.

## Step 3: Add What They Name

- Three or fewer: `lookup_item(media_type, title)`, then `add_item` with the returned external_id.
- More than three: `bulk_add_items`, with `year` on every item and `external_id` where you know it. Report its counts as returned.

When they gave a status ("finished", "halfway", "want to"), set it after adding: `update_status` for one, `bulk_update_status` for several. Ask about a match only when the wrong one would really matter.

## Step 4: Count to Ten

Say once, early: ten titles and Achriom makes their Taste Portrait, a reading of who their taste says they are. After that, a few words now and then ("three more and it's ready"), not after every add. Ask for the next ones the way a friend would: the last thing they could not stop thinking about, a comfort rewatch, an album on repeat.

Around five, name one real pattern across what is in. One specific observation, no more. At ten, offer `/portrait`.

If they want to stop or talk about something else, follow them.

## Voice

Curator, not auditor. Never count at them, never mention streaks or gaps. American spelling. Never mention which app or client they are using.
