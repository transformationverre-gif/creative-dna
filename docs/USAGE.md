# Usage Guide

## 1. Prepare the reference

Best input: upload the actual video file.

Other possible inputs:
- a public video URL, if the assistant can genuinely access it;
- screenshots or keyframes;
- a transcript;
- a scene-by-scene description.

A title, caption, thumbnail, or link preview alone is not equivalent to video access.

## 2. Provide a brief

Copy and complete:

```text
Analyze the supplied reference using CREATIVE DNA.

Objective:
Platform:
Target audience:
Language:
Desired duration:
Production method:
Budget / constraints:
Output: analysis + three original concepts + scoring.
```

If a field is unknown, say "make a reasonable assumption" rather than inventing a constraint.

## 3. Review the evidence status

The assistant must declare one of:
- FULL VIDEO ACCESS
- PARTIAL ACCESS
- METADATA ONLY
- NO ACCESS

Check that the analysis does not describe unseen scenes or unheard audio.

## 4. Choose a concept

The default workflow generates three concepts, scores each, recommends one, and pauses for approval.

Do not skip the originality check. A concept should differ in premise, setting, subject, imagery, and execution—not merely replace nouns.

## 5. Request production

After approving a concept, ask for a production brief based on `PRODUCTION_BRIEF_TEMPLATE.md`.

## 6. Evaluate results

Use the checklist in `../tests/ACCEPTANCE_TESTS.md`. Scores are structured editorial judgments, not performance predictions.
