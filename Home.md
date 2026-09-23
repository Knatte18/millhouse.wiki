# Tasks

# Done

## **#019:** mill-plan: Phase Plan Review's 4b/4c/4d re-validate gate says "7 kwargs", drops done_gate
[mill-plan-done-gate-kwargs-count-drift](proposal-mill-plan-done-gate-kwargs-count-drift.md) [done]

Phase: Plan's self-validate call passes 8 keyword arguments to _plan_validate.run including done_gate, but steps 4b/4c/4d's re-validate prose says "identical 7 keyword arguments" and omits done_gate -- weakening every fix-pass re-validation gate whenever a hub's pipeline.done_gate is set. Fix: align 4b/4c/4d's enumeration with Phase: Plan's eight kwargs.

## **#028:** _config.py / _treeguard.py: silently-ignored config keys and unguarded str-vs-Path args
[shared-helper-script-validation-gaps](proposal-shared-helper-script-validation-gaps.md) [done]

_config.load_config silently ignores pipeline.max_review_rounds/max_discussion_review_rounds (stderr-only warning, wrong key named); _treeguard.check_and_restore has no argument-type guard, raising a raw AttributeError instead of a clear TypeError.
