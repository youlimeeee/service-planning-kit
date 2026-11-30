# Service Planning Kit

Reusable templates for turning product ideas into clear user flows, policies, screen outlines, and QA scenarios.

The kit is for solo builders and small teams who need a lightweight way to move from an idea to a buildable, testable plan. It is especially useful when AI coding tools make implementation fast, but product decisions and edge cases still need structure.

## What this kit helps you do

- Separate confirmed facts from assumptions and open questions.
- Describe user goals, entry conditions, decisions, and outcomes.
- Make states, permissions, validation, and failure handling explicit.
- Connect requirements to acceptance criteria and QA scenarios.
- Review AI-generated plans against a consistent checklist.

## Quick start

1. Copy the templates that match your feature.
2. Fill in the feature brief. Mark unknowns as open questions instead of guessing.
3. Map the main flow and its alternate or failure paths.
4. Record state and permission rules.
5. Write QA scenarios for the expected path, boundaries, and recovery behavior.
6. Review the plan with the people who will build or use the feature.

## Templates

| File | Use it for |
| --- | --- |
| [Feature brief](templates/feature-brief.md) | Problem, audience, scope, assumptions, and success signals |
| [User flow](templates/user-flow.md) | Entry conditions, decisions, outcomes, and recovery paths |
| [Policy matrix](templates/policy-matrix.md) | States, permissions, validation, and exception rules |
| [QA scenarios](templates/qa-scenarios.md) | Testable scenarios linked to requirements |

A worked example is available in [Reservation rescheduling](examples/reservation-rescheduling.md).

## Working principles

- Do not turn assumptions into facts. Keep unknowns visible.
- Specify what happens when an action succeeds, fails, or is interrupted.
- Use plain language before adding implementation details.
- Keep each requirement testable.
- Treat AI output as a draft that needs review against product intent and real constraints.

## Project status

This project is at an early stage. It does not yet have download, adoption, or external contributor metrics. The first milestone is to improve these templates through practical examples and feedback from builders.

## Contributing

Issues and pull requests are welcome. Please include the user problem, the proposed change, and an example of how the change improves clarity or testability.

## License

MIT. See [LICENSE](LICENSE).
