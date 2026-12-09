---
name: clean-code-craftsman
description: Write and refactor code spec-first, test-first and with a separate clean-up pass, following the SwarmForge / Clean Code handbook used in the 4Geeks AI Engineering course. Use for any implementation or refactoring task in services/, agents/, mcps/, data/ or the UIs.
---

# Clean code craftsman

Source: *SwarmForge & Clean Code for AI Engineers* (4Geeks AI Engineering handbook), adapted to this repository.

**Precedence:** the root `AGENTS.md` wins over this skill. In particular: stay inside the confirmed scope, do not add or change dependencies without explicit approval, and do not commit unless asked. Where this skill suggests a tool the project does not have yet (ruff, mypy, Hypothesis, import-linter, mutmut), propose it to the user instead of installing it.

## 1. Work in three separate phases

1. **Architect.** Before writing code, state the specification: inputs and outputs (Pydantic schemas or TypeScript types), the interfaces to external systems, error cases with their HTTP status codes, and the test scenarios (happy path, boundary cases, failures). For features larger than a single function, write it as a `SPEC.md` next to the code. Once the user confirms it, the spec is frozen. If it turns out to be wrong, stop and go back to this phase; do not quietly change it during implementation.
2. **Builder.** Write the failing tests first, run them and see them fail, then write the smallest code that makes them pass. Never edit a test's assertions to make it pass. A failing test is a broken contract, not an obstacle.
3. **Cleaner.** Review only the diff (`git diff`), as if seeing it for the first time, against the smell list in section 3. Refactor without changing behavior; tests stay as they are and must still pass.

A task is done when the project's own checks pass (see `.agents/skills/verify-delivery/SKILL.md`), not when the code looks right. Never review your own code as a substitute for running the checks.

## 2. Clean Code rules

- **Names say what things are.** `filter_high_confidence_results(results, threshold)`, not `proc(d, t)`. No single-letter names except trivial loop indexes.
- **Small functions at one level of abstraction (SLAP).** Aim for under 20 lines. Do not mix business rules with string handling, raw HTTP calls or SQL in the same function.
- **Few arguments.** 0–2 is ideal, 3 is a warning sign, 4 or more means a missing type: group them into a parameter object or a settings model.
- **No hidden side effects.** A function named `validate_*`, `get_*` or `calculate_*` must not write to a database, call an API or mutate its inputs. Keep queries (return a value) separate from commands (change state).
- **Named constants, no magic numbers.** `TOKENS_PER_THOUSAND = 1000`, not a bare `1000` repeated in each branch.
- **Boy Scout rule, within scope.** Leave the code you touch a little cleaner. Debt outside the confirmed scope goes in `TECH_DEBT.md`, as `AGENTS.md` section 10 requires.

## 3. The ten smells AI-generated code tends to have

| Smell | Signal in the diff | Fix |
|---|---|---|
| Long method | 40–100 line function mixing logic, loops and I/O | Extract functions until each does one thing |
| Primitive obsession | `str`/`float`/`dict` carrying domain rules through many calls | Frozen dataclass or Pydantic value object that validates itself |
| Feature envy | Function that only reads another object's fields | Move the calculation onto that object |
| Data clumps | Same 3+ arguments repeated across signatures | One parameter object |
| Speculative generality | Base class with one subclass, unused `*args/**kwargs`, "future" hooks | Delete it (YAGNI); abstract when a second real case exists |
| Shotgun surgery | Adding one provider touches many files | Keep each concept's data and behavior in one module |
| Divergent change | One file edited for unrelated reasons | Split by reason to change |
| Conditional explosion | Long `if/elif` on provider or type strings | Strategy pattern: a registry of small classes behind one protocol |
| Hidden side effects | "Pure-looking" function doing I/O or mutation | Separate the command from the query |
| God class | `AIService`/`RAGManager` doing everything | Split into collaborators passed in through constructors |

## 4. Architecture

- **Ports and adapters.** Core business logic depends on protocols (`typing.Protocol`, TypeScript interfaces), not on FastAPI, SQLModel, Qdrant, Anthropic or other SDK clients. Routers and SDK wrappers are thin adapters at the edge.
- **Translation layer for external payloads.** Raw LLM or third-party JSON never travels into domain code. Parse it once into the project's own types, and turn malformed payloads into a clear error.
- **One vocabulary.** Use the field and entity names from `CONTEXT.md` everywhere. Do not invent synonyms (`Shipment` must not become `Parcel` in one file and `Delivery` in another).
- **Routes never expose ORM models.** Use separate request and response schemas.

## 5. Errors

- Never write `except Exception: pass` or `except Exception: return None`. Catch the specific error you can handle, and let the rest surface.
- Distinguish domain validation errors (400/422), auth and permission errors (401/403), conflicts (409), and upstream or rate-limit failures (429/502/503), and map each to the matching HTTP status. Client messages stay generic; details go to the logs (`AGENTS.md` section 7).
- Retries against external providers use a fixed attempt limit with backoff and jitter, retry only errors that can recover (timeouts, 429), and send exhausted work somewhere visible (for example the existing dead-letter table).

## 6. Tests

- Pure domain logic is tested with real values and no mocks.
- For external dependencies, prefer simple in-memory fakes (a dict-backed repository, a scripted planner) over mock objects that assert call details.
- Test names describe behavior: `test_returns_409_when_version_is_stale`, not `test_update_2`.
- Cover the boundaries explicitly: empty strings, zero, negative numbers, the exact limit, one past it.
- Agents and LLM code are tested without live model calls: inject a fake planner or model and assert on the outcome.
- Aim for at least 90% coverage on changed service code when coverage tooling is available. Property-based tests (Hypothesis) and mutation testing are recommended for core algorithms; propose them first, because they need new dependencies.

## 7. CRUD endpoints

- Concurrent edits: keep an integer `version`; update `WHERE id = :id AND version = :expected`, and return **409 Conflict** when no row matches.
- Large lists: cursor (keyset) pagination, `WHERE id > :cursor ORDER BY id LIMIT :n`, rather than unbounded `OFFSET`.
- Deletes that need an audit trail: soft delete with a nullable `deleted_at` timestamp.
- Status codes: POST 201, GET 200 or 404, PUT/PATCH 200, 404, 409 or 422, DELETE 204.

## 8. When stuck

If the same check fails twice after fixes:

1. Stop patching. Re-read the spec, the full diff and the exact error output, without the earlier reasoning.
2. If it still fails, question the design rather than the code: is the spec wrong? Raise it with the user.
3. On a third failure, stop and report to the user with the error and what was tried. Do not loop.

## Acceptance checklist

- [ ] The spec (schemas, interfaces, errors, test scenarios) was stated and confirmed before implementation.
- [ ] Tests were written first and seen to fail; no assertion was weakened to make it pass.
- [ ] The diff was reviewed against section 3, and the smells found were fixed or recorded in `TECH_DEBT.md`.
- [ ] Domain code imports no web framework, ORM or AI SDK.
- [ ] No silent exception handling; errors map to the right HTTP status.
- [ ] Every check in `verify-delivery` that applies was run, and the real results were reported.
