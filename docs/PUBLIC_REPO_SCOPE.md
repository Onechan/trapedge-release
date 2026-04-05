# TrapEdge Public Repo Scope V1

_Date: 2026-04-05_

## Purpose

Define exactly what the public TrapEdge release repo should contain.

This exists to avoid a bad move:
- accidentally publishing the whole private project
- accidentally exposing full source and internal docs too early

---

# Public repo should contain

## Yes
- public release README
- install guide
- feedback path
- proof pack
- web-first static build
- issue template for seed-user feedback
- clear release truth / scope notes

---

# Public repo should NOT contain

## No
- full private source repo
- heuristic tuning internals
- internal notes/docs
- full RuneLite plugin source
- internal experimental scripts
- private build workflow clutter

---

# Current recommendation

Public repo = distribution shell.

Private repo = real product workspace.

That means the public repo is for:
- trying the web-first release
- reading the proof pack
- understanding what TrapEdge is
- leaving feedback

Not for cloning the whole working product codebase.

---

# One-line rule

> Publish the minimum needed for self-serve distribution, not the maximum possible code surface.
