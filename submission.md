# Mixtape — Bug Hunt Submission

## AI Usage

I used Claude (via Claude Code) as my primary tool throughout this project,
for codebase orientation, reproduction, and debugging — not just for writing
the final fix lines. Specifics, including where it helped and where I had to
verify or correct its direction:

- **Codebase orientation:** gave it each file in `routes/` and `services/`
  and asked what each function does and how routes call into services. This
  produced the codebase map quickly, but the useful part was cross-checking
  its claims against the actual file contents myself (e.g. confirming
  `routes/` really is a thin pass-through with no business logic, rather than
  taking that summary at face value).

- **Data flow tracing:** asked it to trace the rating → notification call
  chain and to diff `rate_song()` against `add_to_playlist()` in the same
  file. Having it lay both functions side by side made the missing
  `create_notification()` call in `rate_song()` immediately visible — this is
  a case where "give the AI two similar code paths and ask what's different"
  worked exactly as expected.

- **Reproduction, not just explanation:** rather than asking it to "find the
  bug," I had it actually run the app (`flask run`), query the seeded SQLite
  DB, hit live endpoints with `curl`, and write small throwaway scripts that
  called the real service functions directly with controlled inputs (e.g.
  simulating a Saturday→Sunday transition for the streak bug, since real
  calendar time can't be fast-forwarded in one sitting). This caught things a
  pure code-reading pass would have missed.

- **Where it was wrong / where I had to verify:** the codebase map's initial
  read of Issue #3 (`search_songs()`'s missing `.distinct()` on a fan-out
  join) looked like an obviously correct diagnosis just from reading the
  code — and I initially planned to fix it on that basis. But when we
  actually tried to reproduce it live, it didn't reproduce: hitting
  `GET /songs/search?q=Anthem` returned the 3-tag song once, not three times.
  Rather than accept "the code looks buggy" as sufficient, we verified with
  raw SQL execution (confirmed the join really does fan out to 3 rows at the
  database level) and a minimal two-table reproduction with no relation to
  the `Song`/`Tag` models at all — which showed the installed SQLAlchemy
  version (2.0.51) auto-deduplicates `Query.all()` results on a plain
  fan-out join, independent of any app code. That's a case where "the code
  is wrong" and "the bug is observable" turned out to be different
  questions, and only actually running the app answered the second one. I
  swapped Issue #3 out for Issue #4 as a result, instead of fixing something
  I couldn't demonstrate was broken.

- **Bonus finding, not blindly trusted either:** while reproducing Issue #5
  live, a `POST /playlists/<id>/songs` call 500'd. Rather than assume this
  was expected or unrelated, we pulled the actual traceback from the Flask
  log, which pointed to a NOT NULL constraint on `playlist_entries.position` —
  a second, undocumented bug in `add_to_playlist()`. It's noted in the
  reproduction section but intentionally left unfixed, since it wasn't one
  of the three bugs I chose to fix.

- **Verification discipline:** for every fix, I had it run the existing
  `pytest` suite before and after, plus manual before/after checks on both
  sides of each boundary condition (e.g. a real skipped day still resets the
  streak; a single-song playlist doesn't come back empty). I treated "the
  fix looks right" as insufficient — the standard was the test suite passing
  and the originally-reported symptom no longer reproducing.

## Codebase Map

### App structure

- **app.py** — Flask application factory (`create_app`). Configures a SQLite DB
  (`DATABASE_URL` env var, falling back to `sqlite:///mixtape.db`), initializes
  `flask_sqlalchemy`, and registers four blueprints under path prefixes:
  `/songs`, `/playlists`, `/users`, `/feed`. Calls `db.create_all()` at startup
  so the schema exists even without migrations. There is no `/` route — the
  app is a pure JSON API, so hitting the bare root URL in a browser always 404s.

- **models.py** — SQLAlchemy models for every entity:
  - `User` — has `listening_streak` (int) and `last_listened_at` (datetime)
    columns used directly by the streak feature (no separate streak table).
    Friendship is a self-referential many-to-many via the `friendships`
    association table, and it's stored **symmetrically**: seed data inserts
    both `(u1, u2)` and `(u2, u1)` rows so `user.friends` works in either
    direction without a join-time OR condition.
  - `Song` — belongs to the user who shared it (`shared_by`), has many
    `Rating`s and `ListeningEvent`s, and a many-to-many `tags` relationship
    through the `song_tags` association table.
  - `ListeningEvent` — one row per (user, song, timestamp) play. This is the
    raw event log that both the streak feature and the "listening now"/activity
    feed are derived from.
  - `Rating` — one row per (user, song), enforced by a `UniqueConstraint`, so
    rating twice updates the existing row rather than creating a new one.
  - `Playlist` — songs live in a many-to-many `playlist_entries` table that
    (unlike `song_tags`) carries extra columns: `position` (explicit ordering,
    not insertion order), `added_by`, `added_at`. This is why playlist songs
    have a deterministic order.
  - `Notification` — generic `(user_id, notification_type, body, read)` row.
    There's no polymorphism/subclassing — every notification type (playlist add,
    rating, etc.) is just a differently-typed row with a pre-rendered body string.

- **routes/** — one blueprint per resource (`songs.py`, `playlists.py`,
  `users.py`, `feed.py`). Every route follows the same shape: parse
  request args/JSON → call exactly one `services/` function → serialize the
  result with `jsonify`, converting a caught `ValueError` into a 4xx response.
  No business logic lives in routes.

- **services/** — where all the actual logic (and all the bugs) live:
  - `streak_service.py` — `record_listening_event()` writes a `ListeningEvent`
    then calls `update_listening_streak()`, which compares `today` to the date
    of `user.last_listened_at` and increments/resets `user.listening_streak`.
  - `feed_service.py` — `get_friends_listening_now()` finds the current user's
    friends, pulls their `ListeningEvent`s newer than a cutoff, and dedupes to
    one (most recent) event per friend. `get_activity_feed()` is the
    non-time-filtered sibling (just the last N events).
  - `search_service.py` — `search_songs()` matches title/artist case-insensitively.
  - `notification_service.py` — `create_notification()` is the generic
    constructor; `add_to_playlist()` and `rate_song()` are the two call sites
    that are supposed to trigger it.
  - `playlist_service.py` — `get_playlist_songs()` joins `playlist_entries` to
    fetch songs in `position` order.

- **tests/** — `test_streaks.py`, `test_search.py`, `test_playlists.py` each
  pin down the *expected* behavior for issues #1, #3, and #5 respectively, with
  comments like `# Bug causes this to return 4` marking the known-failing
  assertion. These tests currently fail against the buggy service code — they
  are the acceptance criteria for those three fixes, not new tests to write.

- **seed_data.py** — builds 5 users with a fixed friendship graph, 25 songs
  split into "0 tags / 1 tag / 3+ tags" groups (deliberately, to expose issue
  #3), 3 playlists, and a mix of recent (~10-25 min old) vs. older (2-58 hrs
  old) listening events (to expose issue #2).

### Pattern noticed

Every route is a thin adapter: parse → delegate to one `services/` function →
serialize. All state mutation and query logic is isolated in `services/`,
which is also exactly where the README says the five bugs live — the layering
makes each bug a one-function, one-file fix rather than something spread
across the request path.

### Data flow trace — user rates a song

1. Client sends `POST /songs/<song_id>/rate` with `{"user_id", "score"}`.
2. `routes/songs.py::rate()` validates presence of `user_id`/`score`, then
   calls `services.notification_service.rate_song(user_id, song_id, score)`.
3. `rate_song()` validates the score range, looks up the `Song` and `User`,
   checks for an existing `Rating` row for that `(user, song)` pair (upsert
   via the unique constraint), saves it, and returns the `Rating`.
4. **Notably, `rate_song()` never calls `create_notification()`** — contrast
   with `add_to_playlist()` in the same file, which explicitly calls
   `create_notification(..., notification_type="song_added_to_playlist", ...)`
   after appending the song to the playlist. This asymmetry — one mutation
   path notifies, the sibling path doesn't — is issue #4: the rating is
   persisted correctly (`GET /songs/<id>` reflects it), but nothing ever
   writes a `Notification` row for the song's original sharer, so it can never
   appear from `GET /users/<id>/notifications`.

### What I found reading each service (to verify before fixing)

- **Issue #1 (streak resets on Sunday)** — `update_listening_streak()` in
  `streak_service.py:73` has `elif days_since_last == 1 and today.weekday() != 6:`.
  When `days_since_last == 1` (a true consecutive day) but today is Sunday
  (`weekday() == 6`), this condition is `False`, so execution falls into the
  `else` branch and resets the streak to 1 instead of incrementing — exactly
  matching kenji's report and the failing `test_streak_increments_on_sunday`.

- **Issue #2 (stale "listening now")** — `feed_service.py` uses
  `RECENT_THRESHOLD = timedelta(hours=24)` as a rolling window
  (`now - 24h`), not a calendar-day boundary. A friend who listened at 11pm
  stays "listening now" until 11pm the *next* day, not until midnight —
  matching nova's report exactly.

- **Issue #3 (duplicate search results)** — `search_songs()` in
  `search_service.py` does `.outerjoin(song_tags, ...)` against `Song` with no
  `.distinct()`. A song joined to N tag rows fans out into N result rows.
  Untagged/single-tag songs look fine; 3-tag songs (like "Crown Heights
  Anthem") come back 3 times — matching simone's report and
  `test_search_no_duplicates_multi_tag_song`.

- **Issue #4 (missing rating notification)** — see trace above:
  `rate_song()` has no `create_notification()` call at all.

- **Issue #5 (last playlist song missing)** — `get_playlist_songs()` in
  `playlist_service.py:66` returns `[song.to_dict() for song in songs[:-1]]`
  — the `[:-1]` slice unconditionally drops the last song in position order,
  i.e. whichever was added most recently. Matches darius's report (always the
  newest song missing, "freed" once another song is added after it) and
  `test_playlist_returns_all_songs`.

## Reproduction (Milestone 2)

Chosen bugs: **#1, #4, #5**. All three were reproduced against the real
running app (`flask run`) and the seeded database, with **no source changes**.
Any DB rows created during reproduction (a test rating, a test playlist entry)
were deleted afterward to restore the seeded state.

### Issue #1 — streak resets on Sunday

**How reproduced:** real calendar-day progression can't be triggered live in
one sitting, so I called the actual (unmodified) `update_listening_streak()`
function directly against a `User` row with `listening_streak=12` and
`last_listened_at` set to Saturday 2026-07-04 22:00 UTC (kenji's real starting
streak value), then invoked it again with `now = Sunday 2026-07-05 08:00 UTC`
— a true consecutive day.

**Result:** streak dropped from 12 → **1** instead of incrementing to 13.
Continuing to Monday 2026-07-06 bumped it to 2 — matching kenji's report
exactly ("This is the second time it's happened, and both times it was a
Sunday... Listening again on Monday bumped it to 2").

**Root cause confirmed:** `today.weekday() != 6` in `streak_service.py:73`
treats Sunday as a special case that forces a reset even when
`days_since_last == 1`.

### Issue #4 — no notification when a friend rates your song

**How reproduced:**
1. `GET /users/<nova_id>/notifications` — baseline: 1 existing notification
   (a working "song added to playlist" notification from seed data).
2. `POST /songs/<midnight_drive_id>/rate` with
   `{"user_id": "<kenji_id>", "score": 5}` — song is shared by nova, rated by
   kenji (her friend). Response: `201`, rating created successfully.
3. Verified the `Rating` row directly in the DB — persisted correctly
   (user_id, song_id, score=5).
4. `GET /users/<nova_id>/notifications` again — **still only 1 notification**,
   the same playlist-add one from step 1. No new notification was created for
   the rating.

**Result:** matches aaliya's report precisely — "rating is saved... but no
notification is ever created."

**Root cause confirmed:** `rate_song()` in `notification_service.py` never
calls `create_notification()`, unlike its sibling `add_to_playlist()` in the
same file which does.

### Issue #5 — last playlist song missing

**How reproduced:**
1. Queried `playlist_entries` directly for "Friday Energy" (darius's own
   playlist): 7 raw rows, positions 1–7.
2. `GET /playlists/<friday_energy_id>/songs` — API returned `count: 6`,
   missing position 7 ("Harlem Renaissance").
3. Simulated adding an 8th song (`add_to_playlist`/`POST` is separately broken
   — see below — so I inserted the `playlist_entries` row directly, the same
   way `seed_data.py` does) at position 8.
4. Re-fetched — API now returned `count: 7`: position 7 ("Harlem Renaissance")
   reappeared, and position 8 (the newly added song) became the new missing
   entry.

**Result:** exactly matches darius's report — the last-added song is always
hidden, and adding another song "frees" the previous one while hiding the new
one.

**Root cause confirmed:** `get_playlist_songs()` in `playlist_service.py:66`
does `songs[:-1]`, unconditionally dropping the last song in position order.

**Side discovery (not one of the 5 tracked issues):** `POST
/playlists/<id>/songs` currently 500s on every call —
`add_to_playlist()` does `playlist.songs.append(song)`, but `playlist_entries`
has NOT-NULL columns (`position`, `added_by`) that a plain `secondary=`
relationship append doesn't populate, causing
`sqlite3.IntegrityError: NOT NULL constraint failed: playlist_entries.position`.
This blocks the "add a song via the API" step of reproducing #5 through the
route (worked around via direct DB insert instead) and is out of scope for the
three chosen fixes, but worth flagging separately.

## Root Cause Analysis

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** called the real, unmodified `update_listening_streak()`
directly against a `User` with `listening_streak=12` (kenji's actual seeded
value) and `last_listened_at` set to Saturday 2026-07-04 22:00 UTC, then
invoked it again with `now` = Sunday 2026-07-05 08:00 UTC — a genuine
consecutive day. Streak dropped to 1 instead of rising to 13, and a follow-up
call for Monday brought it to 2 — matching kenji's exact numbers.

**How I found the root cause:** started at `record_listening_event()` in
`streak_service.py`, which is the only function `routes/songs.py::listen()`
calls. It delegates all streak math to `update_listening_streak()`. Reading
that function line by line: it computes `days_since_last` correctly, and the
`days_since_last == 0` (same day) and `else` (real gap) branches looked
correct. The `elif` branch was the odd one out —
`elif days_since_last == 1 and today.weekday() != 6:` — an `and` clause that
has nothing to do with "was this a consecutive day," which is the only
question this function is supposed to answer. That extra condition, and the
fact that `weekday() == 6` is Sunday, was the moment I was confident: it's not
a suspicious area, it's the literal single line deciding "was this a
consecutive day" and then additionally, wrongly, asking "and is today not
Sunday."

**The root cause:** `days_since_last == 1` alone means the user listened
today and last listened exactly one calendar day ago — the definition of a
consecutive-day streak, regardless of which weekday it lands on. The code
added `and today.weekday() != 6`, so whenever the consecutive day happened to
be a Sunday (`datetime.weekday()` returns `6` for Sunday), the whole `elif`
evaluated to `False` and execution fell through to the `else` branch, which
resets `listening_streak` to `1` — identical to what happens on a real
skipped day. There was no reason for a weekday check to be part of a
"was yesterday exactly one day ago" comparison; it silently turned every
Sunday into a false skipped-day.

**My fix and side-effect check:** removed `and today.weekday() != 6` from the
`elif`, leaving `elif days_since_last == 1:` as the sole condition for
incrementing. Ran `pytest tests/test_streaks.py -v` — all 5 tests pass,
including `test_streak_increments_on_sunday` which previously failed. Also
re-verified manually: consecutive Saturday → Sunday → Monday now correctly
goes 12 → 13 → 14, and separately confirmed the other side of the boundary
still works — a real skipped day (Saturday → Monday, skipping Sunday
entirely) still resets the streak to 1, so genuine gaps are unaffected.

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** on the real running server, checked
`GET /users/<nova_id>/notifications` (baseline: 1 existing notification),
then `POST /songs/<midnight_drive_id>/rate` with kenji rating a song nova
shared, confirmed via direct DB query that the `Rating` row was saved
correctly, then re-checked nova's notifications — still just the 1 original
notification, nothing new for the rating.

**How I found the root cause:** started at `routes/songs.py::rate()`, which
calls `services.notification_service.rate_song()` — the only function in the
call path. Read `rate_song()` top to bottom: it validates the score,
validates the song/user exist, upserts the `Rating` row, commits, and
returns. There is no other function call after the commit — nothing that
could plausibly create a `Notification`. To confirm this wasn't just a
naming/indirection issue, I diffed it against `add_to_playlist()` in the same
file, since that's the working notification path from the same module. Both
functions have the identical shape (look up entities → mutate → check
`song.shared_by != actor_id` → notify), but `add_to_playlist()` has a final
block calling `create_notification(...)` and `rate_song()` has no equivalent
block at all — confirmed by re-reading the full function body, not just
skimming for a call.

**The root cause:** `rate_song()` in `notification_service.py` saves the
`Rating` row and returns without ever calling `create_notification()`. It's
not a broken condition or wrong comparison — the notification step is simply
absent from this function, while its sibling `add_to_playlist()` in the same
file has the equivalent step. Nothing routes a rating event to the
notification system at all, so no `Notification` row can ever exist for a
rating, for any user.

**My fix and side-effect check:** added a block at the end of `rate_song()`,
mirroring `add_to_playlist()`'s pattern exactly — if `song.shared_by !=
user_id`, call `create_notification(user_id=song.shared_by,
notification_type="song_rated", body=f"{rater.username} rated your song
'{song.title}' {score} stars.")`. Verified: (1) a friend rating creates
exactly one notification with the correct body/type; (2) a user rating their
own shared song does **not** self-notify (checked before/after counts stay
equal), matching the same guard `add_to_playlist()` uses; (3) ran the full
`pytest tests/` suite — the streak and search suites are unaffected (11
passed), and the only failures are the two pre-existing, not-yet-fixed
`test_playlists.py` failures for Issue #5, confirming this change didn't
touch playlist behavior.

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** on the real running server, queried
`playlist_entries` directly for "Friday Energy" (darius's own playlist) and
found 7 raw rows (positions 1–7), then called
`GET /playlists/<friday_energy_id>/songs`, which returned `count: 6`, missing
position 7. Simulated adding an 8th song via a direct `playlist_entries`
insert (since `POST` to that route is separately broken — see side discovery
above) and re-fetched: position 7 reappeared and position 8 (the new song)
became the new missing entry — the exact "swap" darius described.

**How I found the root cause:** started at `routes/playlists.py::get_songs()`,
which calls `services.playlist_service.get_playlist_songs()` — the only
function in the path. Read it top to bottom: it validates the playlist
exists, then builds a query joining `playlist_entries` and ordering by
`position` ascending — correct so far, and matches the docstring's claim that
songs come back "in the order they were added." The very next and only other
line is `return [song.to_dict() for song in songs[:-1]]`. That `[:-1]` was
the moment of certainty: the query itself is right (verified by printing
`songs` before the return and seeing all 7 in correct order), but the return
statement slices off the last element of an already-correctly-ordered list —
which, combined with ascending position order, is always the most recently
added song. The function's own docstring even says "this function returns
all songs in the playlist," directly contradicting the line right below it.

**The root cause:** `get_playlist_songs()` queries and orders the songs
correctly, but its return statement applies a Python slice, `songs[:-1]`,
that unconditionally drops the last item of the list before converting to
dicts. Because the list is ordered ascending by `position`, the dropped item
is always the highest-position (most recently added) song — not a random
one. This explains darius's exact symptom: the count reported by the
playlist's song list is always one less than reality, the missing song is
always the newest, and adding another song "frees" the previous most-recent
song only because the new song becomes the new highest position and is now
the one getting sliced off.

**My fix and side-effect check:** changed the return line to
`[song.to_dict() for song in songs]`, removing the slice entirely — no other
line needed to change since the query/ordering logic was already correct.
Verified: (1) `pytest tests/` — all 13 tests pass, including both
`test_playlist_returns_all_songs` and `test_playlist_returns_songs_in_order`,
which were the two failing before this fix; (2) manually checked the sharper
edge of this same boundary — a playlist with exactly one song — which the
old code would have returned as an **empty list** (`[x][:-1] == []`); after
the fix it correctly returns that one song; (3) re-confirmed ordering is
still ascending by position (not just "all songs present, order unchecked").
