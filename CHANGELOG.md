# Changelog

All notable changes to PriceOnce are recorded here.
Format follows [Keep a Changelog](https://keepachangelog.com/); versions use
[Semantic Versioning](https://semver.org/).

## [0.1.1] - 2026-12-26

- Security: an unknown currency code from the store file now renders only
  if it is a plain 3-letter ISO-style code; anything else falls back to
  `$` instead of being output raw (stored-XSS hardening)
- Guard: non-string product id returns null instead of a TypeError
- Headers: added `Requires at least: 5.8` and `Requires PHP: 7.4`
- Verified on PHP 8.3 and 8.4 (lint + shortcode harness, `E_ALL`)

## [0.1.0] - 2026-11-23

First public release.

- WordPress plugin: one JSON price store rendered everywhere via `[po_price]`, `[po_peroz]`, `[po_perunit]`, `[po_permonth]`
- Checked-date stamp rendered with every price
- Agent Skill (`skill/SKILL.md`) and `AGENTS.md` included
