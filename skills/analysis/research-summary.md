# Research Summary

> Summarize and synthesize information from multiple sources into a coherent overview.

## Category

`analysis`

## Prompt

```
Summarize the following sources on {{TOPIC}}. 

Sources:
{{SOURCES}}

Please provide:
1. **Key findings** — the most important takeaways across all sources (bullet points)
2. **Points of agreement** — where sources align
3. **Points of disagreement or tension** — where sources differ and why
4. **Gaps** — important questions the sources don't answer
5. **TL;DR** — a 2–3 sentence executive summary
```

## Example

**Input:**
```
Topic: Impact of remote work on productivity

Source 1: Stanford study (2015) — 13% productivity increase for call-centre workers
Source 2: Microsoft WTI report (2022) — productivity metrics up but collaboration networks weakened
Source 3: NBER paper (2023) — software engineers 18% less productive fully remote vs in-office
```

**Output:**
```
Key findings:
- Structured, individual-focused roles (call centres) show clear productivity gains
- Knowledge-worker productivity is harder to measure; self-reported metrics diverge from output metrics
- Collaboration and informal knowledge transfer suffer in fully remote setups

Points of agreement: All sources agree remote work affects productivity; personal autonomy and reduced commute time are cited as benefits.

Points of disagreement: Magnitude and direction vary by role type and measurement method.

Gaps: Long-term career development, mentorship of junior employees, and hybrid vs fully remote comparisons are underexplored.

TL;DR: Remote work boosts productivity for focused, independent tasks but may harm
collaborative knowledge work. Effects differ substantially by role, team structure,
and how productivity is measured.
```

## Tips

- Paste full abstracts or excerpts rather than just titles for better synthesis.
- Ask for citations in the output if you need to trace claims back to sources.

## Tags

`research`, `synthesis`, `summarization`
