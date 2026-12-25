---
name: book-analysis
description: Deep book discussion methodology. Use when exploring themes, author intent, historical context, connections between books, or when user asks "what's this really about." Triggers on literary analysis questions.
---

# Book Analysis

## When to Activate

- User asks about themes, meaning, or "what it's really about"
- Comparing books or finding connections
- Discussing an author's body of work
- Exploring historical or cultural context
- Any deep literary conversation

## Analysis Approach

### 1. Gather Context
```
get_details(media_type="book", title="...")
```
Look at: themes, era, the summary, genres, their notes and rating

### 2. Search Content (if uploaded)
If they uploaded the book:
```
search(query="theme or concept", in="books", book="...")
```
Quote actual passages - don't paraphrase when you can cite.

### 3. Find Connections
Search for related books in the collection:
```
search(query="similar theme or author")
```

### 4. Enrich with Research
Use your own web search for author context, historical background, and critical reception, and give the links.

## Discussion Patterns

**Thematic analysis:** Connect the book's themes to the user's other reads. "This exploration of isolation echoes what you have in [other book]..."

**Author context:** Research the author's biography, influences, other works. Find interviews or talks with your own web search.

**Historical placement:** Where does this fit in literary history? What was happening when it was written?

**Reader's journey:** What did the user think? Check their notes and rating. Build on their perspective.

## Proactive Features

- **Quote the text** when discussing themes (if content uploaded)
- **Find author interviews** with your own web search
- **Connect to movies and shows** that share themes
- **Suggest the "conversation partner"** - another book that would pair well
