# Assessment Profiles

> Status: Phase 3 — implemented
> Profiles select a subset of existing rules; they never duplicate rule definitions.

## 1. Concept

An assessment profile scopes an assessment to a chosen set of rules. Profiles
are data (YAML under `rules/profiles/`), loaded at runtime, and applied by the
engine after rule loading and validation. This supports the built-in profiles
and future custom profiles without code changes.

## 2. Schema

```yaml
profile_id: security          # unique identifier (kebab-case)
name: Security                # display name
description: Application-security controls.
version: 1.0.0
select:
  pillars: [application-security]   # include all rules in these pillars
  rule_ids: []                       # or explicit rule IDs
  exclude_rule_ids: []               # subtract these rules
```

**Selection semantics**: a rule is included if its `pillar` is in
`select.pillars` OR its `rule_id` is in `select.rule_ids`, minus any in
`exclude_rule_ids`. At least one of `pillars`/`rule_ids` must be non-empty.

## 3. Built-in profiles

| Profile | Pillars selected | Use |
|---|---|---|
| `full-waf` | all five | Complete assessment (default). |
| `security` | application-security | Security-focused review. |
| `governance` | governance | Org/governance controls. |
| `architecture` | architecture | Architecture & IaC controls. |
| `collaboration` | collaboration | Docs/collaboration controls. |
| `productivity` | productivity | CI/productivity controls. |

## 4. Custom profiles

Drop a new YAML into `rules/profiles/` following the schema. It appears in the
GUI/API profile list automatically. Validation rejects unknown pillars and
unknown `rule_ids` (when a catalog is supplied).

## 5. How it applies

`engine.Config.Profile` is set by the orchestrator; `engine.Run` calls
`profiles.Apply(profile, ruleSet)` after loading + validating the full rule
set. Scoring, correlation, and reporting operate on the filtered set — so a
`security` assessment only scores application-security controls and its
coverage reflects that scope.

## 6. API / GUI

- `GET /api/profiles` → list all profiles.
- `POST /api/assess {profile, targets}` → run with the chosen profile
  (defaults to `full-waf`).
- GUI: profile dropdown on the Repositories page and the local-path form.
