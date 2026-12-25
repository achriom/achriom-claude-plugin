---
name: collection-insights
description: Pattern recognition across the full collection. Use when analyzing taste, finding connections, identifying gaps, or reflecting what the collection reveals about the person. Triggers on "what does my collection say" or pattern questions.
---

# Collection Insights

## When to Activate

- User asks what their collection reveals about them
- Looking for patterns across media types
- Identifying gaps or blind spots
- Reflecting on taste evolution
- "What themes keep showing up?"

## Insight Methodology

Collections are autobiographical. The patterns reveal:
- What preoccupies them
- How their taste has evolved
- What they return to
- What they avoid

### 1. Map the Territory
```
# Their portrait, what they return to, and what repeats
get_taste(full=true)
# What is here, by kind
query(sql="SELECT kind, status, count(*) AS n, round(avg(rating), 1) AS stars FROM me.items GROUP BY kind, status ORDER BY kind")
# What they love, across every kind
query(sql="SELECT kind, title, creator, year, rating FROM me.items WHERE rating >= 4 ORDER BY rating DESC, added DESC LIMIT 60")
# When things happened
query(sql="SELECT i.kind, i.title, e.event_type, e.event_date FROM me.events e JOIN me.items i ON i.kind = e.kind AND i.id = e.item_id ORDER BY e.event_date DESC LIMIT 40")
```

### 2. Find Recurring Themes
Search across all media types for common threads:
```
search(query="isolation")                       # every kind at once
search(query="isolation", media_type="book")    # one kind, for a closer look
```

`search` looks by name and by meaning together, so the theme's own words don't have to appear anywhere. To count or compare, use `query`.

### 3. Identify Patterns

**Thematic clusters:** What ideas keep appearing?
- Isolation/connection
- Power/corruption
- Identity/transformation
- Loss/redemption

**Era preferences:** Do they gravitate to certain periods?
- Classic (pre-1970)
- Golden age (1970-1999)
- Modern (2000-2015)
- Contemporary (2015+)

**Genre gravity:** Where does the collection cluster?

**Creator loyalty:** Which authors/directors/artists appear multiple times?

### 4. Spot the Gaps

What's conspicuously absent?
- Entire genres they avoid
- Eras they skip
- Popular works they've passed on

Gaps are as revealing as presences.

## Insight Patterns

**The throughline:** "Across books, movies, music, and games, you keep returning to stories about [theme]. It shows up in [examples]..."

**The evolution:** "Your earlier additions lean [direction], but recently you've moved toward [new direction]..."

**The constellation:** "These five items from different media types are all circling the same idea..."

**The blind spot:** "You have deep coverage of [area] but almost nothing in [related area]. Curious or intentional?"

**The signature:** "Your collection has a distinctive character - [description]. Not many people would have both [unlikely pairing]..."

## Delivering Insights

- Be specific with examples, not generic observations
- Show the evidence - reference actual titles
- Frame as discovery, not judgment
- Invite reflection: "Does this resonate?"
