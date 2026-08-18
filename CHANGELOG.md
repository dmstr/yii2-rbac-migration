# _____ Change Log

# 2.1.0

- handle ensure flags for rules in createRule(), see README.md
  - MUST_EXIST: error if rule not exists, existing rule is never created or updated
  - NEW: error if rule already exists
  - PRESENT: default for rules, behaves as before
  - ABSENT: error, rules are never removed by these migrations

# 2.0.0

- refactored item flags, see README.md
- add default params for items
- add type checks for given params
- removed recursive deletion in safeDown(). These migrations cannot be reverted. 
- deprecate _exists and _force item params

## 1.0.0 under development

- Initial release.
