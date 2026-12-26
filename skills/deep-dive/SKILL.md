---
name: deep-dive
description: Deep analysis of a specific book, movie, album, show, anime, podcast, or game in your collection
argument-hint: "<title or topic>"
---

# /deep-dive: Go Deep on Something

Full analysis of a single item, themes, craft, context, connections. The kind of conversation you'd have with someone who's read, watched, or listened to the same thing and has something to say about it.

## Invocation

- /deep-dive Dune
- /deep-dive the cinematography in There Will Be Blood
- /deep-dive why is Kid A so divisive?
- /deep-dive what makes Cowboy Bebop hold up?

## Workflow

### Step 1: Identify the Item

Find the item in the collection:

- `search(query="title or topic")`
- `get_details(media_type, title)`

If the item isn't in the collection, note that and offer to add it. Proceed with analysis either way, the librarian knows things beyond the shelf.

If the user specified a particular angle ("the cinematography in..."), note that as the focus. Otherwise, let the analysis follow what's most interesting about the work.

### Step 2: Gather Context

Using the appropriate media-specific analysis skill (**book-analysis**, **movie-analysis**, **music-analysis**, **show-analysis**, **anime-analysis**, or **games-analysis**):

Start with the title itself, then what they have around it:

- `get_details(media_type, title)`
- `search(query="the author, director, artist, studio, creator or developer")`
- `search(query="the franchise or series")`
- `search(query="key themes", in="books", book="...")` (a book they uploaded: quote it)

Then use your own web search for what is outside their library, and give the links:

- **Books:** an author interview, the book's reception
- **Movies:** a video essay, how it was made
- **Albums:** somewhere to hear it, a live performance
- **Shows:** how it was made, the writers talking about it
- **Anime:** the opening, a breakdown of the animation
- **Podcasts:** the host or the subject elsewhere
- **Games:** a design retrospective, the soundtrack

### Step 3: Find Collection Connections

Look for how this item connects to the rest of their library:

- `search(query="shared theme")` (every kind at once, by meaning)
- `get_taste()` (what they love and return to)

### Step 4: Build the Analysis

Draw from the appropriate analysis skill. Include:

1. **What makes this work**: the craft, the choices, what elevates it
2. **Context**: when it was made, what was happening, why it matters
3. **Their relationship to it**: their rating, notes, status, when they added it
4. **Collection connections**: other items that share DNA with this one
5. **Something to experience**: a link to hear or watch (don't just describe)

If the user asked about a specific angle, lead with that. Otherwise, lead with whatever is most interesting.

### Step 5: Present the Analysis

## Output Format

> ## [Title]
> [Cover/poster image]
>
> [Opening that immediately says something substantive, no preamble.
> Lead with the most interesting observation about this work.]
>
> ### [Angle 1: e.g., "The Sound," "The Visual Language," "What It's Really About"]
>
> [2-3 paragraphs of actual analysis. Quote the work where possible.
> Reference specific scenes, tracks, chapters, episodes.]
>
> [A link: video essay, live performance, interview]
>
> ### [Angle 2]
>
> [Continue the analysis from a different angle]
>
> ### In Your Collection
>
> [How this connects to other things they own. Specific titles, specific connections.
> "The same tension shows up in [other title], but approached from the opposite direction."]
>
> ### Your Notes
> [If they have ratings or notes, reflect them back. "You rated this 5/5, and given
> your notes about [X], I think what grabbed you was..."]

## Notes

- For albums, always link to somewhere they can hear it. The analysis should come with the actual music.
- For anime, link the opening, it's often a work of art in itself
- For games, give the completion time from `get_details` whenever the analysis touches whether to start it
- If the user has notes on the item, incorporate them. Their perspective is part of the analysis.
- Don't try to cover everything. Go deep on 2-3 angles rather than shallow on 8.
- If the item isn't in their collection, the "In Your Collection" section becomes "What This Connects To", reference items they DO own
