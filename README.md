# ailloy smelt subpath repro (nimble-giant/ailloy#255)

Minimal public reproduction: `ailloy smelt -o binary` of an aggregator mold does
NOT embed a transitive dep when the dep is a **subpath mold in a monorepo**
released under a **prefixed tag whose number differs from the mold's internal
`version:`**. `ailloy cast` resolves it fine; the smelted binary casts 0 skills
offline.

## Layout

```
molds/
  leaf/         # internal version: 0.1.0, released under prefixed tag leaf-v1.2.3
    mold.yaml
    flux.yaml
    skills/leaf-hello.md
  agg/          # aggregator: only content is a dep on molds/leaf via // subpath + ^0.1.0
    mold.yaml
    flux.yaml
```

The leaf's internal `version:` is `0.1.0`. It is released under the tag
`leaf-v1.2.3` (prefixed, number != internal version). The aggregator's caret
range `^0.1.0` matches the leaf's INTERNAL version; the resolver picks the
prefixed tag.

## Reproduce

```bash
git clone https://github.com/kriscoleman/ailloy-smelt-subpath-repro
cd ailloy-smelt-subpath-repro

# 1. cast online — works: leaf-hello is installed
ailloy cast ./molds/agg --no-animate
ls .claude/skills            # leaf-hello.md present
cat .ailloy/installed.yaml   # records subpath: molds/leaf, version: leaf-v1.2.3, commit

# 2. smelt the aggregator into a self-contained binary
ailloy smelt ./molds/agg -o binary --output /tmp/repro-out --no-animate

# 3. cast from the binary offline (git hard-disabled)
mkdir -p /tmp/repro-clean/home /tmp/repro-clean/proj
cd /tmp/repro-clean/proj
GIT_SSH_COMMAND=/bin/false GIT_CONFIG_GLOBAL=/dev/null HOME=/tmp/repro-clean/home \
  /tmp/repro-out/agg-0.1.0 cast --no-animate
ls .claude/skills            # BUG: empty / no leaf-hello
```

## Result (ailloy v0.6.37)

- `cast` online installs `leaf-hello.md` and records `subpath: molds/leaf`,
  `version: leaf-v1.2.3`, a commit sha — the resolver handles it.
- `smelt -o binary` completes (`agg-0.1.0`, 24 MB) but embeds nothing.
- The smelted binary, cast offline, errors:
  `ensuring bare clone: git clone --bare ...: offline mode: no cached clone`
  and casts **0 skills**.

## Bisection

- **Faithful (subpath `//molds/leaf` + prefixed tag `leaf-v1.2.3`, tag# != internal 0.1.0):**
  dep-graph cast resolves and installs leaf-hello; `smelt` embeds NOTHING → offline binary fails.
- **Control (leaf at repo ROOT + plain tag `v1.2.3`, tag# != internal 0.1.0):**
  the dep-graph resolver *itself* fails with `no version satisfies all accumulated constraints (^0.1.0)`,
  even though a **direct** `ailloy cast github.com/.../@^0.1.0` of the same repo SUCCEEDS.
  So caret matches the **internal mold.yaml version** on direct cast, but the dep-graph
  resolver disagrees for a root mold. The subpath+prefixed-tag combo is what lets the dep
  graph resolve at all — and that is exactly the combo `smelt` then fails to embed.

Second control repo: https://github.com/kriscoleman/ailloy-smelt-root-control
