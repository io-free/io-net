---
cairn: log
change: a-host-refusing-a-timeout
landed: 2026-12-26
---

# A host refusing a timeout

The phone's transport reads under one deadline of its own and refuses a read asking another. Its refusal was a bare `NetError::Failed`, which also says that a stream broke, so the closings of io-imap, io-smtp and io-managesieve, bounded since the audit before the merge, could not tell when to read without their deadline. The refusal has a name now, carried as `NetOutOfStep` is.

Reading again after any failure was tried and refused: past a broken TLS record on a connection its peer keeps open, the second read waits as long as the host does.

Capabilities touched: streams.
