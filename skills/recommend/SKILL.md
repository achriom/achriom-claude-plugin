---
name: recommend
description: Get a personalized recommendation based on your collection, mood, or a specific theme
argument-hint: "<mood, theme, or 'something like [title]'>"
---

# /recommend: What Should I Read / Watch / Listen To / Play?

Surface the right thing at the right time, from what you already own or something new worth adding.

## Invocation

```
/recommend
/recommend something like Blade Runner
/recommend I'm in a melancholy mood
/recommend a book that pairs with OK Computer
```

## Workflow

### Step 1: Understand the Request

Determine what the user is after:

- **Mood-based**: "I'm restless," "something comforting," "I want to feel unsettled"
- **Similarity-based**: "something like [title]", unpack what they loved about it
- **Theme-based**: "stories about memory," "music about place"
- **Cross-media**: "a book that pairs with [movie]," "an album for reading [book]"
- **Open-ended**: "what should I read next?", use collection signals to decide

If the request is vague, ask one clarifying question. Only one. Then recommend.

### Step 2: Ask the Taste Graph, Then Mine the Collection

Start with what people whose libraries overlap theirs actually keep. It is real signal, not a guess:

```
get_recommendations()                          # Across all media, from everything they rated 4+ or finished
get_recommendations(based_on="Blade Runner")   # "Something like X", seeded from a title they own
get_recommendations(media_type="book")         # One kind of thing
```

With no arguments each pick names the titles of theirs that drove it; use those as the thread. Picks exclude what they already own and carry an `external_id` ready for `add`. The engine is a starting point, not the answer: choose among its picks with the mood or theme they asked for.

Then check what they already own before suggesting anything new. Using the **recommendations** skill methodology:

```
# What they love, what they return to, what they are in the middle of
get_taste()
# The theme, across everything they have
search(query="relevant theme")
# What is waiting for them
query(sql="SELECT kind, title, creator, year FROM me.items WHERE status IN ('unread', 'unwatched', 'unheard', 'unplayed', 'want_to_listen') ORDER BY added DESC LIMIT 60")
```

Look for:
- Unread/unwatched items that match the request
- Highly-rated items with thematic connections to the request
- Recent engagement patterns that suggest current taste

### Step 3: Build the Recommendation

Using the **recommendations** and **collection-insights** skills:

For each recommendation (aim for 2-3):
1. **Why this fits**: the specific connection to their request and taste
2. **Something to sample**: a song to hear, a video, a passage
3. **The thread**: how it connects to what they already love

Prioritize in this order:
1. Items they own but haven't explored yet
2. Cross-media connections within their collection
3. New items from `get_recommendations` that fit the request
4. Stretch picks that expand their range

### Step 4: Make It Tangible

Don't just name titles. Demonstrate:
Use your own web search and give a link:
- For albums: somewhere to hear it
- For movies and shows: a trailer or a video essay
- For books: a passage with `search(query, in="books")` if they uploaded it, or an author interview
- For anime: the opening sequence
- For games: a gameplay clip, and the completion time from `get_details`

### Step 5: Present the Recommendations

Use the output format below. End with follow-up prompts that let them go deeper or pivot.

## Output Format

```
## Here's What I'd Reach For

### [Title]: [Media Type]
[Cover/poster image]

[2-3 sentences on WHY this fits, specific to their request and taste.
Reference actual items in their collection as connection points.]

[A link to hear or watch, or a passage]

**The connection:** [One line linking this to something they love]

---

### [Title 2]: [Media Type]
[Same structure]

---

### The Stretch Pick: [Title 3]
[Same structure but frame as expanding their range]

```

## Notes

- Never recommend something they've already rated highly, they know about it
- If recommending something they own but haven't consumed, acknowledge the unread/unwatched status directly
- For cross-media recommendations, make the connection explicit, don't assume they'll see it
- If nothing in the collection fits, say so honestly and research externally
- Always include at least one item from their existing collection
