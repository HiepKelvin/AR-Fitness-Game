# RUNTAGON — Project collaboration rules

## Product goal
Original mobile AR fitness game for iOS and Android. Live camera background, virtual sci-fi combat assets and cooperative/competitive modes. Encourage safe real-world movement and report steps, distance, active time and clearly labeled estimated energy expenditure. Never require unsafe movement or playing near traffic. Use only opt-in virtual targets; school mode prioritizes robots and education.

## Design constraints
- Fixed geographic play boundary; no shrinking circle. Visible AR energy barrier and clear safety warnings.
- Shared inventory and fictional equipment catalog across training, solo, teams (1v1, 3v3, 5v5, 10v10, 20v20, FFA) and PvE.
- Original realistic tactical assets and minimal HUD over live camera; AR showroom and free virtual testing.
- Earth Defense: original giant XERON boss generates virtual robots; collect virtual materials to craft mini vehicles and summon assembled Titans. Separate operator and vehicle health; safe stationary remote-control mode.
- Keep existing RUNTAGON v6.3.1 web prototype as the baseline; do not rewrite it or commit new engine choices without owner approval. Native app architecture is a later decision.

## Working protocol
1. Owner: Hà Văn Hiệp. ChatGPT coordinates and reviews; Gemini/Antigravity implements or tests assigned tasks; Claude may join later.
2. GitHub is the source of truth. Before coding, read README, docs/GAME_DESIGN_DOCUMENT.md, docs/TECHNICAL_DESIGN_DOCUMENT.md and docs/ROADMAP.md once imported.
3. Work on an isolated branch per task. No concurrent edits to the same modules; do not merge into main without owner's review. Record scope, tests, changes, known limitations and handover notes in pull requests.
4. Never overwrite or delete existing working source without review. Do not invent test results or claim device verification without actual tests.
5. Do not commit secrets, personal data, local databases, node_modules or platform signing keys. Audit asset provenance/licenses before publication. Respect privacy and data minimization for camera, location and health/activity data.
6. Prioritize import, reproducible tests, and on-device shared AR verification before implementing advanced battle features.

## Current baseline
Uploaded archive: runtagon-v6.3.1.zip. Import is pending; no game code has been committed yet. The initial branch contains project coordination rules only.
