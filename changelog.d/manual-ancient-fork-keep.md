Fixed

- **A manual (`--connect` / `addnode`) peer is no longer disconnected for
  an ancient weaker fork.** Header classification dropped any non-`noban`
  session whose connecting headers had less work and an announced height
  more than 288 blocks below our tip. On an isolated custom signet, a
  joiner that dialed the pool with `--connect` dropped the pool's
  inbound session whenever the joiner held more leftover blocks, so the
  two nodes could never sync and reconnected every second. Manual peers
  now keep the session on an ancient weaker fork, matching the existing
  misbehavior exemption for manually connected peers; weaker paths still
  trigger no block-body downloads.
