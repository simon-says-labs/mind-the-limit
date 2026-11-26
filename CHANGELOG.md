# Changelog

All notable changes to Mind the Limit. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versioning: [Semantic Versioning](https://semver.org/).

## 1.1.0 - 2026-11-26

- Fixed: the box could stay on the red `?` for hours. The background job ran as `ProcessType` Background, and launchd
  throttles such a job's CPU and disk access, including the `claude -p /usage` it starts. Measured with Claude Code
  2.1.314: 4 s at normal priority, over 400 s under the background policy, so every reading hit the 120 s limit. The job
  now runs as Standard. Run `install` again to rewrite the background job.
- The red `?` now comes with a small picture on the right that tells what went wrong: an hourglass when Claude Code did
  not answer in time, a cross when it ended with an error, an empty bar when it answered without limits.
  `preview --error usage --hint slow|failed|empty` shows them.

## 1.0.1 - 2026-10-08

- A single failed reading no longer shows the red `?`: the last values stay for up to 15 minutes and the next try comes
  after one minute. `claude -p /usage` fails for about 2 % of readings (no answer within the time limit, or no limits in
  the output; counted over two months of the script this project grew out of).

## 1.0.0 - 2026-10-08

First public release. Grew out of a personal script that has shown the limits on a Timebox Evo since August 2026.

- Reads the limits from `claude -p /usage` (structured report first, text as fallback); costs no tokens.
- 16 x 16 panel: session, week and model week as number and bar; red symbols instead of stale numbers.
- Own Bluetooth layer for macOS 26: RFCOMM channel 1, answer check, reconnect by dropping the connection.
- Night window and optional Home Assistant entity that turns the box dark; token in the keychain.
- `install`, `find`, `set`, `connect-ha`, `run`, `preview`, `status`, `uninstall`; texts in five languages.
