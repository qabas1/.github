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

## Conversation to decision

1. Search [Discussions](https://github.com/qabas1/.github/discussions) and the relevant brain page before starting a topic.
2. Use a Discussion for an unresolved question, evidence, alternatives, and tradeoffs. Link sources for market claims.
3. When a conclusion stabilizes, record the decision or validated insight in the relevant brain page with a date, owner if known, and Discussion link. Mark assumptions and open questions plainly.
4. Create or update an issue in the owning repository only for scoped implementation work. Link the Discussion and brain entry.
5. Revisit the brain entry when evidence or implementation changes; keep a short current summary and links instead of copying long threads.

Do not put credentials, customer private data, or vulnerability details in public Discussions or this repository. Use the private reporting path in [qabas1-engineering/SECURITY.md](https://github.com/qabas1/qabas1-engineering/blob/main/SECURITY.md) for security findings.
