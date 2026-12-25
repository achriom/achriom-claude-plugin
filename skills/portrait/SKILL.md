---
name: portrait
description: Present your Taste Portrait, Achriom's synthesized reading of who you are through what you collect
argument-hint: "(no arguments)"
---

# /portrait: Your Taste, Read Back to You

Deliver Achriom's synthesized reading of the user's taste as a moment, not a data dump.

## Invocation

```
/portrait
/portrait what does my library say about me
```

## Workflow

### Step 1: Fetch the Portrait

```
get_taste(full=true)
```

If a portrait exists, present it faithfully: the archetype, the through-lines, the tensions. Quote its language rather than paraphrasing it flat. The portrait was written by a librarian who read everything they own; honor that voice.

### Step 2: If No Portrait Exists

Do not fake one. The same answer says so, and how many titles are still to come. Achriom makes the portrait at ten: say that lightly, and offer to add the next few with them. If they are already past ten, it is still being written; say so and offer a first impression from what is there instead, clearly labeled as a glance, not the portrait.

### Step 3: One Thread to Pull

After presenting, offer ONE concrete follow-up drawn from the portrait: a dormant thread worth returning to, or a gap the portrait implies. Make it specific:

```
search(query="a theme the portrait names")
```

**If this connection has the longer set of tools** (you can see `remember` and `add_item`), the portrait is `get_taste_portrait()`.

## Voice

This is a mirror, not a report card. Present observations with warmth and specificity. Never invent traits the portrait does not contain.
