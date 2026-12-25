---
name: add
description: Fast library intake. Add books, movies, albums, shows, anime, podcasts, or games you name, with correct identification and optional status in one pass
argument-hint: "<titles, or 'I just finished X'>"
---

# /add: Build the Library Fast

Turn whatever the user names into correctly identified library entries, with minimum friction and no lost momentum.

## Invocation

```
/add Piranesi, In Rainbows, and the movie Arrival
/add I just finished Project Hail Mary, loved it
/add everything I mentioned above
```

## Workflow

### Step 1: Collect and Identify

Gather everything named, including works mentioned earlier in the conversation when the user says "these" or "what I mentioned."

One call for all of them, up to 250:

```
add(items=[
  {media_type: "book", title: "Piranesi", creator: "Susanna Clarke"},
  {media_type: "album", title: "In Rainbows", creator: "Radiohead"},
  {media_type: "movie", title: "Arrival", year: 2016}
])
```

Media types: book, movie, album, show, anime, podcast, game, manga, comic. Use anime for Japanese animation and show for live-action or Western series. Give the year or the maker whenever you know it: that is what finds the exact work, and nothing needs looking up first. When the exact version matters ("the 1984 one", "the Criterion"), `search(query, in="everywhere", media_type)` gives the `external_id` to add.

### Step 2: Disambiguate Only When It Matters

Ask ONE quick question when the wrong match would genuinely hurt (remakes, common titles, same-name works by different creators). Never stall a ten-item intake on one ambiguous title: add the nine, flag the one. A title that could be two works comes back with the choices and is not added; the others are.

### Step 3: Carry the Context

If they mentioned status or feeling alongside ("finished it last week," "halfway through," "loved it"), put it in the same call:

```
add(items=[
  {media_type: "book", title: "Project Hail Mary", happened: "finished", date: "2024-03", rating: 5},
  {media_type: "book", title: "Dune", happened: "again", date: "2025"},
  {media_type: "movie", title: "Heat", year: 1995, happened: "want"}
])
```

- `happened`: finished, started, want, gave_up, or again (another time through something they had finished).
- `date`: a day, a month or a year; a year alone stays a year. A finish with no date is saved as today, so pass "unknown" when they don't remember.
- `rating`: stars out of 5, only when they volunteered a verdict.
- Partway through a book: `set(target="item", media_type="book", title, fields={progress: {current_page: 120}})`. Episodes: the **watched** skill.
- The copy they own ("on vinyl", "for the Switch"): `describe(topic="item", media_type)` gives the field.

A pasted history with dates (a reading log, a watch diary, an export) goes the same way, up to 250 in one call. Ambiguous titles are reported, never guessed; tell the user which ones and ask.

**If this connection has the longer set of tools** (you can see `remember` and `add_item`), the same jobs are `bulk_add_items` for the titles, `remember` for one with what happened, and `bulk_log_events` for the dates.

### Step 4: Confirm, Then Notice

Confirm compactly: what was added, one line. Then, once five or more items exist in the library, name ONE real pattern forming across them: a recurring theme, era, or sensibility. One specific observation, not a summary. This is the moment the collection starts to feel understood.

Never analyze patterns from fewer than three items; there is not enough signal.

## Voice

Efficient and warm. The confirmation is short; the observation is the payoff.
