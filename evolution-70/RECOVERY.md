# Recovery

- **Leader kill**: follower election + `take_over()` requeues LEASED/RUNNING tasks, re-provisions workers; 10.89 s.
- **Cold restart**: coordinator+node+workers stopped and restarted from durable SQLite; 18 tasks done, 6 leased
  recovered, 14 ready; mission COMPLETED, 40/40 verified, 0 duplicates, evidence VERIFIED, 3.8 s.
- **Worker kill**: 3 workers SIGKILLed during the endurance run; replacements registered; no mission failure.
- **Host reboot**: not demonstrated. Cold process restart is not a host reboot. Gate BLOCKED.

The event-chain head is refreshed from durable storage on append, so a successor coordinator does not fork the chain.
