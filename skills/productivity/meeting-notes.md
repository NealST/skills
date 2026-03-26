# Meeting Notes

> Structure and clean up raw, unorganized meeting notes into a clear summary.

## Category

`productivity`

## Prompt

```
Clean up and structure the following raw meeting notes.

Meeting context: {{CONTEXT}}
Raw notes:
{{NOTES}}

Output format:
1. **Date & attendees** (if present in notes)
2. **Agenda / topics discussed**
3. **Key decisions made**
4. **Action items** — each with owner and deadline if mentioned
5. **Open questions / parking lot**
```

## Example

**Input:**
```
Context: Weekly engineering sync
Notes:
john said we need to fix the login bug asap sarah will look at it by friday
also discussed new feature roadmap q2 - push notifs and dark mode
dark mode deprioritised for now
push notifs assigned to mike - needs design mockups first from lisa
anyone know status of the infra migration? nobody knows tom to check with devops
```

**Output:**
```
**Date & attendees:** Not specified | John, Sarah, Mike, Lisa, Tom

**Topics discussed:**
- Login bug fix
- Q2 feature roadmap (push notifications, dark mode)
- Infrastructure migration status

**Key decisions:**
- Dark mode deprioritised for Q2
- Push notifications are in scope for Q2, pending design mockups

**Action items:**
| Owner | Action | Deadline |
|-------|--------|----------|
| Sarah | Fix login bug | Friday |
| Lisa  | Create push notification design mockups | — |
| Mike  | Implement push notifications (after mockups) | — |
| Tom   | Check infrastructure migration status with DevOps | — |

**Open questions:**
- What is the current status of the infrastructure migration?
```

## Tips

- Include any context you have (project name, recurring vs one-off meeting) for better structuring.
- Ask for a follow-up email draft to send to attendees as a next step.

## Tags

`meetings`, `notes`, `action-items`
