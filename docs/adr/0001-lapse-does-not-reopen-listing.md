# A lapse never reopens a Listing or records a No-show by itself

When an Exchange lapses (it isn't marked Collected within 48 hours of its pickup time), the Listing becomes **Lapsed**: only the lister can see it, and it waits until the lister taps "It was collected" or "Make it available again" in the single lapse email. If the lister never answers, it becomes Expired at its gone-by date. A lapse also records no No-show; a No-show is recorded only when the other side answers "No-show" to "Did this go OK?". We chose this because a lapse usually means nobody opened the app after a handover that did happen, not that someone failed to turn up. Reopening the Listing automatically would fill browse with items that are already gone, and recording a No-show automatically would blame the wrong person in a small community.

## Considered Options

- **Go back to Available and record a No-show (the original brief):** rejected for the reasons above.
- **Offer the item to the next requester automatically:** rejected, because nobody has agreed a pickup time with that person.

## Consequences

- Listings have six states rather than five: Available, Reserved, Collected, Expired, Hidden and Lapsed.
- Either side of an Exchange can mark Collected, which makes lapses less likely in the first place. If both sides answer "Yes" after a lapse, the Listing becomes Collected.
- A Lapsed Listing counts as unfinished in the "Give away collected %" stat.
