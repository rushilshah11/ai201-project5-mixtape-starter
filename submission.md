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