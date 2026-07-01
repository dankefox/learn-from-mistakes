📖 [中文版](README_CN.md)

# Learn from Mistakes

**Teaching your AI coding agent to grow through experience.**

We all learn from mistakes — your AI coding assistant can too.

This tutorial shows you how to build a "reflection hook" system: a lightweight pipeline that captures coding mistakes, distills them into reusable lessons, and gently reminds your AI agent before it makes the same mistake twice.

No hard-coded rules. No rigid guardrails. Just a system that grows with you.

## The Problem

AI coding agents are powerful, but they don't remember yesterday's mistakes. Every session starts fresh. That means:

- The same bug pattern shows up again and again
- Review feedback gets lost after each conversation
- Your agent keeps tripping over the same project-specific gotchas

## The Solution: Five Layers of Reflection

Instead of writing hundreds of static rules, let the system learn organically:

### 1. Evidence Collection
Capture what actually happened — failed tests, reverted edits, review comments. Not chat logs, not full conversations. Just the concrete evidence of "something went wrong here."

### 2. Candidate Extraction  
Use a language model to distill evidence into candidate lessons. These are drafts, not gospel — they go into a holding pool, not into production.

### 3. Quality Gate
Filter out the noise automatically:
- Triggers too vague ("if", "return", "app")
- Placeholder lessons ("add specific fix here")
- Duplicates of existing rules
- Model-name false positives

This layer should be deterministic code, not another model call.

### 4. Human Review
A human (you!) decides which candidates actually matter. Candidates sit in a queue until promoted. Only promoted lessons affect your agent's behavior.

```bash
python hooks/lesson_review.py list
python hooks/lesson_review.py promote <id>
python hooks/lesson_review.py reject <id>
```

### 5. Edit Validation
When your agent edits code, a post-edit hook checks the diff against your curated lessons. Start with warnings, graduate to blocks as confidence grows.

## Getting Started

### Minimum Directory Structure

```text
reflection-hook/
  hooks/
    validate_edit.py          # Check diffs against lessons
    review_to_candidate.py    # Extract candidates from reviews
    lesson_quality.py         # Quality gate filters
    edit_reversal_logger.py   # Optional: track rapid reverts
  data/
    lessons.json              # Curated rules (human-approved)
    lesson_candidates.json    # Candidate pool (pending review)
  tests/
    test_validate_edit.py
    test_lesson_quality.py
```

### Data Format

**Curated lessons** (the real rules):
```json
{
  "lessons": [
    {
      "scope": "*.py",
      "triggers": ["unsafe_pattern("],
      "lesson": "Use safe_pattern() instead — unsafe_pattern() skips input validation.",
      "weight": 3,
      "source": "human_review",
      "created": "2026-07-01",
      "hits": 0
    }
  ]
}
```

**Candidates** (waiting for review):
```json
{
  "review:unsafe_pattern(:*.py": {
    "source": "review",
    "scope": "*.py",
    "trigger": "unsafe_pattern(",
    "lesson": "Use safe_pattern() instead of unsafe_pattern().",
    "hits": 1,
    "auto_score": 8,
    "auto_verdict": "recommended"
  }
}
```

### Step by Step

**Start small.** Don't wire up the full pipeline on day one.

1. **Week 1: Manual lessons only.** Write 3-5 rules you already know by heart. Get `validate_edit.py` working against those. Warnings only, no blocks.

2. **Week 2: Add candidate extraction.** Point `review_to_candidate.py` at your review logs. Let candidates accumulate. Don't promote anything yet — just observe.

3. **Week 3: Quality gate + first promotions.** Turn on the quality filter. Review the surviving candidates. Promote the ones that would actually help.

4. **Ongoing: Let it grow.** The system gets smarter as you use it. More reviews → more candidates → more curated lessons → fewer repeated mistakes.

## Hook Registration

Register your hooks so they run after every edit. The exact config depends on your agent runtime, but the pattern is universal:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {"type": "command", "command": "python hooks/validate_edit.py"},
          {"type": "command", "command": "python hooks/edit_reversal_logger.py"}
        ]
      }
    ]
  }
}
```

Tips:
- `validate_edit.py` can block on high-severity matches
- `edit_reversal_logger.py` must fail-open — never block normal work for logging
- Run analysis scripts via cron or manually, not on every edit

## Common Pitfalls

| Pitfall | What happens | Fix |
|---------|-------------|-----|
| Parsing thinking chains as JSON | `json.loads` crashes on reasoning tokens | Disable thinking in structured requests; only parse `content` |
| Greedy regex for JSON extraction | `[P0]` or markdown gets swallowed into your JSON | Use `JSONDecoder.raw_decode` instead |
| Advancing cursor on API failure | Lost reviews that never get retried | Only advance cursor on success |
| Auto-promoting candidates | Hook gets noisy, false positives everywhere | Always require human review for promotion |
| Overly broad triggers | `return`, `if`, `app` match everything | Minimum length + blocklist + scope restrictions |

## Privacy & Security

This is non-negotiable:

- **Never commit API keys.** Use environment variables or `.env` files (gitignored).
- **Never log full chat transcripts.** Evidence should be minimal and scoped.
- **Never send private code to third-party models without consent.**
- **Default to dry-run.** Writing to candidate/lesson files should require explicit flags.
- **Backup before promoting.** Every promotion to `lessons.json` should create a backup first.

## Philosophy

This isn't about making your AI agent perfect. It's about making it *yours*.

Every project has its own quirks, conventions, and hard-won lessons. A reflection hook system turns those lessons into something durable — not locked in a chat log that disappears tomorrow, but encoded as living rules that grow alongside your codebase.

Start with what you know. Let the system discover what you don't. Review everything before it becomes a rule.

**Your agent doesn't need to be perfect. It just needs to stop making the same mistake twice.**

---

Built with love by [dankefox](https://github.com/dankefox) — a fox who learned to learn from mistakes. 🦊
