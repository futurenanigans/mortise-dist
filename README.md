# mortise

Rust code intelligence and safety guardrails for coding agents. This repository holds release archives of the mortise Claude Code plugin; install it from the [toolchest](https://github.com/futurenanigans/toolchest) marketplace:

```
/plugin marketplace add futurenanigans/toolchest
/plugin install mortise@toolchest
```

Alpha builds. Each archive carries a native `mortise` binary per platform under `platforms/`, and `bin/mortise` picks the one for the host, so no separate runtime needs installing. The current release carries linux-x64 only, linked against glibc 2.28, so it loads on any glibc distribution from that version on (Debian 10, Ubuntu 20.04, RHEL 8 and later). Analysis runs rust-analyzer over the repository, so a Rust toolchain (`cargo`) must be on PATH.

Each release lists the SHA-256 of its archive in `SHA256SUMS`; the toolchest entry pins the same hash, and Claude Code refuses an archive that does not match.

A repository opts in with `.mortise/enabled` at its root; the `mortise-enable` skill sets it up.
