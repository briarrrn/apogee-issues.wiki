# Reporting a bug

## Where to post

- **From the app** (build 236+): More → **Feedback & Bug Reports** opens this repo in
  Safari — file the bug in [Issues](https://github.com/briarrrn/apogee-issues/issues/new)
  from there.
- **Reproducible bug** (you can make it happen again): open an
  [issue](https://github.com/briarrrn/apogee-issues/issues/new).
- **Not sure it's a bug** / need help figuring it out: start a
  [Q&A discussion](https://github.com/briarrrn/apogee-issues/discussions/categories/q-a).
  I'll convert it to an issue if it turns out to be one.

## What to include

| Item | Example |
|---|---|
| Device & iOS version | iPhone 17 Pro, iOS 27.0 |
| Server setup | BookOrbit 2.0.1 on a NAS, reached via Tailscale, no reverse proxy |
| Media type | Audiobook / ebook (EPUB, PDF…) / comic (CBZ…) |
| Steps to reproduce | 1. Open X 2. Tap Y 3. … |
| Expected vs actual | "Expected the reader to resume at 42%, it opened at 1%" |
| Evidence | Screenshot or screen recording |

The single most valuable thing is **repro steps** — a bug we can reproduce is a bug we can fix.

## What happens next

Actionable reports are triaged into the (private) development repo. When a fix ships to
TestFlight, it's **crossposted back here** so you can verify it on your device. Watching this
repo (👁 Watch → All Activity) gets you notified when your bug's fix lands.
