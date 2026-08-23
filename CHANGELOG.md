# _____ Change Log

# 2.1.0

- handle ensure flags for rules in createRule(), see README.md
  - MUST_EXIST: error if rule not exists, existing rule is never created or updated
  - NEW: error if rule already exists
  - PRESENT: default for rules, behaves as before
  - ABSENT: rule will be removed, but only if no other item still references it
- refuse to remove a rule which is still attached to other items, as those items would lose their rule and be granted unconditionally, see README.md
- use Yii::createObject() to create rule instances so the DI container can be used for rules

# 2.0.0

- refactored item flags, see README.md
- add default params for items
- add type checks for given params
- removed recursive deletion in safeDown(). These migrations cannot be reverted. 
- deprecate _exists and _force item params

## 1.0.0 under development

- Initial release.
