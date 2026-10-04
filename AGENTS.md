# YT Comments

This is an optional Python plugin for YT Library. Read this file before work.
Use `../YT Library/.venv/Scripts/python.exe` for Python and local unittest/Ruff
checks. The plugin owns its SQLite database, schema migrations and UI assets.
Never open the YT Library database; use the versioned host contract.

Capture only threads in which the authenticated YouTube account participates.
My Activity discovers comment IDs; verify participation with authenticated
YouTube evidence. Keep full thread context, replies collapsed by default, and
one search card per thread containing all that account's comments. Display
profile aliases/names, falling back to channel IDs. Never label authors You.
Reuse known profile thumbnails only. Do not fetch unknown authors' images.
Global search cards require a nonblank matching query and share YTL's sorting
and pagination. Newest/oldest use the participant's latest/earliest comment in
the thread; Most liked uses their largest known like count. Do not add a separate
card sort control. Empty local searches on video detail may still list threads.
Meta → Comments at `/comments` also lists threads for an empty query, searches
only comments, and ignores global filters. Keep its navigation and browse API
behind the generic `browser_collections_v1` host contract.

Backfill only threads discovered in My Activity, then update incrementally and
alongside video metadata. Discovery queues only unchecked newly indexed
participation (including new comments in a known thread), retaining pending
work across interruptions. It must not refresh all old threads on Update.
Existing checked threads refresh through targeted video metadata scans after
the configured minimum age, or explicit Refresh comments. Use host queues,
cookies, proxy, pacing and discovery services. Keep authentication mismatch,
incomplete capture and unavailable threads distinct; failed checks must not
erase useful content. Exact timestamps
are UTC. Retain relative source labels and capture times; derive advancing
relative ages separately from exact My Activity timestamps and identify their
approximation in the tooltip. Preserve YouTube's edited marker in both displays.

Preserve unrelated work, commit coherent verified milestones with substantive
bodies, and push only on request. Keep personal data and configuration out of Git.
