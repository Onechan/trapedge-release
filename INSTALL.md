# TrapEdge Self-Serve Install Guide V1

_Date: 2026-04-05_

## Brutal install truth
There are two realistic install paths right now:

1. **web-first quick try**
2. **advanced local RuneLite plugin path**

If someone wants the lightest first try, send them to the web-first path.

---

# Option A — web-first quick try

## Best for
- curious flippers
- people who do not want local plugin setup first
- first-pass public release traffic

## Steps
1. Open the packaged `index.html` from the release pack, or run the local web view.
2. Open the proof pack.
3. Compare TrapEdge judgments against how you would normally decide.

## Local command
```bash
cd Projekt/TrapEdge
npm run plugin:prepare
npm run tester:stack
```

Then open:
- `http://127.0.0.1:4310`

---

# Option B — full local RuneLite path

## Best for
- technical seed users
- people already comfortable with local tooling
- serious early adopters willing to try the real sidebar

## Steps
### 1. Prepare assets
```bash
cd Projekt/TrapEdge
npm run plugin:prepare
```

### 2. Start local services
```bash
npm run tester:stack
```

This starts:
- web view on `http://127.0.0.1:4310`
- plugin API on `http://127.0.0.1:4311`

### 3. Start RuneLite plugin
In another terminal:
```bash
cd Projekt/TrapEdge
npm run plugin:run
```

### 4. Open TrapEdge in RuneLite
Use the TrapEdge sidebar button.

---

# One-command local session

If you want the full local flow in one command:

```bash
cd Projekt/TrapEdge
npm run local:session
```

---

# Current friction truth
This is still an early self-serve build.
So:
- web-first is the cleaner first step
- RuneLite plugin is real, but still more advanced than Plugin Hub install
- Plugin Hub is a later convenience/distribution layer, not the only way to learn now

---

# If someone gets stuck
Use:
- `TRAPEDGE_PRIVATE_TESTER_STACK_COMMAND_PACK_V1.md`
- `TRAPEDGE_RUNELITE_SIDELOAD_INSTALL_V1.md`

---

# One-line rule
> If install friction is high, push people to the web-first path first and only move serious users to the RuneLite plugin path.
