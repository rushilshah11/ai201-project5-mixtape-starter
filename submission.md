## Codebase Map

### Main files and their roles

- **`app.py`** — Flask application factory. Creates the shared `db` (SQLAlchemy) object,
  registers four blueprints (`songs`, `playlists`, `users`, `feed`), and calls
  `db.create_all()` on startup.

- **`models.py`** — Defines 7 models: `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`,
  `Playlist`, `Notification`, plus three association tables (`friendships`, `song_tags`,
  `playlist_entries`). `playlist_entries` is not a plain many-to-many join — it carries
  extra columns (`position`, `added_by`, `added_at`), so a song's place in a playlist is
  explicit rather than inferred from insertion order.

- **`routes/`** — Thin HTTP layer, one blueprint per resource:
  - `songs.py` — search, get one song, rate a song, log a listen
  - `playlists.py` — create playlist, get metadata, list songs, add a song
  - `users.py` — get user, get streak, get/mark-read notifications
  - `feed.py` — "listening now" feed and general activity feed

  Every route follows the same shape: parse the request → call exactly one service
  function → catch `ValueError` → return JSON. No business logic lives in the routes.

- **`services/`** — Where all the logic lives:
  - `streak_service.py` — updates a user's daily listening streak based on
    `last_listened_at`
  - `feed_service.py` — "friends listening now" (24-hour window, deduped to one song
    per friend) and a raw activity feed (no time filter, just the latest N events)
  - `search_service.py` — title/artist search via case-insensitive `ilike`, joined
    with tags
  - `notification_service.py` — creates and retrieves notifications; also owns
    `rate_song` (ratings are handled here, not in a separate ratings service) and
    `add_to_playlist`
  - `playlist_service.py` — playlist creation and reads; `get_playlist_songs` orders
    results by the `position` column on `playlist_entries`

### Data flow — user rates a song

`POST /songs/<song_id>/rate` in `routes/songs.py` pulls `user_id` and `score` from the
JSON body and calls `notification_service.rate_song(user_id, song_id, score)`. That
function validates the score is between 1 and 5, looks up the song and the user, then
checks for an existing `Rating` row for that `(user_id, song_id)` pair — there's a unique
constraint on that combination in the model. If a rating already exists it updates the
score in place; otherwise it creates a new `Rating` row. It commits and returns the
`Rating` object, and the route serializes it with `.to_dict()`.

Pattern worth noting: `rate_song` lives inside `notification_service.py` even though the
module docstring describes it as handling "creating and retrieving notifications."
Compare this to `add_to_playlist` in the same file, which calls `create_notification()`
after adding the song — `rate_song` has no equivalent call.

### Patterns noticed

- Routes are pure I/O adapters; all logic (and all five bugs) live in `services/`.
- IDs are UUID strings everywhere, not autoincrement integers.
- Several services import models lazily inside functions (e.g. `from models import
Playlist` inside `add_to_playlist`) rather than at the top of the file — likely to
  avoid a circular import since `models.py` imports `db` from `app.py`.
- Datetime handling is UTC-aware (`datetime.now(timezone.utc)`), but `streak_service`
  has a defensive `.replace(tzinfo=...)` fallback for values that might come back
  naive — suggesting someone hit a naive/aware mismatch before.

## Issue #1: My listening streak keeps resetting

**How I reproduced it**
Seeded user `darius` had `listening_streak = 3` with `last_listened_at` set to
yesterday. I logged a new listening event for him today (a Sunday) via
`POST /songs/<song_id>/listen`. Since this was a consecutive calendar day, I expected
`GET /users/<user_id>/streak` to return 4. Instead it returned 1 — the streak had reset
instead of incrementing.

**How I found the root cause**
I traced the call chain: `routes/songs.py` → `record_listening_event()` →
`update_listening_streak()` in `services/streak_service.py`. Reading the function,
the branch that decides increment-vs-reset is:

```python
elif days_since_last == 1 and today.weekday() != 6:
    user.listening_streak += 1
else:
    user.listening_streak = 1
```

I confirmed in a Python shell that `datetime(2026, 7, 5).weekday()` (today's date)
returns `6`, meaning Python's `weekday()` uses Monday=0 ... Sunday=6. I then checked
the function's own docstring and the README/issue list for any mention of a weekly
reset rule — there is none. The spec only describes day-to-day continuity ("if the
user listened yesterday: streak increments by 1"). That confirmed `today.weekday() != 6`
is not an intentional weekly-reset feature; it's an incorrect condition that doesn't
belong in the day-to-day logic at all.

**The root cause**
`update_listening_streak()` correctly computes `days_since_last == 1` to detect a
consecutive-day listen, but the increment branch also requires
`today.weekday() != 6`. Since Python's `datetime.weekday()` returns `6` for Sunday,
this extra condition evaluates to `False` every Sunday — regardless of whether the
listen is actually consecutive. As a result, any listening event that lands on a
Sunday falls through to the `else` branch and resets the streak to 1, even when the
user listened on every prior day with no gap.

**My fix and side-effect check**
I removed the `and today.weekday() != 6` clause from the `elif`, since the docstring's
spec has no weekly-reset requirement and the condition has no legitimate purpose in
this function:

```python
elif days_since_last == 1:
    user.listening_streak += 1
```

To check for side effects, I reviewed the other two branches (`days_since_last == 0`
and `else`) — neither references `weekday()`, so removing the condition doesn't touch
same-day or gap-reset behavior. I re-ran the reproduction steps: with `darius` at
streak 3 and `last_listened_at` yesterday, logging a listen today now correctly
returns a streak of 4. I also re-tested a same-day listen (streak unchanged) and a
2+ day gap (resets to 1) to confirm those paths still behave as before.

## Issue #5: The last song in a playlist never shows up

**How I reproduced it**
Picked a seeded playlist and confirmed via `flask shell` that it had 7 rows in the
`playlist_entries` join table (matching `seed_data.py`, which assigns 7 songs to it).
Then called `GET /playlists/<playlist_id>/songs` and got back `count: 6` instead of 7
— one song short.

**How I found the root cause**
Traced the call chain: `routes/playlists.py` → `get_songs()` → `playlist_service.get_playlist_songs()`.
The function queries songs joined to `playlist_entries`, filtered by `playlist_id` and
ordered ascending by `position` — that part looked correct and matched the docstring.
The last line of the function was the giveaway:

```python
return [song.to_dict() for song in songs[:-1]]
```

`songs` is already the full, correctly ordered list at that point — the `[:-1]` slice
is applied afterward, right before returning. Nothing in the function's docstring,
the route, or anywhere else in the codebase calls for excluding a song from the
result.

**The root cause**
`get_playlist_songs()` builds the correct, fully ordered list of songs from the
query, but the return statement slices it with `songs[:-1]`, which drops the last
element of any list regardless of its length. Since the query orders songs ascending
by `position`, the last element is always the song at the highest position — i.e.,
the most recently added song in the playlist. This explains the exact symptom in
the bug report: it's not a random song that goes missing, it's always the last one,
on every playlist, every time.

**My fix and side-effect check**
Removed the slice so the full list is returned:

```python
return [song.to_dict() for song in songs]
```

Side-effect check: I re-ran the reproduction — the playlist that returned `count: 6`
now returns `count: 7`, matching the actual `playlist_entries` row count. I also
reasoned through the boundary case of a single-song playlist: under the old code,
`songs[:-1]` on a 1-item list returns an empty list, meaning a playlist with exactly
one song would have shown _zero_ songs — the fix resolves that case too. I checked
`get_playlist()` (metadata only, no song list) and `get_user_playlists()` and
confirmed neither touches this slicing logic, so they're unaffected by the change.

## Issue #4: I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it**
Picked a seeded song and its sharer, then had a different user rate the song via
`POST /songs/<song_id>/rate`. The rating itself succeeded (returned a valid `Rating`
object), but `GET /users/<sharer_id>/notifications` showed the same count before and
after (1 → 1) — no notification was created for the rating, even though the sharer
already had a working notification from an earlier playlist-add action.

**How I found the root cause**
Compared `add_to_playlist()` and `rate_song()` in `services/notification_service.py`
side by side, since both are meant to notify a song's original sharer about an
action taken by someone else. `add_to_playlist()` calls `create_notification(...)`
after adding the song, guarded by `if song.shared_by != added_by_user_id`. `rate_song()`
had no equivalent call anywhere in its body — it validated the score, created or
updated the `Rating` row, committed, and returned, with no notification step at all.

**The root cause**
This isn't a broken condition or typo — it's a missing feature. `rate_song()` never
calls `create_notification()`, so no `Notification` row is ever created when a song
gets rated, regardless of who rates it or how many times. The notification system
works correctly for playlist-adds because that code path was built out; the
equivalent call for ratings was simply never added.

**My fix and side-effect check**
Added a `create_notification` call in `rate_song()`, placed after the existing
`if/else` block that creates or updates the `Rating` (so it fires on both new
ratings and updates to an existing rating — a deliberate choice, since a sharer
may want to know if a friend changes their rating, not just the first time),
and before `db.session.commit()`. Guarded with `if rater.id != song.shared_by`
to match the self-action guard already used in `add_to_playlist`, so rating your
own shared song doesn't notify yourself:

```python
if rater.id != song.shared_by:
    create_notification(
        user_id=song.shared_by,


## AI Usage

I used Claude mainly for codebase orientation and during debugging.

**Codebase orientation:** I had Claude read through the full repo (`app.py`, `models.py`,
all route and service files) and summarize what each module was responsible for, and
trace one full data flow (a user rating a song) end to end. This became the basis of my
codebase map. I read the actual files myself afterward to confirm the summary matched
the code before including it in my submission.

**Debugging process:** For each bug, Claude walked me through reproducing the issue
against the running app *before* looking at any fix — for example, using seeded user
`darius`'s known streak state to trigger Issue #1 on a real Sunday, rather than guessing.
For Issue #1, Claude asked me to check what `datetime.weekday()` actually returns for
Sunday myself in a Python shell rather than just telling me, which is what led me to
find the `today.weekday() != 6` condition was wrong.

**Where I had to catch and correct Claude's suggestions:** For Issue #4, my first
attempt at the fix (drafted with Claude's guidance) copied the wrong `notification_type`
and referenced variables (`adder.username`, `playlist.name`) that don't exist in
`rate_song`'s scope — Claude prompted me to check this myself, and I corrected it to
use the actual variables in scope (`rater.username`) and the right type (`song_rated`).
I also had to decide myself whether the notification should fire only on new ratings
or on updates too, since Claude presented it as a judgment call rather than a fixed
answer.

**Where reproduction failed and changed my approach:** For Issue #3 (duplicate search
results), Claude and I could not reproduce the bug as described — testing showed
SQLAlchemy's ORM automatically deduplicates the join-based duplicate rows the seed data
and tests were written to expose. The existing `pytest tests/test_search.py` suite
passed cleanly. Rather than force a fix for a bug that doesn't currently reproduce, I
moved on to Issue #5 per the assignment's own guidance, and I'm noting this as a
documented near-miss rather than a completed fix.

**What I verified myself:** For every fix, I ran the actual reproduction steps against
the live app before and after the code change, checked side effects Claude prompted me
to think about (e.g., same-day listens, single-song playlists, self-rating), and ran
the full `pytest tests/` suite before finalizing.
```
