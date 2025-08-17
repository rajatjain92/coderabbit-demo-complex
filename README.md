# CodeRabbit C++ Demo – LRU Cache + CLI

This repo is a **live workshop** for demonstrating CodeRabbit on a C++ project.
You’ll trigger every command on realistic pull requests. The project includes:

- `kv::LRUCache` library (simple key/value LRU with optional TTL)
- `shortcli` CLI to PUT/GET keys (stdin commands)
- Intentional issues: missing docs, magic numbers, thread-safety gaps, inefficient copies, broad exceptions

> ⚠️ Availability of some commands may depend on your CodeRabbit plan. Use `@coderabbitai help` in a PR to see what’s enabled in your repo.

---

## Quickstart

```bash
# Configure & build
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j 2

# Run tests
ctest --test-dir build --output-on-failure

# Run CLI
./build/shortcli
# commands:
#   PUT key value
#   GET key
#   EXIT
```
---

## Workshop Script: PR-by-PR (covers every command)

> **Before you start**: Create an empty GitHub repo, install CodeRabbit on it, then push this project. Open PRs from feature branches.

### PR #1 — Initial library (missing docs & edge cases)

1. Create `feature/lru-core`, make small edits (or leave as-is) and open a PR.
2. In PR comments:
   - `@coderabbitai review` → get an **incremental** review of the changes.
   - `@coderabbitai summary` → refresh **Summary by CodeRabbit** in the PR description.
   - `@coderabbitai generate docstrings` → ask for Doxygen-style comments for public APIs.
   - (Optional) `@coderabbitai pause` → push multiple commits without noise, then `@coderabbitai resume`.
3. Address comments, then `@coderabbitai resolve` to resolve all CodeRabbit threads, and merge.

### PR #2 — Thread safety & performance

1. Branch `feature/thread-safety` (introduce a mutex and fix some hotspots).
2. In PR comments:
   - `@coderabbitai full review` → force a **fresh** full review.
   - `@coderabbitai generate unit tests` → scaffold more tests (race conditions, edge cases).
   - Ask in chat: `@coderabbitai can you suggest lock granularity improvements?`
3. Merge after fixes.

### PR #3 — CLI + diagrams + config inspection

1. Branch `feature/cli-and-diagram`, open PR.
2. In the **PR description**, add `@coderabbitai ignore` (disables auto-reviews for this PR).
3. Now comment:
   - Remove the ignore text (or push a commit) and run `@coderabbitai review`.
   - `@coderabbitai generate sequence diagram` → visualize the PR history/flow.
   - `@coderabbitai configuration` → print active configuration.
   - `@coderabbitai help` → quick command reference.
4. Merge.

### PR #4 — Try agentic changes (optional)

- Comment `@coderabbitai plan` → let CodeRabbit propose/apply changes based on its own review suggestions.
- Carefully review diffs before merge.

---

## Files

```
.
├── .coderabbit.yml
├── .github/
│   ├── workflows/ci.yml
│   └── PULL_REQUEST_TEMPLATE/bugfix.md
├── CMakeLists.txt
├── README.md
├── app/
│   └── main.cpp
├── include/
│   └── kv/
│       └── lru_cache.h
├── src/
│   └── lru_cache.cpp
└── tests/
    ├── minitest.h
    └── test_lru.cpp
```

---

## Notes for the demo
- Some code intentionally contains rough edges (e.g., naive copy semantics, missing edge checks, broad `catch (...)`, incomplete locking). This is to **provoke useful CodeRabbit feedback**.
- The CLI is minimal and uses stdin so you can demo quickly without networking.
