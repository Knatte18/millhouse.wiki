# Tasks

# Done

## **#028:** _config.py / _treeguard.py: silently-ignored config keys and unguarded str-vs-Path args
[shared-helper-script-validation-gaps](proposal-shared-helper-script-validation-gaps.md) [done]

_config.load_config silently ignores pipeline.max_review_rounds/max_discussion_review_rounds (stderr-only warning, wrong key named); _treeguard.check_and_restore has no argument-type guard, raising a raw AttributeError instead of a clear TypeError.
