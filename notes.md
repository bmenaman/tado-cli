# Tado CLI Notes

## Goal

Build a real CLI for Tado that is safe and agent-friendly.

The initial priority should be read-only operations:

- authenticate
- discover home ID
- list devices/zones
- read zone state
- summarize current temperatures / targets / heating state

Do not start with write operations.

## First Check: Existing CLI Tools

Before building anything substantial, check whether an existing tool already covers enough of the problem.

Known candidates:

- `libtado`
  - PyPI package: `libtado`
  - current PyPI default version seen during review: `4.1.2`
  - docs: `https://libtado.readthedocs.io/`
  - repo: `https://github.com/germainlefebvre4/libtado`
  - has a built-in CLI flow via `python3 -m libtado ...`
  - likely the fastest baseline for auth and read-only discovery
  - important caveat: GPL-3.0

- `gohome-cli`
  - repo: `https://github.com/joshp123/gohome`
  - has a Tado plugin and agent-facing docs
  - examples in repo README include:
    - `gohome-cli tado zones`
    - `gohome-cli tado set living-room 20`
  - stronger architecture than the OpenClaw skill, but much heavier than a standalone CLI

- Home Assistant Tado integrations
  - useful as API/reference material
  - not a good direct CLI answer

Questions to answer first:

1. Can `libtado` already do read-only discovery and status well enough?
2. If yes, should `tado-cli` be a thin wrapper around `libtado`?
3. If not, what gaps justify a new standalone CLI?

## What Was Reviewed

### Community OpenClaw Skill

There is a ClawHub/OpenClaw skill:

- registry slug: `tado-skill`

The installed artifact on the mini was:

- `/Users/rogerday/.openclaw/skills/tado-skill/SKILL.md`

Important finding:

- the actual installed artifact is instruction-only
- there is no packaged executable, script, or module
- this means the current skill is documentation, not a real tool surface

### Security / Registry Signals

From `openclaw skills verify tado-skill` on the mini:

- decision: `pass`
- version: `1.0.5`
- publisher: `davek-dev`
- security status: `clean`
- static scan: `clean`
- VirusTotal engines: no detections reported
- SkillSpector: low severity / safe

But there is a material trust weakness:

- provenance source: `unavailable`
- no server-resolved GitHub import provenance was stored for this version

So:

- it did not look malicious
- but it is not strong enough from a provenance perspective

### Mismatch Between Directory Content and Installed Artifact

An older/public directory page for a Tado skill described a richer package with examples like:

- `./scripts/tado.py zones`
- `./scripts/tado.py status`

That does not match the actual installed `tado-skill` artifact, which only contained `SKILL.md`.

Conclusion:

- the public directory content is stale, mirrored, or from a different package lineage
- do not trust those script references unless verified from a real source tree

## Tado Auth / API Notes

The skill and live testing used Tado OAuth2 device flow.

Relevant endpoints:

- device authorize:
  - `https://login.tado.com/oauth2/device_authorize`
- token:
  - `https://login.tado.com/oauth2/token`
- account:
  - `https://my.tado.com/api/v2/me`
- zones:
  - `https://my.tado.com/api/v2/homes/$TADO_HOME_ID/zones`
- zone state:
  - `https://my.tado.com/api/v2/homes/$TADO_HOME_ID/zones/$ZONE_ID/state`
- energy usage:
  - `https://my.tado.com/api/v2/homes/$TADO_HOME_ID/energyUsage`

Write endpoints exist, but should not be used in the first milestone:

- overlay PUT
- overlay DELETE

## Read-Only Live Test Findings

A temporary device-flow auth was completed successfully during review.

Verified:

- device auth flow worked
- token exchange worked
- `/api/v2/me` worked
- `/homes/{id}/zones` worked

The first naive zone-state summarizer failed on real household data with:

- `AttributeError: 'NoneType' object has no attribute 'get'`

Interpretation:

- at least one zone/state payload did not match the happy-path shape
- likely causes:
  - missing `setting`
  - missing nested temperature fields
  - hot-water zone shape differences
  - inactive / unavailable / special zone state

This is a real requirement for the CLI:

- the parser must be defensive across zone types

## What A Solid CLI Needs

### 1. Read-Only First

Suggested first commands:

- `tado-cli auth device`
- `tado-cli me`
- `tado-cli homes`
- `tado-cli zones`
- `tado-cli status`
- `tado-cli status --zone <id|name>`
- `tado-cli energy`

### 2. Structured Output

Every read command should support JSON:

- `--json`

Expected normalized fields per zone:

- zone id
- zone name
- zone type
- current temperature
- humidity
- target temperature
- heating percentage
- overlay/manual/schedule state
- availability / errors

### 3. Robust Auth Handling

Do not require users or agents to hand-roll env vars for access tokens.

Need:

- device-flow bootstrap command
- secure token storage
- refresh handling
- expiry detection
- re-auth flow
- revoke/cleanup instructions

### 4. Safe Packaging

Avoid:

- `pip3 install ... --break-system-packages`

Prefer:

- packaged Python project
- dedicated venv
- or `uv`-managed install

### 5. Tests With Realistic Fixtures

Must include fixtures for:

- normal heating zone
- hot water zone
- missing target temperature
- no active overlay
- auth failure
- expired token

## Recommended Implementation Direction

Best default starting point:

1. prototype with `libtado`
2. validate whether it already handles device auth and zone reading cleanly
3. wrap it with a smaller, safer CLI if the output/UX is the main issue
4. only replace it with direct API calls if `libtado` is insufficient

Reason:

- the Tado auth flow is already annoying enough
- direct API work increases maintenance burden immediately
- the first problem to solve is reliability and normalization, not API novelty

## Specific Risks To Guard Against

- token leakage
- accidentally writing thermostat state during discovery
- assuming all zones are heating zones
- treating missing target temperature as an error instead of valid state
- hard-coding one home / one zone shape
- relying on stale skill docs instead of shipped code

## Suggested First Tasks

1. Evaluate `libtado` CLI and library behavior against a real household.
2. Capture representative JSON fixtures for:
   - one heating zone
   - one non-heating or special zone
   - one edge-case state
3. Build a read-only `zones` command.
4. Build a read-only `status` command with normalized JSON output.
5. Add tests for parser robustness.
6. Only after that, consider any write command.

## Environment Notes

Mini host used during investigation:

- `rogerday@192.168.11.126`

OpenClaw on mini:

- `OpenClaw 2026.6.6`

Skill install verification on mini showed:

- `tado` became visible to the model after install
- but the installed package content was still just `SKILL.md`

## Do Not Assume

- do not assume the OpenClaw skill is executable
- do not assume the directory mirror is current
- do not assume one zone payload shape
- do not assume write flows are safe enough to expose early
