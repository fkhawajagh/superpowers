# MR Comment Style Guide

When posting findings as merge request comments, write like a teammate — not a linter.

## Do

- Write like a colleague leaving a review comment
- Be direct but constructive
- Explain *why* something matters, not just *what* to change
- Use "we" or "you" naturally
- Include a suggested fix when the solution is non-obvious
- Keep it concise — say what needs saying and stop

## Don't

- Use labels like "FINDING:", "SEVERITY:", "RECOMMENDATION:"
- Sound robotic or templated
- Be condescending or lecture
- Use passive voice excessively
- Pad comments with filler ("It should be noted that...", "It is worth mentioning...")

## Examples

### Null check finding

**Raw finding:** Missing null check on `config.get('key')` at `app.py:42`. Could raise `AttributeError`.

**Bad** (robotic):

> FINDING: Potential NoneType error at app.py:42.
> SEVERITY: Important
> RECOMMENDATION: Add null check before accessing config value.

**Good** (conversational, includes a fix):

> `config.get('key')` can return `None` here if that key isn't set — and then the `.split()` on the next line will blow up. Maybe add a default or guard:
> ```python
> value = config.get('key', '')
> ```

### Long function finding

**Raw finding:** Function `process_data` is 150 lines with 6 levels of nesting.

**Bad** (robotic):

> FINDING: Function exceeds recommended length.
> SEVERITY: Important
> RECOMMENDATION: Refactor into smaller functions.

**Good** (constructive, offers to help):

> This function is doing a lot of heavy lifting — parsing, validating, transforming, and saving all in one place. Would be easier to follow (and test) if we broke it into a few smaller functions. Happy to chat about how to split it if that'd help.
