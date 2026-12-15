### Hi, I'm ReX 👋

Cybersecurity Junior (B.S. Candidate) · **AI-Native Engineering & End-to-End Delivery**  
Focused on turning messy real-world engineering problems into reproducible, testable, and deployable systems (**Build → Deploy → Debug → Verify**).

- **Internship Availability**: Full-time during **2026–2027 Winter**, then **3 days/week remote for 3+ months** (Open to AI App/Agent Engineering, QA/Test-Dev, DevOps/Automation, and Lab Engineering roles)
- **Core Stack**: `Python (asyncio / aiohttp / aiosqlite)` · `C# / .NET 8` · `Node.js (zero-dep)` · `C / C++` · `Linux / Docker / cgroup` · `Playwright / MCP` · `GitHub Actions`
- **Contact**: `<填你的联系邮箱或留空>`

---

### Featured Engineering Work

| Project | What It Solves | Key Verification & Highlights |
| :--- | :--- | :--- |
| **[android-mono-qa-kit](https://github.com/SXZCLM/android-mono-qa-kit)** | Non-click telemetry QA, headless Mono L1 gate & minimal-invasive `Mono.Cecil` IL patching for legacy Android/Mono apps | Real Android 11 regression cut from **81 min → 135s** (`20/20` assertions); standalone CI runs **45/45** checks (incl. Mock ADB `EXIT trap` rollback) in **~8.4s**; includes 7 production postmortems |
| **Ds Reboot** *(Demo & Sandbox)* | Async cross-device private cloud drive on IM channels + zero-internet Agent blind-test sandbox | `11,750` LOC Python/JS stack; `220` backend tests; `sys.addaudithook` + Chromium loopback lock; `4 GiB` TCP-drop/IP-change Range resume verified in `1C / 200 MiB / no-swap cgroup`; SQLite backup `3.8 GiB → 35 MiB` |
| **Legacy Online Workbench** *(Demo)* | Cross-platform wrapper & cross-network multiplayer engine for legacy apps without source code | Deterministic `Xorshift32` sync, zero-dep RFC 6455 `ws://`/`wss://`, on-device `ServerSocket` + UDP LAN discovery & Tailscale cross-region playtest; ARM32 static PIC ELF patcher + `WS↔UDP` hybrid relay (`9/9` E2E) |

---

### Engineering Principles

- **Observability over brittle polling**: Prefer structured telemetry, logs, and deterministic contracts over fragile screenshot-coordinate loops.
- **Explicit verification boundaries**: Keep real-device runs, browser simulations, `cgroup` stress tests, and synthetic CI benchmarks strictly separated.
- **Safe, reversible operations**: Always preserve backup/rollback paths (`EXIT trap`, offline staging restores, SHA-256 verification) before mutating state.
