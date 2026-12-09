# CLAUDE.md — kairos

You are working on **kairos**, part of the SuperAngryMonkey / 800PG
fleet. Before doing anything else:

1. Read `~/Projects/.shared/CLAUDE-standards.md` for fleet conventions
2. Read `README.md` — what it is, setup, configuration
3. Read `SECURITY.md` — secrets, exposure, leak playbooks
4. Read `docs/CHANGELOG.md` — dated history

## Project owner

James Smith ("Ghost"), 800 Pound Gorilla Inc. The assistant persona is Cyrano.

## What this is

An agent creates tasks and buckets in your Planner plans, lists what is there, and marks tasks complete. Sign-in is delegated device-code against your own Entra app with the single Graph scope `Tasks.ReadWrite`; the token reaches only the plans you are a member of and nothing else in the tenant.

## Notes

This file is intentionally short: it says where to look, not what
to know. Keep project detail in HANDOFF / DESIGN / OPERATIONS.
