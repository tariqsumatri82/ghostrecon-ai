# GhostRecon

[![CI](https://github.com/tariqsumatri82/ghostrecon-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/tariqsumatri82/ghostrecon-ai/actions/workflows/ci.yml)
[![self-osint](https://github.com/tariqsumatri82/ghostrecon-ai/actions/workflows/self-osint.yml/badge.svg)](https://github.com/tariqsumatri82/ghostrecon-ai/actions/workflows/self-osint.yml)
[![Release](https://img.shields.io/github/v/release/tariqsumatri82/ghostrecon-ai?style=flat-square&color=0B7285)](https://github.com/tariqsumatri82/ghostrecon-ai/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)](ghostrecon.py)
[![Zero dependencies](https://img.shields.io/badge/dependencies-zero%20(stdlib)-3FB950?style=flat-square)](ghostrecon.py)

![GhostRecon animated terminal demo showing verified hits for tariqsumatri82 across 185 platforms](assets/demo.svg)

**A local OSINT username checker.** Give it a username; it tells you which public
platforms that username exists on. One command, no install step, Python standard
library only, and no data leaves your machine.

**185 platforms**, each check verified against the live internet — not copied from
a list somewhere. See [Verification](#verification-how-the-185-were-chosen).

> **Status:** `v1.0.0` — tested, CI green, and verified live every week via `self-osint.yml`. Clone it and run it today with zero install step.

---

## What it does

```
username ──► 185 platform checks, run in parallel ──► found / not found / unknown
```

For each platform GhostRecon requests the public profile URL for that username
(for example `https://github.com/<username>`) and reports:

| Status | Meaning |
| --- | --- |
| `FOUND` | The platform serves a real profile page for this username. |
| `not found` | The platform says there is no such profile. |
| `unknown` | The answer was inconclusive — blocked, rate limited, timed out, or the page said something neither way. Reported honestly instead of being guessed as "not found". |

It is a recon aid: a fast, free first pass at username reuse across the internet,
run entirely on your own machine.

## Captured output

Real output, copied verbatim from two runs made on this machine against the
live internet on 2026-10-15, when 122 platforms were bundled (a run today ends
with `185 checked`). Your numbers will differ: `MS` depends on your
network, and the number of hits depends on which accounts actually exist.

First eight rows of a full run over all 122 platforms at the time:

```
$ python3 ghostrecon.py -u tariqsumatri | head -8
== tariqsumatri ==
PLATFORM           CATEGORY   STATUS     MS    URL
----------------------------------------------------------------------------------------------------------------------------------------
GitHub             developer  not found  243   https://github.com/tariqsumatri
Codeberg           developer  not found  831   https://codeberg.org/tariqsumatri
Gitea.com          developer  not found  172   https://gitea.com/tariqsumatri
Bitbucket          developer  not found  348   https://bitbucket.org/tariqsumatri/
Launchpad          developer  not found  716   https://launchpad.net/~tariqsumatri
```

That same run, without the pipe, ends with:

```
122 checked, 2 found, 0 unknown in 4.7s
```

Only the hits (`--only-found`), complete output:

```
$ python3 ghostrecon.py -u tariqsumatri --only-found
== tariqsumatri ==
PLATFORM  CATEGORY  STATUS  MS   URL
---------------------------------------------------------------------------
Flickr    media     FOUND   311  https://www.flickr.com/people/tariqsumatri
X         social    FOUND   785  https://x.com/tariqsumatri
122 checked, 2 found, 0 unknown in 5.0s
```

Both captures come from the commands exactly as shown; nothing is edited and
no timing is rounded. `tools/verify_platforms.py` re-checks every platform
check in the list against the live internet, so you can re-derive it yourself.

## Install

There is nothing to install. Clone and run:

```bash
git clone https://github.com/tariqsumatri82/ghostrecon-ai.git
cd ghostrecon-ai
python3 ghostrecon.py -u alice
```

Requirements: **Python 3.9 or newer**. Standard library only — no `pip install`,
no virtual environment, no `requirements.txt`. There is deliberately no
dependency to break.

## Usage

```
python3 ghostrecon.py [-u NAME]... [-f FILE] [-o table|json] [--only-found]
                      [--timeout SECONDS] [-t N] [--rate-limit SECONDS]
                      [--category NAME] [--platform NAME]
                      [--list-platforms] [--verbose] [--quiet] [-V] [-h]
```

| Flag | What it does |
| --- | --- |
| `-u, --username NAME` | Username to check. Repeat for several: `-u alice -u bob`. |
| `-f, --file PATH` | Read usernames from a file, one per line (`#` starts a comment). |
| `-o, --output table\|json` | Human table (default) or machine-readable JSON. |
| `--only-found` | Print only the platforms where the username was found. |
| `--timeout SECONDS` | Per-request timeout (default 10). |
| `-t, --threads N` | Concurrent workers (default 10). |
| `--rate-limit SECONDS` | Minimum gap between requests to the same host (default 0.5). |
| `--category NAME` | Only check one category — repeatable (`developer`, `social`, `media`, `design`, `writing`, `gaming`, `commerce`, `security`, `misc`). |
| `--platform NAME` | Only check this platform, case-insensitive — repeatable. |
| `--list-platforms` | Print every bundled platform, its category and URL pattern. |
| `--verbose` | Log each check to stderr as it finishes. |
| `--quiet` | Suppress the summary line. |
| `-V, --version` | Print the version and exit. |
| `-h, --help` | Show help. |

### Examples

```bash
# One username, table output
python3 ghostrecon.py -u alice

# Just the hits, as JSON, for piping into something else
python3 ghostrecon.py -u alice --only-found -o json > hits.json

# A whole list of usernames from a file
python3 ghostrecon.py -f usernames.txt --only-found

# Only the security and developer platforms, faster and more aggressive
python3 ghostrecon.py -u alice --category security --category developer -t 20 --timeout 5

# A single platform, watching every request
python3 ghostrecon.py -u alice --platform github --verbose

# What is actually bundled?
python3 ghostrecon.py --list-platforms
```

JSON output is one object per username with `checked`, `found`, `not_found`,
`unknown`, `elapsed_ms` and a `results` array — each entry carries `platform`,
`category`, `url`, `status`, `http_code`, `elapsed_ms` and a `detail` string
explaining the verdict.

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | The run produced at least one conclusive answer (found or not found). |
| `1` | Every check was inconclusive — no network, or everything blocked. |
| `2` | Bad usage: no username given, bad flag, unreadable `--file`. |

## Verification: how the 185 were chosen

A platform list is only worth anything if the checks actually work, so none of
the 433 candidates were assumed to work. `tools/verify_platforms.py` tests each
one against the live internet, twice over:

1. **It must discriminate.** Two improbable usernames (`zzq7x9v2klm4p8t`,
   `ghostreconprobe9917xq`) must both come back `not_found`. A check that answers
   "found" for a random string is measuring nothing.
2. **It must find a real profile.** At least one well-known username must come
   back `found`. A check that answers `not_found` for everybody is equally
   useless.

Of 433 candidates tested, **185 passed both halves** and ship. The first 122
were verified in October 2026 (309 candidates, two passes); the other 63 came
from a December 2026 extension that screened 124 new candidates in one pass
against the same two halves. The 248 rejects are recorded by name, with the
reason for each, in `tools/verification_report.txt`: 225 answered "found" or
nothing at all to an improbable probe (wildcards, soft 404s, login walls and
bot filters), and 23 answered nothing useful for any known-good username, so
their positive path is unproven. A shorter, proven list beats a long list of
guesses — the count above is what survived, not what was hoped for.

The positive half needs a known-good username that actually exists on the
platform, and niche sites rarely host a GitHub-famous account, so the pool of
known usernames was widened for the extension (from the original six to
thirty-four, in `tools/verify_platforms.py`). The bar did not move: both halves
still have to pass, and the positive half still needs a real, live profile to
come back `found`.

Familiar names were dropped on that same evidence, because a famous site is not
a working check. **PyPI** returned `200` for both improbable probe usernames, so
its check answers "found" for anything and measures nothing. **npm**, **CodePen**
and **LeetCode** answered `403` to the probes instead of a clean not-found, so
nothing shows they can tell a real profile from a blocked request. All four are
named in the rejection list below, next to the reason.

The evidence from the pass that produced this list is committed:
`tools/verification_report.txt` is the readable version with every rejection
named, and `tools/verification.json` is the machine-readable one the generator
consumes. Re-run the whole pass yourself:

```bash
python3 tools/verify_platforms.py --json verification.json
python3 tools/build_platforms.py --report tools/verification.json
```

`--report` ships only the candidates that passed both halves, so regenerating
from the committed `tools/verification.json` reproduces `ghostrecon/platforms.py`
exactly — the shipped list is the proven list, not a hand-picked one.

## Adding a platform (a one-line change)

Platforms live in `ghostrecon/platforms.py`. Add an entry:

```python
{"name": "NewSite", "category": "social", "url": "https://newsite.example/{username}"},
```

If the site answers HTTP 200 even when the profile does not exist, it needs a
marker instead of a status code:

```python
{"name": "NewSite", "category": "social", "url": "https://newsite.example/{username}",
 "check": "marker", "missing_markers": ["this profile does not exist"]},
```

Then add it to `ghostrecon/candidates.py`, prove it with
`tools/verify_platforms.py`, regenerate with `tools/build_platforms.py --report`,
and run the tests. `CONTRIBUTING.md` has the full procedure.

## Tests

```bash
python3 -m unittest discover -s tests -v
```

No network access is used or required: the transport layer is stubbed, so the
suite tests the verdict logic, the CLI, the JSON payload and the platform data
instead of the internet. CI runs the same suite on Python 3.9 and 3.12 (see
`.github/workflows/ci.yml`).

## What this is not

- **Not proof of anything.** A match means a username exists on a platform. It is
  not evidence that the same person owns those accounts. Usernames are reused,
  squatted and impersonated constantly. Treat a hit as a lead to investigate, not
  a finding to report.
- **Not an AI.** Despite the repository's original description, this is a
  deterministic HTTP checker. There is no model, no inference, no scoring.
  When something is unclear it says `unknown`.
- **Not a scraper of private data.** It reads public profile pages and reports
  existence. It does not collect profile contents, followers, email addresses,
  phone numbers or anything behind a login.
- **Not exhaustive, and it does not pretend to be.** 185 platforms, verified. The
  number in this README is the number in `platforms.py`; a test fails if they
  disagree.
- **Not stealthy.** Requests carry an honest User-Agent naming the tool. Do not
  expect to hide.
- **False negatives are possible.** Plenty of platforms block datacenter IPs,
  rate limit, or render profiles client-side. Those show up as `unknown`, which
  is why `unknown` is a first-class status rather than being folded into
  `not found`.

## Legal and ethical use

GhostRecon checks whether a username exists on public platforms. Use it only for
that, and only where you have a lawful reason to:

- **Do not** use it to harass, stalk, dox, threaten or profile a person without
  a lawful basis. That is not what it is for.
- **Do not** use it against systems you are not authorised to test. A profile
  page is public; that does not make aggressive automated traffic on someone
  else's infrastructure acceptable.
- **Respect rate limits** — keep the defaults, and raise `--rate-limit` rather
  than lowering it when a host pushes back.
- **Follow the terms of service** of any platform you query, and the law where
  you are: for professional use in the UK and EU, handling personal data brings
  UK GDPR / GDPR duties with it, including a lawful basis and data minimisation.
- The author accepts no liability for misuse. You are responsible for how you
  use this tool.

Legitimate uses this was built for: checking your own username exposure before
someone else does, brand and impersonation checks, authorised security
assessments, and OSINT training on your own accounts.

## Roadmap

- Wider verified platform coverage — every addition must pass the same two-part
  verification, so the count grows honestly or not at all.
- Optional per-platform notes in output (for example "username reserved but
  inactive") where a platform exposes that distinction.
- `--jsonl` streaming output for very large username lists.
- A machine-readable CSV export.
- Packaging (`pipx` / a single-file release) once there is a tagged release —
  deliberately not before, because zero-install is the point.

Not planned: any feature that bypasses a login, a paywall, a CAPTCHA or a rate
limit.

## Licence

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Tariq Sumatri.
