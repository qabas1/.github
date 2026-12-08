# Qabas brain

This is the compact entry point for system and product context. Read it before a broad Qabas strategy or feature discussion. Follow links only for the current question.

## Confirmed context

- Qabas spans separate application and infrastructure repositories. The [engineering repository](https://github.com/qabas1/qabas1-engineering) owns cross-repository governance and the [repository registry](https://github.com/qabas1/qabas1-engineering/blob/main/repositories/registry.yaml).
- QabasOne is self-hosted and single-tenant, per the engineering repository's [README](https://github.com/qabas1/qabas1-engineering/blob/main/README.md).
- Each code repository owns its current architecture, implementation, and product documentation. Verify those in the owning repository.

## Working memory

| Area | Durable record |
| --- | --- |
| Market problems and customer evidence | [market.md](market.md) |
| System problems and constraints | [system.md](system.md) |
| Feature opportunities and status | [features.md](features.md) |
| Product and system decisions | [decisions.md](decisions.md) |

## Problem to outcome

1. Search [Discussions](https://github.com/qabas1/.github/discussions) and the relevant brain page before starting a topic.
2. Open or continue a **Q&A Discussion** for an unclear problem, or an **Ideas Discussion** for a proposed opportunity. Capture evidence, affected users, impact, desired outcome, alternatives, and open questions.
3. When a conclusion stabilizes, record the decision or validated insight in the relevant brain page with a date, owner if known, and Discussion link. Mark assumptions plainly.
4. Create an **Issue in the owning repository** only for scoped work with acceptance criteria. Link the Discussion and brain entry. A broad Discussion may lead to several issues.
5. Link the **PR** to its Issue and include verification. Use `Closes #123` when the PR fully completes an Issue in the same repo, or `Closes owner/repo#123` across repos. Use `Refs #123` or a link for partial work. After merge, confirm the Issue state.
6. Update the Discussion with the Issue, merged PR, and outcome. Answer or close resolved Discussions as appropriate; leave unresolved questions open. Update the brain's current summary and superseded decisions.
7. Check whether the original problem improved in real use. A merged PR confirms a code change, not the outcome. Continue the Discussion and scope follow-up work if needed.

Do not put credentials, customer private data, or vulnerability details in public Discussions or this repository. Use the private reporting path in [qabas1-engineering/SECURITY.md](https://github.com/qabas1/qabas1-engineering/blob/main/SECURITY.md) for security findings.
