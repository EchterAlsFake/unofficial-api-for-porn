# 0.3.0 — 2026-12-24

- Convert listing durations to seconds and identify external referral links with `is_playable=False` and `unavailable_reason="External referral"`.
- Requires `eaf-base-api>=5.1.0`.

# 0.2.1 — 2026-11-30

- Follow explicit Next links on empty listing pages.
- Report scenes that redirect to another provider as unavailable through the Porn.com SDK.

# 0.2.0

Release 0.2.0

Update pagination handling, validation, and documentation.

Changes since v0.1.0:

```text
README.md       |  14 +++++
 porn_api/api.py | 162 +++++++++++++++++++++++++-------------------------------
 pyproject.toml  |   4 +-
 3 files changed, 88 insertions(+), 92 deletions(-)
```

