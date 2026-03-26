# Debug Assistant

> Systematically diagnose a bug and identify its root cause.

## Category

`coding`

## Prompt

```
I have a bug in my {{LANGUAGE}} code. Help me find the root cause using the following information:

**Error message / unexpected behaviour:**
{{ERROR_OR_BEHAVIOUR}}

**Relevant code:**
{{CODE}}

**What I have already tried:**
{{ATTEMPTED_FIXES}}

Please:
1. Identify the most likely root cause.
2. Explain why this causes the observed behaviour.
3. Provide a minimal reproducible example if helpful.
4. Suggest a fix and explain how it resolves the problem.
5. Mention any related issues to watch out for.
```

## Example

**Input:**
```
Language: JavaScript
Error: "TypeError: Cannot read properties of undefined (reading 'map')"
Code:
function renderList(data) {
  return data.items.map(item => `<li>${item.name}</li>`).join('');
}
Already tried: Checked that `data` is not null.
```

**Output:**
```
Root cause: `data` is defined but `data.items` is undefined — the object exists
yet lacks the `items` property at the time renderList is called.

Why it crashes: `.map` is called on `undefined`, which has no such method.

Fix:
function renderList(data) {
  const items = data?.items ?? [];
  return items.map(item => `<li>${item.name}</li>`).join('');
}

Watch out for: Similar undefined-access patterns on other nested properties
(e.g., `data.meta`, `data.pagination`).
```

## Tips

- Include the full stack trace, not just the error message.
- If the bug is intermittent, describe the conditions that trigger it.

## Tags

`debugging`, `root-cause`, `error-handling`
