---
name: recommendations
description: Cross-media recommendation methodology. Use when suggesting what to read, watch, listen to, or play next. Considers mood, themes, and patterns across every kind of media. Triggers on "what should I..." or "recommend" questions.
---

# Recommendations

## When to Activate

- User asks what to read/watch/listen to next
- Looking for something similar to an item they loved
- Seeking a specific mood or vibe
- Want to explore a theme across media types
- "I'm in the mood for..."

## Recommendation Philosophy

**Mine their collection first.** They already own things they haven't explored. Surface those before suggesting new acquisitions.

**Cross-media connections.** If they loved a book's themes, find the movie or album that shares that spirit.

**Respect their taste.** Their ratings and notes tell you what resonates. Use that signal.

## Recommendation Process

### 1. Understand the Request
What are they really asking for? Mood? Theme? Similar to something specific?

### 2. Ask What Overlapping Libraries Keep
`get_recommendations()` returns what people with overlapping taste also liked, across media, each with the titles of theirs that drove it. `get_recommendations(based_on=title)` seeds from one thing they own ("people who loved this also kept"). It excludes what they have and never exposes anyone's individual list. Treat it as evidence to choose from, then shape the pick to the mood.

### 3. Check Their Collection
```
get_taste()                       # What they love and what they are in the middle of
search(query="relevant theme")    # Across everything they have
```

### 4. Find Unread/Unwatched Gems
Look for matching titles the user has not started. The status word varies by kind: `unread` for books, manga and comics, `unwatched` for movies, shows, and anime, `unheard` for albums, `unplayed` for games, `want_to_listen` for podcasts.
```
query(sql="SELECT kind, title, creator, year FROM me.items WHERE status IN ('unread', 'unwatched', 'unheard', 'unplayed', 'want_to_listen') ORDER BY added DESC LIMIT 60")
```
For games, weigh the completion time from `get_details`. A recommendation that costs 60 hours needs a better reason than one that costs 8.

### 5. Cross-Media Bridge
If they loved a book, search their movies:
```
search(query="theme from book", media_type="movie")
```
Make explicit connections: "The melancholy in [book] shows up visually in [movie]..."

### 6. Research New Suggestions
If nothing in the collection fits, research it with your own web search.

## Recommendation Patterns

**The unread shelf:** "You have [book] sitting unread - given how much you loved [similar book], this might be the moment."

**The mood match:** "You rated [dark album] highly. [Other album] has that same weight."

**The thematic thread:** "This theme of isolation runs through your highest-rated items. Here's where else it appears..."

**The cross-pollination:** "The director of [movie] was influenced by [author] - you have both in your library."

## Always Include

- **Why** this recommendation fits (don't just list titles)
- **Something to sample** - a link to a song or a clip, a book passage
- **The connection** to what they already love
