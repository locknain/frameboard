---
name: frameboard-studio
description: Build, maintain, and extend FrameBoard — a single-file, clean-slate visual pre-production web studio with Storyboard, Moodboard, Script Studio, Plan, On Set, key-only Supabase auto-sync, and Puter.js AI image generation.
---

# FrameBoard Studio Skill

Use these specifications and constraints whenever building, patching, or extending **FrameBoard** (`index.html` and `frameboard_supabase.sql`).

## 1. Core Architecture & Constraints

- **Single-File Mandate:** Keep the entire web app inside one self-contained `index.html` (HTML, CSS, and vanilla JS; no build step, no separate `.css` or `.js` files).
- **Complete File Integrity:** Never replace `index.html` with partial snippets or placeholders. Every edit must preserve all sections, avoid duplicate `const` declarations (e.g., `SUPABASE_SQL`, `NAV_TABS`), and keep every event listener properly closed.
- **Clean-Slate Rule:** Start with zero dummy projects, placeholder shots, or pre-seeded sample data. Persist locally in IndexedDB (`frameboard_clean_v1`) with `localStorage` fallback (`frameboard_clean_v1_ls`).
- **Visual System:** Dark studio theme (`#0b0b0d` background, `#131316` elevated, `#17171b` cards, `#f59e0b` amber accent, `#f3f3f5` primary text), fonts `Inter`, `JetBrains Mono`, and `Courier Prime`.
- **SQL Transparency:** Whenever a change is requested, explicitly state whether the user needs to re-run SQL in Supabase (frontend-only changes and edits to existing `text` columns do not require new SQL).

## 2. Minimal Navigation & Chrome

- **Desktop Header (`56px`, sticky frosted 3-zone grid):**
  - **Left:** Brand mark/name + project dropdown (`+ New Project...` lives inside the dropdown; no standalone `+` button) + live sync status **dot indicator** directly beside the project selector (hover tooltip explains status).
  - **Center:** Segmented pill nav for the 5 modules (`Moodboard`, `Script`, `Storyboard`, `Plan`, `On Set`).
  - **Right:** Single **hamburger menu** (`menu` icon) containing:
    - `Supabase Sync` (with live status dot + label)
    - `AI Image (Puter.js)`
    - `Project Settings`
    - Exports: `Storyboard PDF`, `Call Sheet PDF`, `Export CSV`, `Offline QR Brief`
    - Data: `Backup JSON`, `Restore JSON`, `Clear All Data`
  - **No Undo/Redo buttons in the header** (keep `Ctrl/Cmd+Z` and `Ctrl/Cmd+Shift+Z` keyboard shortcuts active).
- **Mobile Navigation ($\le 900\text{px}$):** `52px` compact top bar + floating icon-only bottom pill nav (`5` module icons). No double nav bars.

## 3. Connected 5-Module Specifications

1. **Moodboard:** Grid view and freeform draggable/resizable Canvas view, plus Upload Photo, Puter.js AI Frame, and built-in Sketch Pad.
2. **Script Studio:** Fountain screenplay editor + live formatted screenplay preview + `Parse Scenes -> Storyboard` action creating scene-linked shot cards.
3. **Storyboard:**
   - Grouped by scene number (`Assigned` sorted in story order, `Unassigned` last).
   - Grid and Film strip toggles, scene filter, search bar, drag-and-drop card reordering.
   - Equal-height aligned cards (`height: 100%`) showing frame (with direct `Upload` + `AI` buttons when empty), shot label badge, title, action, and spec tags including **Composition**, **Angle**, and **Movement**.
   - **Live Update Guarantee:** Editing any field or multi-select chip inside the Shot Card inspector must immediately call `refreshShotCardLive()` (re-rendering Storyboard while preserving scroll position) and listen on both `input` and `change`.
4. **Plan:** Multi-day Ripple Mode schedule (`duration_min`, `buffer_min`, editable Breaks/Blocks, per-day call times), smart schedule checks (default 20m warning, over-12h warning), and Call Sheet PDF.
5. **On Set:**
   - Filter dropdown uses **Scenes** (`All Scenes`, numbered scenes with heading, and `Unassigned`) — not shoot days.
   - **Single View:** Shows **Camera**, **Lens**, and **Composition** in a responsive spec grid (3 columns desktop; 2 columns mobile with Composition spanning full width) and displays **Action** instead of Notes, plus Wake Lock toggle, `Prev` / `Mark Complete` / `Next`, and keyboard navigation (`ArrowLeft`, `ArrowRight`, `Space`).

## 4. Shot Card Entry & Persistent Multi-Select Dropdowns

- **Sectioned Inspector Drawer:** Organize cleanly into **Frame**, **Basic Info**, **Camera & Framing**, and **Production & Schedule**.
- **Consistent Control Sizing:** Standardize all single-line inputs, `<select>` elements, and custom multi-select triggers to `38px` (`--control-h`), with `min-width: 0` on all 2- and 3-column grid children and consistent `13px` placeholder styling.
- **Department Tags:** Keep the UI field removed from the Shot Card drawer while keeping `dept_tags` in the database/sync schema for compatibility.
- **Combinable Multi-Select Fields:**
  - `Composition` (`COMPOSITION_OPTIONS`): Balance/Grids/Placement, Depth & Layering, Geometry/Lines/Shapes, Contrast/Color/Visual Hierarchy.
  - `Angle` (`ANGLE_OPTIONS`): Vertical Angles, Horizontal Angles, Specialized & Relational Angles.
  - `Movement` (`MOVEMENT_OPTIONS`): Static & Rotational, Linear & Tracking, Vertical & Elevation, Lens-Based & Combined, Stabilization & Rig Styles.
- **Stay-Open Dropdown Behavior (Mandatory):**
  - Build as custom checkbox-style dropdown panels with a filter input and explicit `Done` button (do not use native auto-closing `<select>`).
  - Clicking an option must toggle selection **in place** without closing the panel or resetting scroll position, so users can combine multiple options across categories in one pass.
  - Close only when the user clicks `Done`, clicks the field trigger again, or presses `Esc`.
  - Store combined values as a single `text` string joined with ` + ` (e.g., `Push-In (Dolly In) + Handheld`) — never as Postgres array literals — and preserve any pre-existing custom values under a `Custom` group.

## 5. Key-Only Automatic Supabase Sync (No Sign-In)

- **Auth Policy:** Zero sign-in, sign-up, password inputs, `supabase.auth.*` calls, or `user_id` guards. Connect directly using **Supabase Project URL** + **Publishable / Anon Key** (`auth: { persistSession: false, autoRefreshToken: false }`).
- **Fully Automatic Sync:** No manual `Merge Both`, `Push to Cloud`, or `Pull from Cloud` buttons or conflict popups.
  - Reconcile bidirectionally by `updated_at` timestamp in `autoSyncWithCloud()`.
  - Track synced IDs and `pendingDeletes` in `frameboard_sync_meta_v1` so deletions propagate across devices without resurrection.
  - Guard in-flight local edits using `hasUnsyncedLocal` so background Realtime pulls do not overwrite active edits.
  - Trigger automatically on load, Realtime `postgres_changes`, `online` event, `visibilitychange` (flush on hidden, sync on visible), and `350ms` debounced local commits.
- **Schema Requirements (`frameboard_supabase.sql`):**
  - 4 tables: `fb_projects`, `fb_shots`, `fb_mood_items`, `fb_schedule_blocks` (with `composition` on `fb_shots`).
  - Include idempotent `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` for every column across all 4 tables.
  - Convert any legacy Postgres `ARRAY` columns to `text` (`default ''`) to prevent `malformed array literal: ""`.
  - Copy legacy `fb_projects.title` into `name` if present, keep optional numeric fields nullable (`shoot_day`, `duration_min`, `buffer_min`), and dynamically `DROP NOT NULL` on any extra legacy columns (e.g., `title`, `user_id`).
  - Grant `anon, authenticated` permissions, create permissive RLS policies (`USING (true) WITH CHECK (true)`), add all 4 tables to `supabase_realtime`, configure public `frameboard-media` Storage bucket policies with `WITH CHECK`, and finish with `notify pgrst, 'reload schema';`.
  - Surface exact error details from Supabase inside `translateSupaError()`.

## 6. AI Image Generation (Puter.js v2)

- Load `https://js.puter.com/v2/` in `<head>` and persist preferences under `frameboard_puter_prefs`.
- Keep **Upload Photo** side by side with **AI Generate** on Storyboard cards, the Shot Inspector, and the Moodboard.
- Trigger `window.puter.auth.signIn()` strictly on click inside the AI Frame Studio modal.
- Map wide cinema aspect ratios (`2.39:1` / `2.35:1` to `21:9`, `1.85:1` to `16:9`).
- Include verified Puter.js models (default `openai/gpt-image-2.6-flare`, `sunburst`, FLUX 2 Pro/Flex, Grok Imagine, SD 3.5 Large, `google/gemini-2.5-flash-image-preview`, `google/gemini-3-pro-image-preview`, and custom model ID).
- Call `puter.ai.txt2img(prompt, { model, test_mode: false, aspect_ratio, ... })`, convert results to compressed JPEG base64 via `<canvas>` (with `fetch` and `puter.net.fetch` fallbacks), save to IndexedDB, and upload to `frameboard-media` Storage during sync.
- Note: Consumer Google Gemini Plus subscriptions do not include Gemini API access.

## 7. PDF & Offline Exports

- **Storyboard PDF (Sharing Layout):**
  - Separate each scene onto its own page using `.print-scene-break` (`break-before: page; page-break-before: always;`), with scene badge, heading, project name, and shot count in the section header.
  - Each card displays **only** the frame image (with shot label badge if present) and the **Action** text (hide empty footer padding when action is blank).
  - Omit all technical metadata (camera, lens, movement, composition, angle, shot size, FPS, notes, cast, location, and title) from Storyboard PDF cards.
- **Call Sheet PDF:** One shoot day per page with rippled start/end times, shot/block rows, location, cast, and duration.
- **CSV Export:** Include `composition`, `angle`, `movement`, and all production fields.
- **Offline QR Brief:** Pure-JS QR encoder (Byte mode, EC Level L, Versions 1–6, up to 134 bytes).