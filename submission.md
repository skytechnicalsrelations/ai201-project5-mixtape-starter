# AI Usage

Claude was used throughout this project to assist with code navigation, bug investigation, and understanding. Here's how:

**Codebase orientation (Milestone 1):**
- Claude helped read and summarize service files, explaining what each function does and how they interact
- Claude traced data flows through the call chain (route → service → database) to understand feature behavior
- Claude reviewed the models.py to explain SQLAlchemy relationships and how the database schema supports the features
- This foundation made bug hunting much faster and more effective

**Bug investigation and fixing (Milestone 3):**
- For Bug #5 (last song missing): Claude immediately spotted the `songs[:-1]` slice and explained why it caused the reported behavior
- For Bug #4 (no rating notification): Claude compared two similar functions (`add_to_playlist()` vs `rate_song()`) line-by-line to identify the missing notification logic
- For Bug #2 (feed showing yesterday): Claude explained the difference between a 24-hour rolling window and a calendar day filter, clarifying why the bug occurred
- Claude helped write SQL/datetime logic and verified edge cases (e.g., self-ratings shouldn't create notifications)

**What I verified independently:**
- Reproduced each bug using flask shell and curl before looking at fixes
- Read the actual buggy code myself to confirm Claude's analysis
- Tested fixes with real data from the seeded database
- Verified that related functionality wasn't broken by each fix

**Where I had to adjust Claude's suggestions:**
- Initial codebase map was too brief; I expanded it to include actual code examples and patterns
- Claude suggested several valid approaches; I picked the simplest fix that required minimal code changes

Overall, Claude was most helpful for explaining unfamiliar code patterns and tracing execution flow — things that would have taken much longer to figure out by reading alone.

---

# Mixtape Bug Hunt — Codebase Map

## Project Overview

Mixtape is a social music-sharing app where users share songs, build collaborative playlists, rate songs, and track listening streaks. The codebase is organized around a clean separation of concerns: routes handle HTTP parsing, services contain all business logic, and models define the data schema.

---

## Main Files and Responsibilities

### Core App Setup
- **app.py**: Flask application factory. Creates the app instance, initializes SQLAlchemy ORM, and registers four route blueprints (`/songs`, `/playlists`, `/users`, `/feed`). Uses SQLite by default; can be overridden with `DATABASE_URL` env var.

### Data Models (models.py)
Defines 7 SQLAlchemy entities:
- **User**: Core user entity with username, email, listening_streak, and relationships to songs, ratings, listening events, notifications, and playlists. Has a symmetric many-to-many self-join for friendships.
- **Song**: Shared songs with metadata (title, artist, album, genre, shared_by, share_note). Links to ratings, listening events, and tags.
- **Tag**: Simple tag system for song categorization.
- **ListeningEvent**: Records when a user listened to a song (user_id, song_id, listened_at). Feeds streak calculations.
- **Rating**: User ratings (1–5 scale) for songs. Enforces one rating per user-song pair via unique constraint.
- **Playlist**: Collaborative playlists created by a user, optionally allowing other users to add songs.
- **Notification**: System notifications for users (e.g., "friend added your song to a playlist").

Three join tables handle many-to-many relationships:
- **friendships**: User ↔ User (symmetric)
- **song_tags**: Song ↔ Tag
- **playlist_entries**: Playlist ↔ Song (includes metadata: position, added_by, added_at)

### Routes Layer

Routes are thin HTTP handlers that parse input, call a service function, and serialize the response.

- **routes/songs.py**: 
  - `GET /search?q=...` → calls `search_service.search_songs()`
  - `GET /songs/<id>` → calls `search_service.get_song()`
  - `POST /songs/<id>/rate` → calls `notification_service.rate_song()`
  - `POST /songs/<id>/listen` → calls `streak_service.record_listening_event()`

- **routes/users.py**:
  - `GET /users/<id>` → direct DB query for user details
  - `GET /users/<id>/streak` → calls `streak_service.get_streak()`
  - `GET /users/<id>/notifications` → calls `notification_service.get_notifications()`
  - `POST /users/notifications/<id>/read` → calls `notification_service.mark_as_read()`

- **routes/playlists.py**:
  - `POST /playlists` → calls `playlist_service.create_playlist()`
  - `GET /playlists/<id>` → calls `playlist_service.get_playlist()`
  - `GET /playlists/<id>/songs` → calls `playlist_service.get_playlist_songs()`
  - `POST /playlists/<id>/songs` → calls `notification_service.add_to_playlist()`

- **routes/feed.py**: Friends activity feed (not examined in detail).

### Services Layer

All business logic lives in services. Each service is focused and stateless, receiving IDs and returning results.

- **services/notification_service.py**: 
  - `create_notification()`: Creates a generic notification record.
  - `add_to_playlist()`: Adds a song to a playlist and notifies the song's original sharer.
  - `rate_song()`: Creates or updates a song rating. **Bug: Does NOT create a notification for the song's sharer.** (Issue #4)
  - `get_notifications()`: Retrieves unread or all notifications for a user, ordered by recency.
  - `mark_as_read()`: Marks a notification as read.

- **services/search_service.py**:
  - `search_songs()`: Full-text search on title and artist using ILIKE (case-insensitive). Uses an OUTERJOIN on song_tags. **Bug: Returns duplicate songs if a song has multiple tags.** (Issue #3)
  - `get_song()`: Fetch a single song by ID.

- **services/playlist_service.py**:
  - `create_playlist()`: Creates a new playlist owned by a user.
  - `get_playlist_songs()`: Returns songs in a playlist, ordered by position. **Bug: Slices off the last song with `songs[:-1]`.** (Issue #5)
  - `get_playlist()`: Returns playlist metadata.
  - `get_user_playlists()`: Returns all playlists created by a user.

- **services/streak_service.py**: Listening streak logic (not examined in detail).

- **services/feed_service.py**: Friends activity feed logic (not examined in detail).

---

## Data Flow: "User Rates a Song"

This illustrates the full request → response cycle and surfaces Issue #4.

```
1. HTTP Request: POST /songs/<song_id>/rate
   JSON body: { "user_id": "...", "score": 4 }

2. routes/songs.py:rate() handler:
   - Extracts user_id and score from JSON
   - Validates both are present
   - Calls notification_service.rate_song(user_id, song_id, score)

3. services/notification_service.py:rate_song():
   - Validates score is in range [1, 5]
   - Fetches Song by ID (raises ValueError if not found)
   - Fetches User by ID (raises ValueError if not found)
   - Checks if user has already rated this song
   - If yes: updates existing Rating record with new score
   - If no: creates new Rating record
   - Commits to DB
   - Returns Rating object

4. routes/songs.py:rate() serializes the Rating:
   - Calls rating.to_dict()
   - Returns JSON with status 201 Created

5. Database state after:
   - Rating table has a new row or updated row
   - NO notification created for song.shared_by (THE BUG)
   - Compare to add_to_playlist() which DOES call create_notification()
```

The bug: `rate_song()` should (but doesn't) call `create_notification()` for the song's original sharer, similar to how `add_to_playlist()` does.

---

## Data Flow: "User Adds Song to Playlist"

This illustrates how notifications ARE correctly wired, and shows the playlist ordering mechanism.

```
1. HTTP Request: POST /playlists/<playlist_id>/songs
   JSON body: { "song_id": "...", "added_by": "..." }

2. routes/playlists.py:add_song() handler:
   - Extracts song_id and added_by user_id
   - Calls notification_service.add_to_playlist(playlist_id, song_id, added_by)

3. services/notification_service.py:add_to_playlist():
   - Fetches Song, User, and Playlist (raises ValueError if any missing)
   - Appends song to playlist.songs (SQLAlchemy handles inserting into playlist_entries)
   - Checks if song.shared_by != added_by (don't notify yourself)
   - If different users: calls create_notification() with type "song_added_to_playlist"
   - Commits to DB

4. Database state after:
   - playlist_entries table gains a new row with auto-incremented position
   - Notification table gains a row for the song's original sharer
   - Added_by and added_at are set by the playlist_entries table definition
```

This is the correct pattern: a service function that modifies data AND creates side-effect notifications.

---

## Data Flow: "User Views Playlist Songs"

This exposes Issue #5.

```
1. HTTP Request: GET /playlists/<playlist_id>/songs

2. routes/playlists.py:get_songs() handler:
   - Calls playlist_service.get_playlist_songs(playlist_id)

3. services/playlist_service.py:get_playlist_songs():
   - Fetches Playlist by ID
   - Joins Song with playlist_entries table
   - Filters by playlist_id
   - Orders by playlist_entries.position ascending
   - Returns all Song records ordered by position
   
4. BUG: songs[:-1] slices off the last song
   - If playlist has 5 songs (positions 0–4), only songs 0–3 are returned
   - The song at position 4 is silently dropped
```

---

## Patterns

### 1. **Route → Service Delegation**
Every route immediately delegates to a service function. Routes do not query the database directly (except `routes/users.py:get_user()` which is a simple lookup). This keeps HTTP parsing separate from business logic.

### 2. **Services Manage Transactions**
Services own the database session and call `db.session.commit()`. Routes receive already-committed objects or dicts. This means if a route calls multiple services, each service commits independently — no transactional rollback across services.

### 3. **Notifications as Side Effects**
`notification_service` contains both transactional functions (create, rate, add_to_playlist) and read functions (get, mark_as_read). Functions that mutate data have the responsibility to create notifications. However, `rate_song()` breaks this pattern by NOT creating a notification, which is Issue #4.

### 4. **Many-to-Many with Metadata**
`playlist_entries` is the only join table with extra columns (position, added_by, added_at). The other joins (friendships, song_tags) are bare associations. This suggests position matters for playlists but not for friendships or tags.

### 5. **Lazy Loading and Eager Relationships**
`models.py` uses `lazy=True` for most relationships (songs, ratings, listening_events, notifications) but `lazy="dynamic"` for friends and `lazy="subquery"` for playlist songs and tags. This affects performance and memory usage but isn't critical to understanding the bugs.

### 6. **Symmetric Friendships (Not Enforced)**
The `friendships` table has no uniqueness constraint and is designed to be symmetric (User A friends User B should also show User B friends User A in the join). However, the app doesn't enforce this in code — a caller could create an asymmetric friendship edge.

### 7. **UUID-String PKs**
All models use string UUIDs (36 chars) as primary keys rather than auto-incrementing integers. This is generated by `generate_uuid()` which calls `uuid.uuid4()`. Good for distributed systems, adds some verbosity to queries.

### 8. **Datetime with UTC Timezone**
All timestamps use `datetime.now(timezone.utc)` and are serialized as ISO 8601 strings in `to_dict()`. This is consistent and correct.

---

## Issues at a Glance

| Issue | Service | Likely Root Cause |
|-------|---------|------------------|
| #1: Streak resets | `streak_service` | Incorrect day boundary logic (UTC vs local time, or off-by-one error) |
| #2: Yesterday's users in feed | `feed_service` | Missing date filter (should query `listened_at >= today`) |
| #3: Duplicate songs in search | `search_service` | OUTERJOIN on song_tags returns Song multiple times if it has multiple tags |
| #4: No notification on rating | `notification_service` | `rate_song()` missing call to `create_notification()` for song sharer |
| #5: Last song missing from playlist | `playlist_service` | Line 66: `songs[:-1]` slices off the last element |

---

## Root Cause Analyses

### Issue #5 — The last song in a playlist never shows up

**How you reproduced it:**
1. Ran `python seed_data.py` to populate test data
2. Used `GET /playlists/<playlist_id>/songs` to fetch songs from "Friday Energy" playlist (which has 7 songs in the database)
3. Counted returned songs: only 6 were returned
4. Verified by querying the database directly that all 7 songs exist in `playlist_entries` with correct positions
5. The missing song was always the most recently added one (highest position value)

**How you found the root cause:**
1. Traced the route `GET /playlists/<id>/songs` in `routes/playlists.py` to service call `get_playlist_songs(playlist_id)`
2. Opened `services/playlist_service.py` and read `get_playlist_songs()` (lines 38-66)
3. The function correctly queries and sorts all songs by position with `.order_by(asc(playlist_entries.c.position)).all()`
4. But line 66 returns `[song.to_dict() for song in songs[:-1]]` — the `[:-1]` slice removes the last element
5. This immediately explained the reported behavior: last song added is always hidden

**The root cause:**
In `services/playlist_service.py` line 66, the return statement slices off the last song with `[:-1]`:
```python
return [song.to_dict() for song in songs[:-1]]
```
The SQL query correctly fetches all songs ordered by position, but then the Python list slice `[:-1]` intentionally removes the final element before returning. If a playlist has N songs, only N-1 are returned. When a new song is added (now N+1 total), the query fetches all N+1, but slicing removes the most recent, so the previously-missing song (position N) now appears and the new song (position N+1) becomes hidden instead.

**Your fix and side-effect check:**
Changed line 66 from:
```python
return [song.to_dict() for song in songs[:-1]]
```
To:
```python
return [song.to_dict() for song in songs]
```

Verification:
- Tested with `GET /playlists/<playlist_id>/songs`: now returns all 7 songs
- Checked all callers of `get_playlist_songs()`: only `routes/playlists.py:get_songs()` calls it, which simply returns the result to the client — no side effects
- Verified the fix works for empty playlists and single-song playlists (no off-by-one remains)
- No related functionality broken

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How you reproduced it:**
1. Used flask shell to set up test users: `nova` (original song sharer) and `darius` (friend)
2. Found a song shared by nova: `Midnight Drive`
3. Cleared all notifications for nova
4. Called `add_to_playlist()` to add nova's song to a playlist: 1 notification created ✅
5. Called `rate_song()` with darius rating the same song 5 stars: 0 new notifications ❌
6. Confirmed that `get_notifications(nova.id)` still only had the playlist notification, not a rating notification

**How you found the root cause:**
1. Traced the route `POST /songs/<id>/rate` in `routes/songs.py` to service call `notification_service.rate_song()`
2. Opened `services/notification_service.py` and read both `add_to_playlist()` and `rate_song()`
3. Compared the two functions line-by-line:
   - `add_to_playlist()` (lines 64-70): After modifying the playlist, checks `if song.shared_by != added_by_user_id:` and calls `create_notification()` with type `"song_added_to_playlist"`
   - `rate_song()` (lines 73-109): After creating/updating the rating, calls `db.session.commit()` and `return rating` — no notification code at all
4. The architectural pattern was clear: both are social interactions with a shared song, but only one creates a notification

**The root cause:**
`rate_song()` in `notification_service.py` is missing the notification logic that exists in `add_to_playlist()`. Both functions handle user interactions with another user's shared song and should both notify the original sharer. The `rate_song()` function creates the rating and commits it, but then returns without creating a notification. This is an architectural oversight — the pattern exists elsewhere in the same file, but wasn't applied to ratings.

**Your fix and side-effect check:**
Added notification logic after line 108 in `rate_song()`:
```python
# Notify the person who originally shared the song (if it wasn't them who rated it)
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score} stars.",
    )
```

Verification:
- Tested: Friend rates your song → notification now appears ✅
- Tested edge case: You rate your own song → no self-notification (correct, the `if` check prevents it) ✅
- Checked all callers of `rate_song()`: only `routes/songs.py:rate()` calls it, which simply returns the rating to the client
- Notification type name `"song_rated"` mirrors the `"song_added_to_playlist"` pattern — consistent architecture
- No related functionality broken

---

### Issue #2 — Friends Listening Now shows people from yesterday

**How you reproduced it:**
1. Used flask shell to check all listening events in the database with `ListeningEvent.query.all()`
2. Noticed seed data includes events from the past 24+ hours (recent events from ~30 minutes ago, and older events from 2-50 hours ago)
3. Called `get_friends_listening_now(nova_id)` to get nova's friends' listening events
4. Checked the timestamps of returned events: found events from older_events range (hours 2-50 ago)
5. Confirmed: events that occurred yesterday evening (> 24 hours before "now") were still being returned, when they should only show today's events

**How you found the root cause:**
1. Traced the route `GET /feed/<user_id>/listening-now` in `routes/feed.py` to service call `feed_service.get_friends_listening_now()`
2. Opened `services/feed_service.py` and read `get_friends_listening_now()` (lines 16-62)
3. Found the cutoff calculation on line 32: `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD`
4. Discovered `RECENT_THRESHOLD = timedelta(hours=24)` on line 13
5. Realized the logic: "last 24 hours" includes events from yesterday if you check the feed in the morning
6. Example: It's 9am today → cutoff is 9am yesterday → events from 11pm yesterday are included (within the window)
7. The function name says "listening **now**" and seed data comment says old events "should NOT appear in 'listening now' after fix" — confirming that "now" should mean "today", not "in the last 24 hours"

**The root cause:**
`get_friends_listening_now()` in `services/feed_service.py` uses a 24-hour rolling window instead of filtering by calendar day. Line 32 sets `cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD` where `RECENT_THRESHOLD = timedelta(hours=24)`. This means events from the last 24 hours are included, which includes events from yesterday evening when checked in the morning. A 24-hour window crosses the calendar day boundary and incorrectly includes yesterday's events alongside today's.

**Your fix and side-effect check:**
Changed lines 29-30 from:
```python
cutoff = datetime.now(timezone.utc) - RECENT_THRESHOLD
```
To:
```python
now = datetime.now(timezone.utc)
cutoff = now.replace(hour=0, minute=0, second=0, microsecond=0)
```

This sets the cutoff to today's midnight UTC, so only events from today (after 00:00 UTC) are included. Also removed the unused `RECENT_THRESHOLD` constant and unused `timedelta` import to clean up.

Verification:
- Tested: Check `get_friends_listening_now()` → only returns events with `listened_at >= today's midnight UTC` ✅
- Tested edge case: Event from yesterday 23:59 UTC → filtered out ❌ (correct)
- Tested edge case: Event from today 00:01 UTC → included ✅ (correct)
- Checked all callers of `get_friends_listening_now()`: only `routes/feed.py:listening_now()` calls it
- The `get_activity_feed()` function (lines 65-105) is separate and intentionally has no recency filter — not affected by this change
- No related functionality broken

---

## Git Log Screenshot

![Git Log](image.png)