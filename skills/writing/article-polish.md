# Article Polish

> Improve the clarity, flow, and style of a draft article or document.

## Category

`writing`

## Prompt

```
Please polish the following article. Keep the author's voice and intent intact.
Focus on:
- Clarity: eliminate ambiguous sentences
- Flow: improve transitions between paragraphs
- Conciseness: remove redundant words or phrases
- Style: fix grammar, punctuation, and awkward phrasing

Return the revised text followed by a brief changelog listing the most important edits.

Article:
{{ARTICLE}}
```

## Example

**Input:**
```
Article:
Machine learning is a thing that is used a lot now by many companies. It basically makes 
computers able to learn from data. There are many different types of it. Neural networks 
are one of them which is very popular these days.
```

**Output:**
```
Machine learning has become widely adopted across industries. It enables computers to
learn patterns from data rather than following explicit rules. Among its many forms,
neural networks have emerged as the most prominent approach.

Changelog:
- "is a thing that is used a lot now by many companies" → more precise phrasing
- Added "rather than following explicit rules" to clarify the definition
- Merged the last two sentences and elevated "prominent" for stronger language
```

## Tips

- Paste the article in full — context helps Claude maintain consistent tone.
- Add `Preserve the informal/technical/academic tone` if style consistency is important.
- Ask for a separate "track changes" style diff if you want to review every edit.

## Tags

`editing`, `clarity`, `style`
