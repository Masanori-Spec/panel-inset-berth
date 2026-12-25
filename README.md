# PanelInsetBerth

[配布ZIPをダウンロード](./PanelInsetBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

Offline Godot StyleBoxFlat border-profile consolidation while keeping content insets.

A negative content margin is automatic: its effective value falls back to the style's border thickness. Changing only the border of a panel can unexpectedly change child layout. PanelInsetBerth chooses from designer-approved four-side border profiles, and adjusts raw content-margin properties so that every declared effective side inset stays exactly the same. Locks retain exact raw border or content values, including automatic state. It also keeps each outer expand margin fixed. A global explicit-margin budget limits how many nonautomatic sides remain. Optional nominal straight-side clearance rejects a new border that would extend past the content inset after outward expansion. This is a style-maintenance tool, not a pixel-identical redesign.

## Start
Python 3.10+, standard library; Godot 4.x for the exported project (verified on 4.8 stable). No network, API, account or paid dependency.
1. Copy examples/studio.json and manually describe your variants. Existing project scanning and in-place editing are deliberately excluded.
2. Arrays are left, top, right, bottom. border values are integer pixels (0–24). content values are integer **quarter-pixel ticks** (0–128), except -1 explicitly means Godot's automatic -1.0. expand values are quarter-pixel ticks (0–96). Example: 12 ticks = 3 px. lock_border and lock_content are four Booleans. allowed identifies approved profiles for that variant. Positive weights are per changed side. Choose caps for number of profiles and number of explicit content sides across all variants. Set require_clearance if the nominal straight border must not enter content. Confirm the declarations with confirmed=true.
3. Plan: python panel_inset_berth.py plan your.json report.json
4. Review READY or HOLD. READY lists chosen profile IDs, each before/after effective and raw result, nominal clearance, naive border-only regression, weighted changes and counts. HOLD means infeasible or not confirmed; no project can be exported. Exact objective: fewest distinct profiles, then minimum weighted changes, then fewest explicit sides, then deterministic tuple of original profile index and raw content values.
5. Export new project: python panel_inset_berth.py export your.json report.json proof-project
6. Open proof-project/project.godot in Godot and run F5 to see the original and migrated style gallery. Each before/after .tres is in styles/. Copy or inspect the desired new resources in your own authorized local project after reviewing visual changes. Export recomputes and compares the report, refuses existing destination folders, and creates a fresh project only. It does not patch your live project. For headless proof run with -- --report=/absolute/path.json; the gallery opens without the flag.

## Scope
1–8 distinct approved profiles, 1–12 manually declared variants, rectangular StyleBoxFlat (no rounded corners, shadows, skew, transparency blending, arbitrary inherited theme resource edits or texture styles). Automatic content uses exactly -1; explicit current insets may be fractional multiples of a quarter pixel. Border/expand settings are separate: expansion affects the drawn box, not logical click or content geometry. Clearances are a **nominal straight-edge arithmetic bound**: effective inset + expand margin - new border thickness >= 0. Tiny boxes, native border adaptation, antialiasing, transformed coordinates, clipping, hit-testing, all widget states, screenshot rendering, or arbitrary scenes are not guaranteed. The engine proof checks selected layout values in native PanelContainer and Button cases; it intentionally does not claim border appearance is unchanged or viewport/GPU pixel equivalence. The exported resources are independent copies, not shared/live-linked profiles.

## Package
Solver and exporter, three ready example Godot projects, six specs/reports with HOLD examples, independent oracle, native verification and CLI tests, English/Japanese instructions, METHODS/VERIFICATION and overview PDF. MIT code and synthetic example resources.
