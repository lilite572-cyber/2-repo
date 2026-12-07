# Amir Asan

I build tools that make automated decisions **checkable**: every result comes
with the reason behind it, and the claims in the README are backed by tests
or by a benchmark you can rerun.

### Projects

**[sanctions-screening](https://github.com/lilite572-cyber/sanctions-screening)** · Python, PostgreSQL (pg_trgm)
Name screening against the OFAC SDN list. Handles Cyrillic, including Kazakh
letters, and transliteration variants. Returns CLEAR / REVIEW / HIT with a
token-by-token explanation. On a held-out benchmark of 1 216 queries built
from the real list: 98.4% recall, 0.2% false HITs. Known weaknesses are listed
in the README.

**[Intent](https://github.com/lilite572-cyber/Intent)** · TypeScript, pnpm/Turborepo monorepo
A control layer between a person and an autonomous AI agent. Compiles what
the person meant into a frozen policy, decides ALLOW / DENY / ASK on every tool
call, and writes an audit trail.

**[context-slim](https://github.com/lilite572-cyber/context-slim)** · TypeScript, Babel AST, npm + MCP
Cuts the code context that coding agents re-read on every turn, keeping
try/catch, auth paths, env access and `FIXME`/`SECURITY` markers. 60% fewer
tokens on the bundled real-world controller fixture.
Published on npm as [`@idmxgne/context-slim`](https://www.npmjs.com/package/@idmxgne/context-slim).

**[creative-experiments](https://github.com/lilite572-cyber/creative-experiments)** · Python, FastAPI
A local workspace that traces a short-video experiment from hypothesis through
the edited version to the recorded outcome, with frozen evaluation criteria.
123 tests pass in a clean environment. The demo data is synthetic, and the
README says so.

### Stack

Python · TypeScript · PostgreSQL · FastAPI · Node.js · pytest · GitHub Actions
