# Modules & Points

Subject v21.2 — goal: **14 pts** (Major = 2, Minor = 1). Aim for more as safety margin.

| | Pts |
|---|---|
| ✅ Done | 1 |
| 🟡 In progress | 2 |
| 🔴 To do | 6 |
| **Total planned** | **9** |

## IV.1 Web

| Module | Content | Pts | Status |
|---|---|---|---|
| **[Major] Framework front + back** | ✅ Backend: Axum (admin-server, game-server)<br>❌ Frontend: Leptos for login / profile / friends pages<br>⚠️ Counts as Major OR the two Minors, never both | 2 | 🔴 To do |
| **[Major] Real-time WebSockets** | ✅ Server: `/ws/game`, broadcast, heartbeat, reconnect (#41)<br>❌ Front client (game-front) | 2 | 🟡 In progress |
| **[Major] User interaction** | ✅ Chat: global + private (game-server lobby)<br>❌ Profile: view other users<br>❌ Friends: add / remove / list | 2 | 🔴 To do |
| **[Major] Public API** | ✅ Rate limit (login/register only)<br>❌ API key<br>❌ Docs<br>❌ 5+ endpoints incl. GET/POST/PUT/DELETE | 2 | 🔴 To do (team to confirm) |
| [Minor] ORM | sqlx is not an ORM | 1 | ⚪ Not doing |
| [Minor] Notifications | — | 1 | ⚪ Not doing |