# MixTape Starter - Codebase Map

## AI Usage

I used an AI assistant (Claude Code) throughout this project as a reading and tracing partner, not as a bug-finder. Specifically:

- **Codebase orientation.** I had the AI summarize each `services/*.py` file — "what is this module responsible for, what are its functions" — to build the mental model faster than reading cold. I verified every summary against the source myself before trusting it.
- **Targeted concept questions.** Once I had narrowed a bug to a specific line, I asked focused questions like "what does Python's `datetime.weekday()` return for Sunday?" (answer: `6`) and "does a SQL `JOIN` against a one-to-many association table multiply result rows?" (answer: yes — one row per match). These confirmed diagnoses I had already formed by reading the code.
- **Where I verified myself / AI was incomplete.** I did not let the AI declare root causes. For every bug I reproduced the behavior first (running the existing pytest suite and the seed data), read the relevant function top-down from its route, and only then formed a hypothesis. The test suite (`3 failed, 10 passed` at baseline) was my ground truth, not the AI's claims. For Issue #2 and #4 there are no failing tests, so I reasoned from the seed-data comments and the existing working code path (`add_to_playlist`) rather than any AI assertion.


## Codebase Map
- `app.py` - Flask app factory. Builds the app, hooks up database (SQLite by default), registers all route blueprints (songs, playlists, users, feed), creates DB tables on startup. 
- `models.py` - Defines database tables (User, Song, Tag, Playlist, Rating, ListeningEvent, Notification) plus the many-to-many link tables for friendships, song tags, and playlist songs. Each model has a `to_dict()` for turning it into JSON. This is the single source of truth for what data looks like.
- `routes/` - Entry points for the app (API endpoints).
    - `songs.py` - Endpoints for `/songs` such as: search songs, get one song, rate a song, log a listen.
    - `playlists.py` - Endpoints for `/playlists` such as: create playlist, get playlist info, list/add songs in a playlist.
    - `users.py` - Endpoints for `/users` such as: get user profile, get streak, get/mark notifications.
    - `feed.py` - Endpoints for `/feed` such as: friends currently listening, general friend activity feed.
- `services/` - Business logic layers
    - `feed_service.py` - Builds the "friends listening now" list (last 24h, one song per friend) and the general activity feed (most recent N events from friends, no time cutoff).
    - `notification_service.py` - Creates/reads/marks-read notifications, and handles rating a song and adding a song to a playlist (which also fires a notification to whoever originally shared the song).
    - `playlist_service.py` - Create playlist, fetch a playlist's metadata, fetch a playlist's songs in order, list a user's playlists.
    - `search_service.py` - Searches songs by title/artist (case-insensitive) and fetches a single song by id.
    - `streak_service.py` - Tracks listening streaks: logs a listen, and increments/resets a user's daily streak counter based on whether they listened yesterday, today, or missed a day.
- `seed_data.py` - One-off script (`python seed_data.py`) that wipes and repopulates the DB with sample users, songs, tags, playlists, listening events, and notifications for local testing/demo.
- `tests/` - Automated tests (pytest) for the service layer, run against an in-memory SQLite DB.
    - `test_playlists.py` - Checks playlist song retrieval returns all songs, in correct order, and handles empty playlists.
    - `test_search.py` - Checks song search matches correctly and doesn't duplicate songs that have multiple tags.
    - `test_streaks.py` - Checks streak logic: starts at 1, increments on consecutive days, doesn't double-count same-day listens, resets after a skipped day, handles weekend edge case.

### Data Flow
**Feature: adding a song to a playlist triggers a notification**
1. Client sends `POST /playlists/<playlist_id>/songs` with JSON body `{song_id, added_by}` (`routes/playlists.py: add_song`).
2. Route validates `song_id` and `added_by` are present, then calls `add_to_playlist(playlist_id, song_id, added_by)` (`services/notification_service.py`).
3. `add_to_playlist` looks up the `Song`, the adding `User`, and the `Playlist` by id — raises `ValueError` (→ 400 response) if any are missing.
4. If the song isn't already in `playlist.songs`, it's appended and `db.session.commit()` persists the new `playlist_entries` row.
5. If the adder isn't the song's original sharer (`song.shared_by != added_by_user_id`), `create_notification(...)` is called to build and save a `Notification` for the original sharer, with a body like `"{adder} added your song '{title}' to the playlist '{name}'."`.
6. Route returns `{"message": "Song added to playlist"}, 201` on success.
7. Later, the notified user fetches `GET /users/<user_id>/notifications` (`routes/users.py`), which calls `get_notifications` to read back the saved `Notification` rows.

### Patterns I Noticed
- **Thin routes, fat services.** Each file in `routes/` owns one URL prefix and just parses the request (query params/JSON body) and returns `jsonify(...)`. Actual logic lives in `services/`. Routes never touch the DB directly except `users.py` doing a simple lookup.
- **One service file per feature area**, matching one blueprint per feature area (songs ↔ search/notification/streak services, playlists ↔ playlist service, etc.) — but services also call each other (e.g. `notification_service.add_to_playlist` reaches into `playlist_service`), so the boundary is by responsibility, not strict ownership.
- **Consistent "not found" error pattern.** Services raise `ValueError` when a lookup (user/song/playlist/notification) fails; routes catch `ValueError` and convert it to a JSON error response (404 for missing resources, 400 for bad input).
- **`to_dict()` convention.** Every model has a `to_dict()` method for JSON serialization instead of a separate serializer layer — routes/services call `.to_dict()` right before returning.
- **Many-to-many via raw association tables**, not model classes (friendships, song_tags, playlist_entries) — inserted/queried directly with `db.Table` + `.insert()`/joins rather than through ORM relationship objects in most services.

## Root Cause Analysis

### Issue 1: Friends Listening Now shows people from yesterday (`feed_service.py`)

**How I reproduced it** — Ran the seed script (`python seed_data.py`) and then just called `get_friends_listening_now()` for `nova` directly in a Python shell, after adding a fake `ListeningEvent` for friend `simone` from 2 hours ago (nothing more recent for her). Sure enough, that 2-hour-old listen showed up like it was happening right now.

**How I found the root cause** — Opened `feed_service.py` and read through `get_friends_listening_now`. It builds `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` and filters on `listened_at >= cutoff`, where `RECENT_THRESHOLD = timedelta(hours=24)`. What gave the bug away was a comment in `seed_data.py` sitting right above the event inserts: `# Recent events (within the past 30 minutes) — should appear in "listening now"`. That's the tell — the feature is supposed to mean "last 30 minutes," not "last 24 hours."

**The root cause** — `RECENT_THRESHOLD` is set to `timedelta(hours=24)` when it should be way smaller. Nothing wrong with the query, the ordering, or the per-friend dedup logic — they're all doing exactly what they're supposed to. It's just that "24 hours" is a terrible definition of "listening now," so a friend who listened yesterday still counts as "now."

**My fix and side-effect check** — Changed `RECENT_THRESHOLD = timedelta(hours=24)` to `RECENT_THRESHOLD = timedelta(minutes=30)` (one-line change, `feed_service.py:13`). Re-ran my repro and the 2-hour-old event for `simone` is gone now, while friends with events inside the 30-minute window still show up fine. Double-checked `get_activity_feed` too since it's in the same file — its docstring says it's *not* supposed to be recency-filtered and it doesn't touch `RECENT_THRESHOLD` at all, so it's unaffected.

### Issue 2: The same song keeps showing up twice in search (`search_service.py`)

**How I reproduced it** — Ran the existing `tests/test_search.py` first, and also just called `search_songs()` by hand against a fresh DB (using the exact fixture from the test — a song with 3 tags) and against the real seeded DB. Weirdly, I couldn't actually get a duplicate to show up — every result came back as one row per song.

**How I found the root cause** — Read through `search_service.py`. `search_songs` does `db.session.query(Song).outerjoin(song_tags, ...).filter(...).all()`, no `.distinct()` anywhere. A LEFT JOIN against `song_tags` means you get one row per `(song, tag)` pair, so a song with 3 tags should spit out 3 rows. I checked this directly by grabbing the compiled SQL and running it straight through `db.session.execute()` (skipping the ORM) — and 23 rows came back for 13 songs, exactly the tag-count blowup I expected. But when I ran it through the normal `db.session.query(Song)...all()` path, I only got 13 rows back. Turns out the old-style SQLAlchemy `Query` API automatically dedupes rows by primary key when you're loading full entity objects — even without `.distinct()`. That's why the checked-in test (which literally has a comment saying "Should be 1, bug causes it to be 3") passes right now: the duplication is real at the SQL level, it's just getting quietly cleaned up by an ORM implementation detail before it reaches the caller.

**The root cause** — The join against `song_tags` multiplies each song's row by however many tags it has, and there's no `.distinct()` to collapse that back down. On top of that, the join doesn't even need to be there — `Song.to_dict()` pulls tags from a totally separate relationship (`lazy="subquery"`), not from this join. So the join's only real effect is blowing up the row count, and the code is currently "safe" only by accident, because it's leaning on an ORM quirk instead of actually saying what it means. That's fragile — switch to a different query style (e.g. `select()`/`Session.execute`) and the duplicates would come right back.

**My fix and side-effect check** — Added `.distinct()` to the query in `search_songs`, right before `.all()`. Now the dedupe is explicit instead of accidental. Ran the full `tests/test_search.py` suite — all 5 pass, including the 0/1/3-tag duplicate checks — and also spot-checked a few search terms against the real seeded DB, still no dupes and same counts as before. `get_song()` in the same file doesn't use any joins so I didn't touch it and it's not affected.

### Issue 3: The last song in a playlist never shows up (`playlist_service.py`)

**How I reproduced it** — I ran the existing `tests/test_playlists.py`. `test_playlist_returns_all_songs` (5-song playlist fixture) failed, came back with 4 songs instead of 5. The test even has a comment calling this out already ("Bug causes this to return 4"), so this one was pretty easy to spot.

**How I found the root cause** — Opened `get_playlist_songs()` in `playlist_service.py`. The query itself looked totally fine — joins on `playlist_entries`, orders by position ascending, `.all()` — builds the right list into `songs`. Then right at the return line: `[song.to_dict() for song in songs[:-1]]`. That `[:-1]` was the whole problem — it chops the last item off a list that was already correct, right before returning it. It just always drops whatever's last.

**The root cause** — `songs[:-1]` slices off the last song from an already-correctly-ordered list, right before it gets serialized. Nothing wrong with the query — it fetches every song correctly, in the right order — the bug is purely in that one slice.

**My fix and side-effect check** — Changed `songs[:-1]` to just `songs`. Also removed a docstring note that had been "documenting" the truncation as if it were intentional, which it clearly wasn't. Ran `tests/test_playlists.py`, all 3 pass now, including the ordering test and the empty-playlist edge case (empty list sliced with `[:-1]` was already `[]`, so that case was never actually affected by the bug). Also glanced at `get_playlist()` and `get_user_playlists()` in the same file — neither one calls `get_playlist_songs()` or touches that slice, so nothing else changes.
