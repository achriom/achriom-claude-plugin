# Achriom

A taste catalog: your library, understood. Everything you read, watch, play and listen to in one place, readable by Claude, ChatGPT and any MCP client.

**Books to board games** · **Lists that play** · **Free for all accounts**

---

## Setting it up

**Claude, with this plugin (recommended).** The skills and your library together. In Claude, open the plugins page, look for Achriom, add it, and sign in with your Achriom account. No API key is needed.

**Any assistant, tools only.** ChatGPT, Claude and other MCP clients can connect to your library without the skills. The steps and the address are on the MCP page of the [Achriom site](https://achriom.com).

### What you get

**Skills**: activated automatically by the librarian based on context:

| Skill | When it activates |
|-------|-------------------|
| `librarian` | Every conversation about your collection |
| `book-analysis` | Literary analysis and author deep-dives |
| `movie-analysis` | Movie craft, directors, cinematography |
| `music-analysis` | Albums, sound, production |
| `show-analysis` | Series structure, seasonal arcs, ensemble dynamics |
| `anime-analysis` | Studios, sakuga, adaptation, cultural context |
| `games-analysis` | Design, systems, developers, franchises, playtime |
| `recommendations` | "What should I read/watch/play next?" questions |
| `collection-insights` | Pattern recognition across your full library |
| `focused-research` | Deep study on a curated subset of items |

**Skills you can call by name** (type them, or just ask in your own words):

| Command | Description |
|---------|-------------|
| `/achriom:recommend` | Personalized recommendation by mood, theme, or similarity |
| `/achriom:deep-dive` | Full analysis of a specific book, movie, album, show, anime, podcast, or game |
| `/achriom:discover` | Trace a theme or idea across your entire collection |
| `/achriom:research` | Focused deep-study mode on a curated subset |
| `/achriom:collection-review` | Full library audit, patterns, taste profile, gaps |
| `/achriom:start` | New here: your first titles in, a list brought over, the ten that make your portrait |
| `/achriom:add` | Fast intake of whatever you name, identified correctly |
| `/achriom:watched` | Log what you watched with dates: episodes, rewatches, where you left off |
| `/achriom:lists` | Save, read, and edit curated cross-media lists |
| `/achriom:paths` | Make a list that plays, one stop at a time |
| `/achriom:portrait` | Your Taste Portrait, read back to you |

---

## What the Tools Do

- **Search**: by name or by meaning, across everything you keep at once, or in the catalogs for an exact edition
- **Remember as you talk**: say "just finished Severance" or "I want to read Piranesi" and it's saved, with the date and rating you gave
- **Ask anything**: one read-only query over your own library for questions no single tool answers ("albums I rated 4+ but never finished"), counts and history included
- **Your taste in brief**: what you loved, the creators you return to, what you're in the middle of
- **Item details**: full metadata with AI analysis and your notes
- **Read and write**: update ratings, status, notes, format, priority, and progress from any client
- **Lists**: build named cross-media lists, add and remove items, read them back in order. Titles and web links together, and every list can be played one stop at a time. Private until you ask to share one
- **Games**: platforms, developer, franchise, game modes, time to beat, and a play status of its own (unplayed, playing, played, saved, on hold, abandoned)
- **Edit and delete**: correct details, remove titles
- **Recommendations**: what people with overlapping taste also keep, across all media or seeded from one title you own, drawn from other libraries in aggregate and never anyone's individual list
- **A dated diary**: log finishes and re-reads, rewatches, and re-listens with dates (a year alone is kept as a year), set or fix started, finished, and added dates, and backfill up to 250 entries in one call
- **Undo**: clear a rating, delete a logged event
- **Challenges**: keep a reading or watching challenge you're doing, its dates, prompts and count, and the titles you pick for each prompt
- **Your page**: headline, currently, style, pins, your 9, favorites, reviews, and what's hidden
- **Recently added**: your library in the order you added it
- **Exact matching**: every tool that acts on one item takes its id as well as its title; an ambiguous title returns the candidates and changes nothing
- **Many at once**: add or change up to 250 titles in one go
- **Book search**: by meaning, inside EPUBs and PDFs you uploaded
- **The world outside**: trailers, interviews and essays come from your assistant's own web search

Metadata sources: Open Library for books, TMDB for movies, TVDB for shows, Discogs for albums, AniList for anime and manga, Podcast Index for podcasts, and IGDB for games. Games metadata is powered by IGDB.com.

---

## Try It

Three prompts that show the core of it (with a few items in your library):

1. **Build and read the library:** "Add Piranesi, In Rainbows and the movie Arrival, then tell me what those three have in common."
2. **Recommendations with a reason:** "/achriom:recommend something like Blade Runner, but a book."
3. **A dated diary:** "I rewatched Heat last night and finished The Wire back in 2019. Log both, then show me my last five additions."

More: "/achriom:deep-dive OK Computer", "/achriom:discover memory across everything I own", "/achriom:lists start a list called Rainy Sunday with Paterson and Blue Velvet", "/achriom:watched where was I on Severance?"

## Troubleshooting

- **The tools do not appear.** In Claude, look at your connectors and plugins and check Achriom shows as connected. If not, remove it and add it again, then sign in.
- **"Authentication required" or a sign-in loop.** Sign out of the connector and connect again; the sign-in is your Achriom account (Apple, Google or email).
- **A title lands on the wrong edition or movie.** Say the year or the maker ("Dune, the 1984 movie"). When a title is ambiguous the tools return the candidates and change nothing; say which one you meant.
- **Something still does not work.** Write to hello@achriom.com with what you asked and roughly when.

## Privacy and Support

The connector reads and writes only your own Achriom library. It does not read your Claude conversations, memory or files; it sees only what Claude sends in a tool call.

- [Privacy policy](https://achriom.com/privacy)
- [Terms](https://achriom.com/terms)
- Support and security reports: hello@achriom.com

An Achriom account is all you need, and everything here is included.
