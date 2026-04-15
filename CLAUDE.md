# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A Python tool for valuing land against user-defined criteria, oriented toward agtech use cases (e.g., weighing soil, water, climate, and similar factors to score or price a parcel).

Geography: **Australia**. All data sources, units, currency, and conventions should be Australian (e.g., BOM for weather/climate, ASRIS / Soil and Landscape Grid of Australia for soils, state land/planning portals for zoning and valuations, AUD for pricing, hectares acceptable alongside acres). Do **not** assume US sources like USDA.

Status: **early design phase** — no code has been written yet. Architecture, data model, and factor weights are still being decided with the user.

## Operating principle: always ask before designing

This project is being shaped interactively with the user. Before making non-trivial design decisions (data model shape, scoring formula, factor set, output format, data sources, dependencies, CLI vs. library vs. notebook, etc.), **ask the user first** using the `AskUserQuestion` tool.

When asking:
- Provide 2–4 concrete, viable options per question so the user can choose rather than invent answers from scratch.
- Explain the trade-off for each option in its `description` field.
- Mark a recommended option with `(Recommended)` and put it first when you have a clear preference.
- Use `multiSelect: true` when the choices aren't mutually exclusive (e.g., "which factors matter").
- Prefer a small batch of focused questions over one sprawling question or a long free-text prompt.

Free-text follow-up is fine *after* the user has picked from options, but the opening move on any design decision should be a structured question.

This rule exists because the user has said they're still learning the domain and the stack, and structured options help them make decisions without needing to know every term up front.

## What's been decided so far

- Language: Python
- Domain: agtech land valuation
- Approach: start rule-based (transparent weighted scoring), consider ML later once real data exists
- User's Python experience: **new to Python** — explain syntax and concepts inline, prefer beginner-friendly libraries, keep structure simple
- Output: both a suitability score (0–100) and a dollar estimate
- Data source: external Australian APIs/datasets (BOM climate, ASRIS / Soil and Landscape Grid of Australia, state land & planning portals, valuer general data) — long-term goal
- Factors: user wants "everything" (soil, water, climate, topography/acreage, and likely more such as zoning, comps, market distance)

Note: the combination above is ambitious for a first Python project. A staged plan (manual input + score first, APIs and pricing later) is being discussed with the user before any code is written.

## Commands

_None yet — no build system, tests, or entry points exist. Update this section as soon as `pyproject.toml` (or equivalent) lands, and include how to run a single test, not just the whole suite._
