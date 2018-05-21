Redis keys used by the bot for storing various data:

|key name | description |
| --- | --- |
|example.com__access_token| access token value |
|example.com__next_batch| value of `next_batch` response for the next `/sync`|
|example.com__sync_stats | last N sync stats (delta, start_at, finish_at)|
|example.com__room_join_log | last N joined rooms (joined_at, room_id, invited_by)|
|example.com__was_joined_rooms | list of joined rooms |
|example.com__joined_rooms | list of currently joined rooms |
|example.com__banned_rooms | list of rooms that seems kicked/banned |
|example.com__active_rooms__01-01-1970 | list of active rooms for the date |
|example.com__sc__01-01-1970 | success count for /sync calls for the date |
|example.com__ec__01-01-1970 | errors count for /sync calls for the date |
|example.com__ed__01-01-1970 | error details for /sync calls for the date |
|example.com__e__m.text__!roomid:example.com__01-01-1970 | m.text events ids for given room for the date |
|example.com__e__c.dm__!roomid:example.com__01-01-1970 | unique senders ids for given room for the date |