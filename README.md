# CREATIVE DNA

**An evidence-first creative workflow for analyzing short-form videos and developing original concepts.**

CREATIVE DNA helps creators move from a reference video to a set of distinct creative directions—without copying the reference's recognizable expression.

It is currently a **prompt-and-workflow toolkit**, not an autonomous video-analysis application. Its results depend on the AI model, the media actually available to that model, and the quality of the user's production constraints.

## What it does

1. Checks what source media is genuinely accessible.
2. Separates observed evidence, user-provided information, interpretation, and unknowns.
3. Analyzes story mechanics, attention mechanics, craft, audience fit, and risks.
4. Extracts an abstract, reusable Creative DNA.
5. Develops exactly three distinct concepts by default.
6. Scores concepts with a transparent weighted rubric.
7. Produces a detailed production brief only after the user approves a concept.

## What it does not promise

- It does not guarantee views, virality, revenue, or conversion.
- It does not claim to inspect a video when only a link preview or metadata is available.
- It does not replace rights clearance, factual verification, or human creative judgment.
- It does not automatically generate media or spend paid-service credits.

## Quick start

1. Open `MASTER_PROMPT.md` and use it as the system/instruction prompt in an AI assistant that supports custom instructions.
2. Keep the other four core files available to the assistant:
   - `ANALYSIS_FRAMEWORK.md`
   - `IDEA_SCORING_RUBRIC.md`
   - `PRODUCTION_BRIEF_TEMPLATE.md`
   - `CHANGELOG.md`
3. Provide a video file when possible. If you provide a public link, ask the assistant to state whether it has full, partial, metadata-only, or no access.
4. Specify the platform, audience, language, duration, objective, and production constraints.
5. Review the three concepts and approve one before requesting a production brief.

See [the usage guide](docs/USAGE.md) for a copy-ready request template and troubleshooting.

## Repository structure

```text
.
├── MASTER_PROMPT.md
├── ANALYSIS_FRAMEWORK.md
├── IDEA_SCORING_RUBRIC.md
├── PRODUCTION_BRIEF_TEMPLATE.md
├── CHANGELOG.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── ROADMAP.md
├── CITATION.cff
├── docs/
│   ├── USAGE.md
│   ├── DESIGN_PRINCIPLES.md
│   ├── EVALUATION.md
│   └── FAQ.md
├── examples/
│   ├── sample-request.md
│   └── sample-output-outline.md
├── tests/
│   ├── ACCEPTANCE_TESTS.md
│   └── test-cases.yaml
└── .github/
    ├── ISSUE_TEMPLATE/
    └── workflows/
```

## Project status

**Stage:** v1.0 workflow specification / community validation.

The current release documents a repeatable process. It does not yet include a software backend, upload interface, video-processing pipeline, model integrations, or automated benchmark dataset.

## License

The project is released under the MIT License. See `LICENSE`. The license applies to the repository contents unless a file states otherwise. Third-party media, trademarks, and user-provided reference assets remain subject to their own rights and terms.

## Contributing

Bug reports, prompt tests, clearer examples, translations, and well-documented improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## Acknowledgement

CREATIVE DNA is designed around a simple rule: **learn from the mechanism; do not reproduce the expression.**