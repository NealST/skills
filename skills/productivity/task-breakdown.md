# Task Breakdown

> Decompose a complex task or goal into a clear, actionable list of steps.

## Category

`productivity`

## Prompt

```
Break down the following task into actionable steps.

Task: {{TASK}}
Context / constraints: {{CONTEXT}}

Please provide:
1. **Goal restatement** — confirm understanding of the end goal
2. **Prerequisites** — anything that must be in place before starting
3. **Steps** — numbered, ordered steps with estimated effort (S/M/L) for each
4. **Milestones** — logical checkpoints to verify progress
5. **Risks** — top 2–3 things that could go wrong and how to mitigate them
```

## Example

**Input:**
```
Task: Launch a personal portfolio website
Context: Solo developer, no existing site, familiar with React, target: 2 weeks
```

**Output:**
```
Goal: Deploy a live portfolio site showcasing projects and contact info within 2 weeks.

Prerequisites:
- Domain name purchased
- Hosting/deployment platform chosen (e.g., Vercel, Netlify)

Steps:
1. [S] Define content: list projects, write bio, collect assets (photos, screenshots)
2. [S] Choose and scaffold a Next.js / React template
3. [M] Build core pages: Home, Projects, About, Contact
4. [S] Add project case studies with screenshots and links
5. [S] Set up contact form (Formspree or similar)
6. [M] Responsive design & cross-browser testing
7. [S] SEO basics: page titles, meta descriptions, Open Graph tags
8. [S] Connect domain and deploy

Milestones:
- End of day 3: Content drafted, scaffold running locally
- End of day 8: All pages built and styled
- End of day 12: Testing complete, ready to deploy

Risks:
- Scope creep: keep features to MVP; add extras after launch
- Deployment issues: test deploy to staging environment on day 10
```

## Tips

- Include hard constraints (deadline, budget, tools) to get realistic estimates.
- Ask Claude to estimate total time once the steps are generated.

## Tags

`planning`, `project-management`, `productivity`
