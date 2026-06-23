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
  /tmp/repro-out/<binary> cast --no-animate
ls .claude/skills            # BUG: empty / no leaf-hello
```
