# Changelog

## v0.8.9 — 2026-12-25

- Let the sweep see failed runs when GitHub refuses the overall check state (#30)

## v0.8.8 — 2026-11-17

- Show the pull requests a todo card waits for on the board (#27)

## v0.8.7 — 2026-11-17

- Stop a test's stub claude waiting forever when the test dies first (#26)

## v0.8.6 — 2026-11-16

- Open a planning thread from a reply to any project message (#25)
- Bump astral-sh/setup-uv from 10.3.0 to 10.3.3 (#15)

## v0.8.5 — 2026-11-16

- Let a card wait for a pull request to merge (#22)
- Skip a wake report identical to the last one sent for its project (#23)
- Show review comments that name a commit (#24)

## v0.8.4 — 2026-11-05

- No pull requests merged.

## v0.8.3 — 2026-10-19

- Add stop command to end managed agents and remove all cron jobs (#13)

## v0.8.2 — 2026-10-19

- End quota-limited wakes and temporarily fall back from Fable to Opus (#10)
- Add project pause command with controller-owned agent cleanup (#11)

## v0.8.1 — 2026-10-18

- Bump astral-sh/setup-uv from 10.2.0 to 10.3.0 (#4)
- Bump actions/checkout from 4.4.0 to 7.0.1 (#5)
- Add per-project instructions for the orchestrator and the workers (#8)
- Automatically cut patch releases after successful main CI (#9)

## v0.8.0 — 2026-10-17

- Mark finished projects done; one wake per machine; stop and re-arm the timers (#6)

## v0.7.3 — 2026-10-17

- Wait for the watcher's wake-log line in the SIGKILL test (#7)

## v0.7.2 — 2026-10-16

- Pin the CI actions to commit SHAs, add Dependabot and a security policy (#3)

## v0.7.1 — 2026-10-16

- CLAUDE.md: cut a release after every merged pull request (#2)

## v0.7.0 — 2026-10-16

- Make Telegram an optional install step (#1)

## v0.6.0 — first public release

- First public release of autonomouse.
