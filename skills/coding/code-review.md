# Code Review

> Perform a thorough, actionable code review of a given code snippet or PR diff.

## Category

`coding`

## Prompt

```
Please review the following {{LANGUAGE}} code. For each issue you find, include:
1. The location (function/line reference)
2. The severity: Bug / Performance / Maintainability / Style
3. A clear explanation of the problem
4. A concrete suggestion or corrected snippet

After the per-issue list, provide an overall summary with your top 3 recommendations.

Code:
{{CODE}}
```

## Example

**Input:**
```
Language: Python
Code:
def get_user(id):
    users = db.query("SELECT * FROM users WHERE id=" + id)
    return users[0]
```

**Output:**
```
Issue 1 – get_user, line 2
Severity: Bug (SQL Injection)
The string concatenation builds a raw SQL query using user-supplied input, which
allows SQL injection attacks.
Fix: Use parameterised queries:
    users = db.query("SELECT * FROM users WHERE id = %s", (id,))

Issue 2 – get_user, line 3
Severity: Bug (Index error)
`users[0]` raises IndexError when no user matches the given id.
Fix: Return None or raise a descriptive exception:
    return users[0] if users else None

Overall: Fix SQL injection first (critical security risk), then add the bounds
check, then consider adding a type hint for the id parameter.
```

## Tips

- Paste the raw diff (`git diff`) when reviewing a PR to get line-level comments.
- Specify the language so Claude can apply language-specific idioms.
- Add `Focus only on security issues` to the prompt when doing a security pass.

## Tags

`code-review`, `security`, `best-practices`
