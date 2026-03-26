# Pros & Cons

> Get a balanced, structured evaluation of an idea, tool, or decision.

## Category

`analysis`

## Prompt

```
Evaluate the following option from multiple perspectives.

Option: {{OPTION}}
Context: {{CONTEXT}}

Please provide:
1. **Pros** — concrete benefits with brief explanations
2. **Cons** — concrete drawbacks or risks with brief explanations
3. **Key assumptions** — what must be true for the pros to hold
4. **Verdict** — a one-paragraph synthesis recommending when this option is a good choice and when it isn't
```

## Example

**Input:**
```
Option: Migrate our backend from REST to GraphQL
Context: Mid-size SaaS product, team of 5 backend engineers, existing mobile and web clients
```

**Output:**
```
Pros:
- Flexible queries: clients fetch exactly the data they need, reducing over/under-fetching
- Single endpoint: simplifies API versioning and gateway configuration
- Strong typing via schema: improves tooling, auto-completion, and contract clarity

Cons:
- Learning curve: team must learn GraphQL concepts, resolvers, and tooling
- Caching complexity: HTTP-level caching doesn't apply; requires query-level caching strategy
- Migration cost: existing REST clients need updates; risk of regression during transition

Key assumptions:
- Clients have sufficiently varied data requirements to justify flexible queries
- Team has time for a phased migration without halting feature work

Verdict: GraphQL pays off when clients need highly customised queries and the team
can invest in the migration. For simpler, uniform data access patterns a well-designed
REST API is often easier to cache and debug.
```

## Tips

- Provide context — the right answer depends on your situation.
- Add `Focus on long-term risks` to bias the analysis toward durability.

## Tags

`decision-making`, `evaluation`, `trade-offs`
