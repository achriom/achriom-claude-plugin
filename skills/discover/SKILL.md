---
name: discover
description: Explore a theme, mood, or idea across your entire collection
argument-hint: "<theme, mood, or question>"
---

# /discover: Follow a Thread Across Your Library

Take a theme, mood, or idea and trace it through everything you own. Books, movies, albums, shows, anime, podcasts, games, manga, find where the thread appears across media.

## Invocation

- /discover loneliness
- /discover what keeps showing up in my highest-rated items?
- /discover the relationship between power and isolation
- /discover things I added in 2024, what was I drawn to?

## Workflow

### Step 1: Define the Thread

Understand what the user wants to explore:

- **A theme**: loneliness, identity, rebellion, memory, home
- **A mood**: melancholy, restless, hopeful, unsettling
- **A pattern question**: "what do my 5-star items have in common?"
- **A time-based question**: "what was I into last year?"
- **An abstract idea**: "the relationship between art and commerce"

If the request is broad, start searching and let the collection shape the direction. Don't over-plan, discover alongside the user.

### Step 2: Search Across All Media Types

Using the **collection-insights** skill methodology, search systematically:

Every kind at once, by name and by meaning. Try the theme in two or three wordings:

- `search(query="theme")`

One kind, when it needs a closer look:

- `search(query="theme", media_type="book")`

Top-rated, for pattern matching:

- `query(sql="SELECT kind, title, creator, year, rating FROM me.items WHERE rating >= 4 ORDER BY rating DESC, added DESC LIMIT 60")`

When things happened:

- `query(sql="SELECT i.kind, i.title, e.event_type, e.event_date FROM me.events e JOIN me.items i ON i.kind = e.kind AND i.id = e.item_id ORDER BY e.event_date DESC LIMIT 40")`

For pattern questions, ask what their favorites share:

- `query(sql="SELECT kind, title, creator, year, genres FROM me.items WHERE rating = 5")`

Their portrait, and what repeats:

- `get_taste(full=true)`

### Step 3: Map the Connections

Identify where the thread appears:

1. **Direct matches**: items explicitly about the theme
2. **Indirect matches**: items where the theme lives beneath the surface
3. **Surprising matches**: items you wouldn't expect to connect but do
4. **Cross-media pairs**: a book and a movie circling the same idea from different angles

For each connection, get details:

- `get_details(media_type, title)` (For the most relevant items)

### Step 4: Find the Story

The thread should tell a story. Using the **collection-insights** skill patterns:

- **The throughline**: Where does this theme keep appearing?
- **The evolution**: Has their relationship to this theme changed over time?
- **The constellation**: Which items from different media types orbit the same idea?
- **The absence**: Is there a notable gap, a direction this theme could go that they haven't explored?

### Step 5: Make It Experiential

For the strongest connections, bring them to life:
- A song that captures the mood, or a scene or video essay: find it with your own web search and give the link
- A passage from a book they uploaded: `search(query, in="books")`

### Step 6: Present the Discovery

## Output Format

> ## [Theme/Mood]: Across Your Collection
>
> [Opening observation, what you found when you pulled this thread.
> One paragraph, no preamble.]
>
> ### The Thread
>
> [Map of where this theme appears. Group by connection strength,
> not by media type. The most compelling connections first.]
>
> **[Title 1]** ([media type]) and **[Title 2]** ([media type])
> [How these two items connect through the theme, be specific]
>
> [A link, if there is a good one]
>
> **[Title 3]** ([media type])
> [How this item carries the theme in a different direction]
>
> ---
>
> ### The Surprise Connection
>
> [The pairing or connection the user probably hasn't noticed.
> This is the insight that makes discovery worthwhile.]
>
> ### The Gap
>
> [Where this thread could go but hasn't yet in their collection.
> Frame as invitation, not criticism.]
>
> "You've explored [theme] through [angle], but there's a whole tradition
> of [unexplored angle] you might find interesting, [1-2 specific suggestions]."

## Notes

- Lead with the most interesting connection, not the most obvious one
- Cross-media connections are more valuable than within-media ones, finding that a book and an album share DNA is more interesting than two similar books
- If the search doesn't surface clear connections, say so. "This theme doesn't have deep roots in your collection yet" is a valid finding.
- For time-based questions, lean on `me.events` and `added` through `query`, and present chronologically
- Always include at least one experiential element (audio, video, or quote)
