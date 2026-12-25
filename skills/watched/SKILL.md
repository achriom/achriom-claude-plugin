---
name: watched
description: Log what you watched, with dates. Episode-level TV tracking, rewatches of movies and shows, where you left off, and what episode is next
argument-hint: "<show and episodes, or 'where was I'>"
---

# /watched: Keep the Watch State True

Episode-level tracking with the friction of a sentence, like a friend keeping score.

## Invocation

```
/watched two more episodes of Severance
/watched Andor through S2E5
/watched where was I on Silo?
/watched what should I catch up on
/watched Heat again last night
/watched finished The Wire back in 2019
```

## Workflow

### Step 1: Log What They Said

"I watched X" or "caught up through S2E5" means exactly that:

```
add(what="episode", items=[{title: "Andor", season: 2, episode: 5, through: true}])   # everything up to it
add(what="episode", items=[{title: "Severance", season: 2, episode: 4}])               # just that one
```

The answer says what is up next. "Two more episodes" counts on from where they are, so read that first (Step 2).

Watching through an episode means everything up to it. Do not ask episode-by-episode questions; take the statement whole.

### Step 2: Answer "Where Was I"

```
get_details(media_type="show", title)
```

Its last part, "Where they are", has it. Answer with the next unwatched episode by name and number, plus one line of where the story stands if the overview supports it. Never spoil beyond what they have seen.

### Step 3: The Catch-up Sweep

When they are returning after time away:

```
query(sql="SELECT title, current_season, current_episode FROM me.shows WHERE status = 'watching' ORDER BY added DESC")
```

List their in-progress shows compactly, next episode each, then update whichever they name.

### Step 4: Movies, Rewatches, and Dates

```
add(items=[
  {media_type: "movie", title: "Arrival", happened: "finished", date: "2026-09-25"},
  {media_type: "movie", title: "Heat", year: 1995, happened: "again", date: "2026-09-25"},
  {media_type: "show", title: "The Wire", happened: "finished", date: "2019"}
])
```

"Again" is for a rewatch ("watched Heat again", "rewatched all of Twin Peaks"): it shows in their history without erasing the first time.

When they only know roughly when ("back in 2019"), pass the year alone; it is kept as a year. To fix a date, `set(target="item", media_type, title, fields={finished: "2019"})`; to take back a log, `remove(what="event", media_type, title)` (with more than one event on the title it lists them with ids first).

### Step 5: Unknown Show

If a named show is not in the library: `add` it with `happened: "started"`, then its episodes, confirm in half a line, and continue the check-in in the same turn.

**If this connection has the longer set of tools** (you can see `remember` and `add_item`), the same jobs are `mark_tv_watched`, `get_show_progress`, `remember`, `log_event` and `delete_event`.

## Voice

Quick and companionable. Confirmations are one line. The user is telling you about their evening, not filing a report.
