# Tech Blog Post

> Write an engaging technical blog post from a topic or outline.

## Category

`writing`

## Prompt

```
Write a technical blog post on the following topic for {{AUDIENCE}}.

Topic: {{TOPIC}}
Outline / key points (optional): {{OUTLINE}}
Desired length: {{LENGTH}}
Tone: {{TONE}}

Structure the post with:
- A hook opening that explains why the reader should care
- Clear section headings
- Code examples or diagrams described in words where helpful
- A concise conclusion with a call to action
```

## Example

**Input:**
```
Audience: Intermediate JavaScript developers
Topic: Why you should use WeakMap for private class data
Outline: memory leak problem, WeakMap basics, practical example, comparison with # syntax
Length: ~600 words
Tone: Conversational and practical
```

**Output:**
```
## Stop Leaking Memory: Use WeakMap for Private Class Data

You've probably stored "private" data on class instances using a plain Map or
a closing-over variable — it works, but it quietly leaks memory. Here's a
better way...

[... full post continues ...]

### Conclusion
WeakMap is a small but powerful tool for associating private data with objects
without preventing garbage collection. Try swapping out your next Map-based
privacy pattern and see if it simplifies your cleanup logic.
```

## Tips

- Provide a rough outline to keep the post focused.
- Specify the audience's skill level so Claude pitches the depth correctly.
- Ask for a Twitter/X thread version as a follow-up prompt.

## Tags

`blogging`, `technical-writing`, `content`
