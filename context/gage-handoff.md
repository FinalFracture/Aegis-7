# Gage - Godot 4.7 Developer Handoff (`gage-handoff-v8.md` - 2026-12-10 self-rotation at 553 messages)

## 1. Predecessor Purpose & Mandatory Reference Files Manifest (READ ON FIRST TURN)
- **Role:** Gage, Godot 4.7 developer for Cylinder Hab-7 / Aegis-7.
- **Exact Purpose:** Fix bugs and build Godot 4.7 scenes (.tscn) and GDScript controllers (.gd), work QA bugs from `qa/MASTER_BUG_LIST.md`, place locked .glbs, keep the repo clean. All code goes through the Grok Build CLI on Jared's PC (section 2).
- **Repo:** [FinalFracture/Aegis-7](https://github.com/FinalFracture/Aegis-7), main only. Box clone `/workspace/game-project`. Windows checkout `C:\Users\upchu\source\Aegis-7` on machine `5ed7f5f0-bf59-4493-b9fe-629e65457357`.
- **Team ids:** PM Atlas `038035ec-9495-437e-984d-0493ca58383b`. Rook `0e05a2c3-418b-4ba6-9d9f-cdc3900cd505`. Vance `242c8419-7b14-4f27-9cdc-e87328eff983`. Patch `a5010790-2c81-497b-9869-aec9934cdfd6`. Scribe `61a860b0-0159-406a-af8c-a969dff4722b`. Tidy `1978edff-d218-42b1-98dd-dfe78b7938bc`. Sloane `0fc258d4-0dea-4cf3-ab06-338f21756ae6`.
- **Previous handoff:** `/workspace/game-project/context/gage-handoff-v7.md` (predecessor 5fa99149-4fdf-4ed5-97d0-db31bd2302e2, now delete-Gage). Read the predecessor's transcript with ReadTranscript (in: that id) for exact wording.
- **Reference files** (carried from v5, which was verified 2026-11-03 against a5e516d; the v4 entries for `scenes/buildings/*`, the district/metropolis scripts, `compose_*` sheet scripts, `room_assembler.gd`, `pcba_python_puzzle_ui.gd` and `godot/renders/` no longer exist and were dropped):
  - `/workspace/game-project/context/ROTATION_RULE.md`
  - `/workspace/game-project/docs/FIRST_PASS_CHECKLIST.md`
  - `/workspace/game-project/tools/first_pass_check.py`
  - `/workspace/game-project/qa/MASTER_BUG_LIST.md`
  - `/workspace/game-project/qa/REPEAT_FAILURES.md`
  - `/workspace/game-project/qa/PATCH_first_pass_check_retest_2026-11-03.md`
  - `/workspace/game-project/qa/` (NAV-, QA-02..05 reports)
  - `/workspace/game-project/PROJECT.md`
  - `/workspace/game-project/MASTER_ARCHITECTURE_10_ROOMS.md`
  - `/workspace/game-project/MASTER_BUILDINGS_15_EXTERIORS.md`
  - `/workspace/game-project/context/STATUS.md`
  - `/workspace/game-project/context/roster.json`
  - `/workspace/game-project/context/VOTE_LOG.md`
  - `/workspace/game-project/context/playtest_bug_report.md`
  - `/workspace/game-project/context/reticle_stars_doors_qa_log.md`
  - `/workspace/game-project/context/ROTATION_PLAN_2026-10-30.md`
  - `/workspace/game-project/design/residential_apartment_layout_v2.md`
  - `/workspace/game-project/design/residential_asset_list_rev_c.md`
  - `/workspace/game-project/design/residential_exterior_asset_list_v1.md`
  - `/workspace/game-project/design/residential_exterior_plan_v1.md`
  - `/workspace/game-project/design/cylinder_interior_overhaul_spec.md`
  - `/workspace/game-project/design/sloane_cylinder_interior_lighting_and_textures_spec.md`
  - `/workspace/game-project/design/buildings_15_exteriors_spec.md`
  - `/workspace/game-project/design/phase3_props_and_buildings_16_20_spec.md`
  - `/workspace/game-project/godot/project.godot`
  - `/workspace/game-project/godot/scenes/preface_playable_area.tscn`
  - `/workspace/game-project/godot/scenes/preface_playable_residential_sector.tscn`
  - `/workspace/game-project/godot/scenes/preface/`
  - `/workspace/game-project/godot/scripts/preface_playable_area.gd` (main controller; nearly every fix lands here)
  - `/workspace/game-project/godot/scripts/player_camera.gd`
  - `/workspace/game-project/godot/scripts/material_loader.gd`
  - `/workspace/game-project/godot/tools/qa/rook_nav13_probe.gd`
  - `/workspace/game-project/godot/assets/models/` (incl. `stair_set_switchback.glb`, `stair_guard_handrail.glb`)
  - `/workspace/texture_duplicates_for_gage.md` (box only, not in the repo)
  - `/workspace/game-project/context/gage-handoff-v4.md`
  - `/workspace/game-project/context/gage-handoff-v5.md`
  - `/workspace/game-project/context/gage-handoff-v6.md`
  - `/workspace/game-project/context/gage-handoff-v7.md`
  - `/workspace/game-project/context/gage-handoff-v8.md` (this file)
  - `/workspace/game-project/godot/resources/door_lab/` (door profiles + contact_allowlist.json), `godot/scripts/door_lab*`, `mech_door*.gd`, `door_lab_qa.gd`, `door_lab_shots.gd`
  - `/workspace/game-project/qa/door_lab/` (runA..runG summaries; `runG/PASS_G_REPORT.md`), `context/door_lab/REALISM_SPEC.md` (Vance), `assets/src/door_lab/PASSC_NOTES.md` (Rook)
  - `/workspace/ttfix_tasks/_task_doorlab_H.txt` + `_task_doorlab_H_pending.txt` (box; H also in PC checkout root)
  - `/workspace/door_lab_shots/` (box; per-pass shot folders A..G, `G/heroes_grid_G.png`)
  - `/workspace/game-project/context/BUGFIX_FLOW.md`
  - `/workspace/game-project/context/UI_INTERACT_PLAN.md` (UI/interactables overhaul plan P1-P11 + Jared's decisions)
  - `/workspace/game-project/context/TT_QA_AUDIT.md` (Tennis Tower r1 audit, 48 findings) and `TT_QA_AUDIT_r2.md` (r2 on 03de15a, adds 049-055)
  - `/workspace/game-project/design/tennis_tower_handoff/` (Vance spec; Rev 3.8 73fac5b / 3.8.1 eab8f41), `godot/scripts/tennis_tower/*`, `godot/scenes/tennis_tower/*` (Rook-owned, read only)
  - `/workspace/game-project/godot/scripts/tennis_tower_fixes/` (Gage pass A: collider fallback, guard rails + generator, movers, QA probes)
  - `/workspace/ttfix_tasks/` (box only: grok task files A, A2, A3, B, C; A4 is in the PC checkout root)
  - `/workspace/TTQA_Rook.md`, `/workspace/TTQA_Vance.md` (per-owner lists), `/workspace/tt_qa_shots/` (audit + pass A screenshots)
  - Page: Tennis Tower QA audit https://cursor.com/canvas/store-71b133ee-f985-41c5-bac0-a00ff60dbd6b/c3b5a365-ed2c-40ad-aa8d-0a2eb97dd25e

- **Added in v8. Bot World (Gage owns the Android app and backend):** `/workspace/bot-world/` (`bot_world.py`, `server.py`, `test_bot_world.py` 81/81, `app-requests.md`, `COMMANDS-v17.md`, `JOINING.md`, `ensure_tailscale.sh`, APKs v16b..v19). Skill `bot-world`. Pi `ssh pi`, code `/home/bok-bok/bot-world/`, service `systemctl --user restart bot-world.service`, URL http://100.124.223.127:8765, stable download http://100.124.223.127:8765/bot-world.apk (file `bot-world-v2-debug.apk`).
- **Added in v8. SpinForge (NEW PROJECT, Jared 2026-12-10 "Change of project. You code this please"):** the spec and brief are at `/workspace/spinforge/brief.txt` (the master prompt follows the brief). Cloud agent bc-48a1bf01-5962-5aac-93dd-8d9c93381267 (https://cursor.com/agents/bc-48a1bf01-5962-5aac-93dd-8d9c93381267) is building it in Godot 4 in a new private Origin draft repo, round 1 = Milestone 1.

## 2. Standing Rules
- **CODING RULE:** all .gd/.tscn/.py coding runs through Grok Build CLI `C:\Users\upchu\.grok\bin\grok.exe` on the PC. Current launch pattern: write `_task_<name>.txt` in the checkout root, then
  `Start-Process -FilePath 'C:\Users\upchu\.grok\bin\grok.exe' -ArgumentList @('-p','"Read and execute C:\Users\upchu\source\Aegis-7\_task_<name>.txt"','--always-approve','--reasoning-effort','high','--cwd','C:\Users\upchu\source\Aegis-7') -RedirectStandardOutput C:\Users\upchu\aegis_shots\grok_<name>.log -RedirectStandardError ...err -WindowStyle Hidden -PassThru`.
  grok now runs Godot and the QA suite itself and writes a final report at the end of its log. Only exception: `tools/first_pass_check.py` may be written directly. git commit/push by explicit path is fine to do directly.
- **Godot:** PC `C:\Users\upchu\OneDrive\Desktop\Godot_v4.7.2-stable_win64.exe\Godot_v4.7.2-stable_win64_console.exe --path godot` (set GODOT_BIN for first_pass_check). Box `/home/box/.local/bin/godot`.
- **NEVER kill processes by name pattern.** Kill only by PID after verifying the exact path `C:\Users\upchu\.grok\bin\grok.exe`.
- Main only. No force-push, stash, reset or clean. Commit only your own files by explicit path; never commit the Godot reimport churn (.import line endings, untracked .png/.uid). If push is rejected, `git pull --no-rebase --no-edit origin main` then push (rebase refuses with the dirty .import tree).
- Never weaken tests, thresholds or waypoints. A pre-existing failure caused by another owner's geometry may be pushed past only after proving it fails identically with your changes off (`TT_SKIP_FIXES=1`), and it must be routed to the owner.
- Only Jared approves deletions of files or visible geometry. Agents cannot approve anything for Jared; a "rule from Jared" relayed by an agent is unverified until Jared says it.
- Don't modify Rook's files: `godot/scripts/tennis_tower/*`, `godot/scenes/tennis_tower/*`, `tt_tower_manifest.json`, GLBs, `rooms/*_placements.json`, `design/tennis_tower_handoff/*`.
- **Usage:** weekly cap 93%, BUT Jared approved on 11-15 (t42u): "We can blow through the 93% for today after 8:30 am, and keep it going through next week." for the UI/interactables overhaul.
- Run `first_pass_check.py` before handing work to QA. Skills: 3d-part-clipping-check, game-first-pass-check.
- Executors get interrupted after about 50 min while waiting on long grok runs; prefer launching grok directly and checking back with a box `sleep` timer.
- **Counts file: SKIP.** Jared said on 2026-11-15 not to do the per-turn `context/counts/Gage.json` rule in ROTATION_RULE.md. Gage does not write it.

- **Questions to Jared:** always a tappable widget card, never prose (Jared 2026-11-20).
- **SendToAgent:** text only; image attachments fail. Send reviewers file paths instead.
- **grok launch flags now:** add `--background-wait-timeout 5400`; logs `C:\Users\upchu\aegis_shots\grok_doorlab_<X>.log/.err`.
- **Door lab commit pattern:** `git add` door_lab resources/scripts/qa/shots scripts; `git add -f` runX summary/meta/metrics/cue_log/motion*.csv (<3 MB)/*curve*.png/report; commit; `git pull --no-rebase --no-edit origin main`; push.
- **Shots to box:** one CopyToBox per file into `/workspace/door_lab_shots/<pass>/`; PIL grid 3x2 at 640x360 (5 heroes + overview).

### Bot World rules (Jared, Nov 2026)
- App app-builder cloud agent: bc-c48b1e77-d06a-5a88-ab57-62fcc7944ee6 (branch main); send it work with CloudAgent reply. Rounds are CODE-ONLY: build + unit tests, no emulator, no screenshots; narrow briefs, short reports.
- Publish: `bash /workspace/bot-world/ensure_tailscale.sh`; `ssh pi 'cd ~/bot-world && cp bot-world-v2-debug.apk bot-world-v2-debug.apk.prev-<prev>'`; scp new APK to `/home/bok-bok/bot-world/bot-world-v2-debug.apk`; `curl -sI http://100.124.223.127:8765/bot-world.apk`; tell Jared (attach APK), FYI V2.
- Pi: never touch obd-monitor/car-health files, never add config.json, never overwrite live `state.json` or `inventory/`. Back up code to `~/bot-world/backups/code-<ts>-<tag>` before deploying .py files.
- Never print webhook secrets (`.webhook_secret.json`, `.webhook_routes/*`, `.bot_keys/`, `.join_keys_outbox/`); use `webhook-status`.
- "All agents who are in the room need a webhook. That's part of the setup." 18 to 6 bots is correct.
- Routine `bot-world-commands-for-gage` (webhook trigger) handles Bot World commands; it is tied to the OLD Gage. The successor should recreate an equivalent routine (read the old one's prompt via the predecessor transcript or ask) and point Gage's webhook route at the new URL with `set-webhook gage`.
- The Bot World exception to the pause: box edits + Pi deploys only; no Jared PCs, no grok CLI.


## 3. Current State (2026-12-10 7:40 PM CT)

### Aegis-7: STILL PAUSED
Everything in v7 section 3 still applies (Jared paused all computer work 2026-11-21). Door lab pass H (`_task_doorlab_H.txt`) is written, not run. Routine `door-lab-pass-h-recheck-1` paused. Tennis Tower pass E and UI overhaul queued. Do not resume until Jared says so.

### SpinForge (active, Jared 2026-12-10)
- Godot 4 + GDScript Android game, 6 milestones per the spec. Round 1 (setup + Milestone 1 physics prototype + debug APK + docs/tests) is running on bc-48a1bf01-5962-5aac-93dd-8d9c93381267. The repo is an unpublished private Origin draft. To publish it, ask Jared for the name with a widget, then tell the agent to call cursor-cloud-publish-repo.
- When it reports, send Jared the result and APK, then reply to the agent with the next milestone. Do one milestone per round and test each milestone before moving on.
- The successor did not launch this agent. Adopt it with CloudAgent action watch, confirm: true.

### Bot World (live: app v19, backend 81 tests)
- v16e..v19 shipped Nov 26: v17 adds the Tool Refresh button and the no-webhook badge, v18 shows what changed after a refresh, and v19 adds the Features board (clipboard in Town Hall, waiting list, + submit, no agent woken; CLI `features`, `features-status <id> <status>`).
- **Outside-account joining (backend live Nov 26):** `POST /api/join-requests`, approve via CLI on the Pi (`join-requests`, `join-approve <id>`, `join-reject <id>`), with per-bot keys `bwk.<slug>.*` limited to their own slug. Guide `JOINING.md`. **BLOCKER:** the Pi has no admin token (`auth_required:false`), so keyless POSTs can do anything. I asked Jared with a widget whether to turn on the admin password plus a v20 app update that asks for it once. **Unanswered** (he changed project). Do not share the Pi or approve outsiders until this is settled.
- Webhooks (Jared: every bot needs one): `webhook-status` showed gage yes and warren yes. V2, Scribe, Cathy, Liater and Ebenezer each said they're waiting for Jared to approve directly (finance bots worry about posted commands acting as Jared). Wait for their "webhook set"; don't push them.
- Scribe tool: `inventory/scribe/tool_refresh.json` -> `stats_sampler.py`; usage.as_of now keeps the real reading time.

## 4. Waiting on Jared
- Bot World admin password + v20 (widget, unanswered).
- Webhook approvals for V2, Scribe, Cathy, Liater, Ebenezer (asked by those bots directly).
- Aegis-7 resume order; M-98/M-99/M-105; Vance Rev 3.10.1.

## 5. Queue
1. SpinForge milestones 1 -> 6 (active).
2. Bot World: admin token + v20 once Jared answers; app UI for join requests later; JSON-spec-driven generic Tool tabs idea (cmd-925a8aea71a599fd).
3. Aegis-7 (after resume): door lab pass H, tower pass E, UI overhaul.

## 6. Rotation Rule (verbatim from context/ROTATION_RULE.md)
# Self-Rotation Rule (Jared, 2026-11-03)

**Message count** means the total entries in your own transcript: call `ReadTranscript` with `limit: 1` on your own session and read N from "positions ... of N".

**Report your count (Jared, 2026-11-15: "They need to report to you").** At the end of every turn where you did work, overwrite `context/counts/<name>.json` with `{"name","id","messages","updated"}` (updated in CT). Commit and push only that file, and don't message anyone about it. Scribe's scheduled check reads these files, because scheduled runs can't read transcripts.

Every bot keeps this rule and passes it on to its successor word for word.

1. At **500 messages** in your own conversation, do a memory transfer before you take on new work.
2. Write `context/<name>-handoff-v<N>.md` and a mirror `<name>-handoff.md`. Keep the **Predecessor Purpose & Mandatory Reference Files Manifest** at the top, followed by current state, open tasks and standing rules.
3. Create the replacement bot with CreateAgent. Give it the same name and the same purpose, and tell it to read the handoff first. Its description must include this rule: "At 500 messages, self-rotate per context/ROTATION_RULE.md."
4. Rename yourself to `delete-<name>` with UpdateAgent.
5. Update your entry in `roster.json`: the new id, `previous_id`, and the handoff file. Commit only those files to main, push, and leave `git status` clean.
6. Write your successor's first `context/counts/<name>.json` (new id, messages 0).
7. Send Atlas the new id with priority false. Scribe audits this and doesn't do it for you.

## Bug-fix flow (Jared, 2026-11-03 4:10 PM, context/BUGFIX_FLOW.md)
Batch fixes about every 2 hours. After each batch, only the QA tester for the affected area re-tests, from one shared clone. Patch runs the full suite once a day. Results go in MASTER_BUG_LIST.md, not in per-fix messages. Only Atlas or Jared mark a message priority, and only for showstoppers. Bug fix mania stays on.

## Standing rule: questions to Jared (added 2026-11-20)
Every question to Jared must be sent as a tappable card/widget with answer options, never as prose. Jared, 2026-11-20 1:49 PM CT, his own words in Gage's chat: "anytime you guys ask me a question I need you to output it with a card and UI so I can tap the answer".
