# Feature Request: FR-1171 `backend: cli` — custom agent selection and narrow tool flags

**Priority:** MEDIUM
**Type:** Enhancement
**Status:** Proposed
**Requested:** 2026-12-04
**First consumer / first event:** the csap (`terveystalo/customer-service-agent-platform`)
sole-route judge adapter `.github/skills/judge-fr/adapters/graph.yaml`. Today it runs
`backend: cli` with `allow_all_tools: true` only because a file write is otherwise
denied (csap NC-414). The first event is one csap `scripts/judge.sh` run whose graph
replaces `allow_all_tools: true` with `tools: [view, glob, grep, create, edit]` +
`allowed_tools: [write]` and still writes `tmp/draft-judgement.md`. A follow-up csap NC
FR adopts it; that adoption is not in this FR's scope.
**Research:** in-body dispositioned alternatives table (§Alternatives Considered) and
the probe log (§Probe log), following the FR-952/FR-959 in-body route. Every probe was
run 2026-12-04 on GitHub Copilot CLI 1.0.120.
**Prior art:**
- [FR-081-copilot-node.md](FR-081-copilot-node.md) [Implemented]: created `type: copilot` and `cli_flags`. This FR extends the `cli` flag mapping and does not duplicate it.
- [FR-266-copilot-node-model-selection.md](FR-266-copilot-node-model-selection.md) [Implemented]: precedent for adding one `cli_flags` key to `_execute_cli` (`model` → `--model`).
- [FR-959-claude-cli-backend-primitive.md](FR-959-claude-cli-backend-primitive.md) [Implemented]: introduced `tools` (availability) and `allowed_tools` (approval) as claude-only typed keys, plus lint rules W-COPILOT-CLAUDE-TOOLS and W-COPILOT-CLAUDE-APPROVE-WITHOUT-RESTRICT. This FR reuses the same key names and the same meaning on `backend: cli`, so authors learn one vocabulary.
- [FR-1048-opencode-cli-backend.md](FR-1048-opencode-cli-backend.md) [Implemented]: did **not** map opencode's `agent` flag because "no named consumer needs them" (FR-1048:182-185). Distinguished: this FR has a named consumer (above), and it touches only `backend: cli`. opencode's flag set is unchanged.
- [FR-383](FR-383-copilot-node-backend-api-fallback.md) / REQ-YG-087: list-based `subprocess.run()` argv for injection safety is kept. Each new value is its own argv element.

## Summary

Map three `cli_flags` keys onto the Copilot CLI for `backend: cli`:

| Key | Type | Argv | Meaning |
|-----|------|------|---------|
| `agent` | non-blank `str` | `--agent <name>` | run as the custom agent `.github/agents/<name>.agent.md` |
| `tools` | `list[str]` | `--available-tools=<t>` per entry | only these tools exist for the model |
| `allowed_tools` | `list[str]` | `--allow-tool=<rule>` per entry | these tool rules are pre-approved in non-interactive mode |

Malformed shapes fail at lint and at the compile boundary, never at a subprocess.
`tools` and `allowed_tools` stop being claude-only. `max_turns` stays claude-only.

## Value Statement

Graph authors who run a Copilot agent non-interactively can grant exactly the tools a
node needs, instead of `allow_all_tools`, and can keep its persona in a standard
`.agent.md` file that VS Code and the CLI both understand.

## Problem

1. **All-or-nothing approval.** In `-p` mode the Copilot CLI denies every tool call
   that no allow rule approves, and still exits 0 (§Probe log P-4). The only approval
   yamlgraph can render today is `--allow-all-tools`
   (`yamlgraph/node_factory/copilot_runtime.py`, `_execute_cli`). So any
   copilot node that must write one file must also be allowed to run any shell
   command. csap's judge and review adapters carry exactly this flag with a
   "load-bearing" comment (csap NC-414).
2. **No availability restriction.** Nothing on `backend: cli` can remove a tool from the
   model. A judge that must never launch another judge relies on a prompt instruction
   ("you MUST NOT invoke the judge graph") rather than on the absence of a shell tool.
3. **No custom agent selection.** The Copilot CLI supports `--agent <name>` with
   `.github/agents/*.agent.md`; yamlgraph cannot pass it. Personas live only in prompt
   YAML `system:` blocks.
4. **The claude keys are silently ignored on `cli`.** `tools`/`allowed_tools` on
   `backend: cli` raise E-COPILOT-CLI-FLAGS at lint, but `_execute_cli` never reads
   them, so an unlinted graph runs with the flags dropped.

## Ideal Result

A `backend: cli` node can say "run as agent X, with only tools A and B, with rule C
pre-approved", and the subprocess receives exactly that argv. A typo in the shape is an
error before any subprocess. An unknown agent name fails the node, because the CLI
exits non-zero with "No such agent" (§Probe log P-1). Nothing else about the node
changes.

## Planned Operations

```yaml
probes:
  - "copilot --agent <unknown> -p: does it fail closed? (P-1: yes, rc=1, 'No such agent') — decides that yamlgraph adds no agent-existence preflight"
  - "agent frontmatter tools: [view] vs --available-tools: does frontmatter restrict exactly? (P-2: no, skill/sql remain) — decides that `tools` is mapped, not left to the agent file"
  - "repeated --available-tools=<t> accepted? (P-3: yes, exactly view+glob) — decides the one-argv-element-per-entry rendering"
  - "--allow-tool=write without --allow-all-tools permits a create in -p mode? (P-4: yes; without it the write is denied and rc=0) — decides allowed_tools maps to --allow-tool"
  - "rg 'CLAUDE_ONLY_CLI_FLAGS' — every reader must be updated when tools/allowed_tools become shared"
branches:
  - "CLI rejects '=' form for a flag on the pinned version → render as two argv elements (flag, value); argv test pins whichever P-3/P-4 confirm"
  - "a shared-key lint rule's message names Claude → reword it to be backend-neutral, keep the rule ID"
  - "judge finds the csap adoption must be in-scope → SPLIT, adoption stays a csap NC FR"
delegations:
  - "judge.sh: 1 run, 2 if revisions are disputed"
  - "live witness: 1 copilot -p run of a disposable two-tool graph"
waits:
  - "judge"
commands:
  - "pytest tests/unit -k 'copilot and (agent or tools)'"
  - "yamlgraph graph lint on a fixture graph with the three keys"
  - "python scripts/req_coverage.py --strict"
```

## Proposed Solution

### 1. Argv rendering in `_execute_cli`

```python
if agent := cli_flags.get("agent"):
    cmd.extend(["--agent", agent])
for tool in cli_flags.get("tools") or []:
    cmd.append(f"--available-tools={tool}")
for rule in cli_flags.get("allowed_tools") or []:
    cmd.append(f"--allow-tool={rule}")
```

The `=` form keeps each value bound to its flag even when the next element begins
with `-`. `tools: []` renders nothing. It does **not** mean "no tools", unlike claude's
`--tools ""`. Lint rejects an empty `tools` list on `cli` (§3) so that difference cannot
surprise anyone.

### 2. Compile-boundary shape check

A strict Pydantic model validates only these three keys on `backend: cli`, the way
`OpenCodeCliFlags` / `ClaudeCliFlags` validate theirs:

- `agent`: `str | None`, non-blank;
- `tools`, `allowed_tools`: `list[str] | None`, each item non-blank.

Other `cli` keys stay untyped (REQ-YG-087 unchanged). Typing the whole `cli` dict is
out of scope.

### 3. Lint

| Rule | Change |
|------|--------|
| E-COPILOT-CLI-FLAGS | now fires only for `max_turns` on `cli` |
| `CLAUDE_ONLY_CLI_FLAGS` | becomes `("max_turns",)`; `tools`/`allowed_tools` are valid on `cli` and `claude`; `agent` is valid on `cli` only |
| W-COPILOT-CLAUDE-TOOLS, W-COPILOT-CLAUDE-APPROVE-WITHOUT-RESTRICT | also apply on `cli`; message text made backend-neutral; IDs unchanged |
| new E-COPILOT-CLI-FLAG-SHAPE | any §2 validation failure, or `tools: []` on `cli` |
| api / sampling / opencode | `agent`, `tools`, `allowed_tools` remain errors there (existing CLI-only / extra-forbid paths) |

### 4. Docs

Copilot-node reference: the three keys, a csap-shaped example, and one sentence each on
P-1 (unknown agent fails) and P-2 (an agent file's own `tools:` list is not an exact
restriction; use `tools`).

```yaml
judge:
  type: copilot
  backend: cli
  cli_flags:
    model: gpt-6.2-sol
    agent: judge-fr
    tools: [view, glob, grep, create, edit]
    allowed_tools: [write]
  prompt: judge
```

## Acceptance Criteria

- [ ] AC-01: `_execute_cli` argv for `agent: x, tools: [a, b], allowed_tools: [write]`
  equals, byte for byte, the expected list containing `--agent x --available-tools=a
  --available-tools=b --allow-tool=write` (order as §1, immediately after `--model`). Unit test, tagged `REQ-YG-733`.
- [ ] AC-02: absent keys render no argv; the argv of an existing `cli` node without them
  is unchanged (regression test).
- [ ] AC-03: a non-string `agent`, a blank `agent`, a non-list `tools`, a non-string or
  blank item in `tools`/`allowed_tools` each fail at the compile boundary before any
  subprocess (parametrized test).
- [ ] AC-04: lint: `tools`/`allowed_tools` on `cli` raise no E-COPILOT-CLI-FLAGS;
  `max_turns` on `cli` still does; `tools: []` on `cli` raises E-COPILOT-CLI-FLAG-SHAPE;
  `agent` on `api`/`sampling`/`opencode`/`claude` is an error; the two W- rules fire
  on `cli`.
- [ ] AC-05: REQ-YG-733 added to `ARCHITECTURE.md` (CAP-30 row) and
  `scripts/req_coverage.py --strict` passes.
- [ ] AC-06: copilot-node reference documents the three keys, P-1 and P-2.
- [ ] AC-07: live witness, recorded once in this FR: a disposable graph with
  `tools: [create]`, `allowed_tools: [write]` and no `allow_all_tools` writes its file;
  the same graph without `allowed_tools` does not.

## Out of Scope

- `--deny-tool`, `--excluded-tools`, `--allow-url`: no consumer.
- Typing the full `backend: cli` flag dict.
- An agent-existence preflight: P-1 shows the CLI already fails closed.
- `agent` for opencode (FR-1048 decision stands).
- Any csap change. Adoption is a csap NC FR.

## Alternatives Considered

| Alternative | Evidence | Disposition | Dissent |
|---|---|---|---|
| Keep `allow_all_tools`, guard with prompt text only | csap NC-414 comments; P-4 | REJECTED: an instruction is not a boundary; the model still holds a shell | Works today and costs nothing |
| Rely on the agent file's own `tools:` frontmatter, map only `agent` | P-2: `tools: ["view"]` still exposed `skill`, `sql` | REJECTED as sole restriction: not exact. `agent` is still mapped for persona/model | Smaller diff; the extra tools are low-risk |
| Generic `extra_args: list[str]` passthrough | REQ-YG-087 injection-safety intent | REJECTED: untyped, unlinted, any flag including `--allow-all` | Future-proof, one key |
| New key names (`available_tools`, `allow_tool`) mirroring CLI spelling | FR-959 key names | REJECTED: two vocabularies for one concept across `cli`/`claude` | CLI spelling is easier to grep |
| `.agent.md` as the execution route (no graph) | csap doctrine: graph adapter is the sole judge/review route; interactive agents inherit the author's chat | REJECTED (csap-side): loses input closure, locks, artifact checks | Simpler for interactive users |

## Probe log

Run 2026-12-04, GitHub Copilot CLI 1.0.120, fresh temp directory, `--silent -p`.

| # | Command (abridged) | Observed |
|---|---|---|
| P-1 | `--agent nonexistent-xyz -p "say ok"` | `No such agent: nonexistent-xyz`, rc=1 |
| P-2 | `.github/agents/probe.agent.md` with `tools: ["view"]`; `--agent probe` | agent body applied; model reported tools `view, skill, sql` |
| P-3 | `--available-tools=view --available-tools=glob` | model reported exactly `view`, `glob` |
| P-4a | `--available-tools=create` (no approval), "create out1.txt" | write denied ("needed interactive approval"), rc=0, no file |
| P-4b | `--available-tools=create --allow-tool=write`, "create out2.txt" | file created, rc=0 |

## Related

- csap: `.github/skills/judge-fr/adapters/graph.yaml`, `.github/skills/review-pr/adapters/graph.yaml` (`allow_all_tools: true` "load-bearing", NC-414)
- `yamlgraph/node_factory/copilot_runtime.py` (`_execute_cli`)
- `yamlgraph/models/schemas.py` (`CLAUDE_ONLY_CLI_FLAGS`, `ClaudeCliFlags`)
- `yamlgraph/linter/patterns/copilot.py`
