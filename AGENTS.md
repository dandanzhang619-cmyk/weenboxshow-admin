# AGENTS.md

This file gives future coding agents and developers the project context needed to work safely on the WeenBox Show admin prototype.

## Project Summary

This repository contains the WeenBox Show internal operations admin prototype.

Current source:

- `index.html` is the active single-file static prototype.
- `handoff/source/index.html` is the development handoff copy.
- `handoff/README.md` explains the handoff package for engineering.
- `docs/superpowers/specs/2026-06-11-weenboxshow-internal-admin-design.md` is the main internal admin design spec.
- `ai_memory/` stores durable project memory and business decisions.

The project is currently a static HTML/CSS/JavaScript prototype. There is no real backend, build system, authentication, database, or API integration yet.

## Product Boundary

WeenBox Show and WeenBox are independent systems. Do not mix their accounts, orders, subscriptions, product capabilities, or business rules.

There are two concepts in the project history:

- Enterprise customer subscription portal: customer-facing website for viewing subscription, validity, renewal, upgrade, and end-of-term cancellation.
- Internal operations admin: company-facing admin console for managing customers, orders, pricing, accounts, logs, and agent-channel planning.

The active `index.html` currently represents the internal operations admin console.

## Current Internal Admin Modules

The active prototype contains:

1. Data dashboard
2. Customer management
3. Order management
4. Pricing plans
5. Account permissions
6. Operation logs
7. Agent management, currently reserved/planned

## Current Role Rules

Use these latest role rules when editing the admin console. They supersede older notes in project memory that mention administrator order approval.

### Admin

- Can view global operations data.
- Can manage pricing plans.
- Can manage internal accounts and permissions.
- Can view operation logs and agent management planning.
- Does not own order approval in the latest version.

### Sales

- Can view only their own sales dashboard data.
- Can view only their own customers.
- Can view only their own orders.
- Can backfill offline sales orders.
- Cannot approve orders.
- Cannot edit pricing, accounts, logs, or agent management.

### Finance

- Can view dashboard, order management, and operation logs.
- Owns order approval.
- Pending orders must be approved by Finance before they become effective.
- In Finance view, pending orders show `审核`.
- In Admin and Sales views, the same order action should be read-only detail viewing.

## Current Order Rules

- Early sales motion is offline sales first.
- Sales closes a deal offline, then backfills the order in the internal admin.
- Backfilled orders enter pending audit status.
- Finance reviews and approves or rejects pending orders.
- Approved orders become effective and open/update the customer's package.
- Finance approval or rejection must notify the original sales owner of the order.
- Finance approval generates authorization codes based on plugin count: one WeenBox Show plugin gets one authorization code, so multiple plugins generate multiple authorization codes.
- Rejected orders do not generate authorization codes.
- One customer keeps only one current order.
- New purchase, renewal, upgrade, and expansion update the customer's current order configuration instead of creating multiple parallel active orders.
- One protected system or server requires one WeenBox Show plugin.
- Multiple protected objects require multiple plugins.
- Manual transaction price is entered by Sales during backfill.
- Backend order calculation should be authoritative once APIs exist.

## Pricing Rules

Current plan labels:

- 普通版
- 企业版
- 自定义版

The main pricing distinction is plugin count, not fundamentally different protection capabilities.

Custom plan pricing can show a reference quote in the admin UI, but actual deal amount comes from the manually backfilled order.

## Agent Channel Rules

Agent/partner management is reserved for later.

Current assumptions:

- Agent channel is an external source, not an internal user role.
- Future agent platform should be independent from this internal admin account system.
- Internal admin may show agent source, agent organization, cooperation mode, performance, and settlement planning.
- Do not implement real agent login, agent pricing, commission calculation, or settlement unless explicitly requested.

## UI And Style Rules

The internal admin uses:

- Dark left sidebar
- Light gray/white workspace
- Pale purple brand accent
- Rounded cards
- Soft shadows
- High-readable table text
- restrained motion

Prefer updating existing CSS variables and component styles in `index.html` instead of adding unrelated visual systems.

Avoid adding heavy visual sections that do not serve internal operations. The user has repeatedly asked to remove unnecessary explanatory blocks.

## Repository Layout

```text
.
  index.html                         # active static prototype
  AGENTS.md                          # this file
  ai_memory/                         # durable product and project memory
  docs/superpowers/specs/            # design specs
  handoff/                           # package prepared for developers
  .gitignore                         # ignores generated previews, zips, env, build outputs
  .gitattributes                     # line-ending rules
```

Generated screenshots and zip files are intentionally ignored by Git.

## Development Handoff

For development handoff, use:

- `handoff/README.md`
- `handoff/docs/DEVELOPMENT_NOTES.md`
- `handoff/docs/API_TODO.md`
- `handoff/docs/DATA_MODEL_DRAFT.md`
- `handoff/source/index.html`

If `index.html` changes, sync the latest version into `handoff/source/index.html` before handing off again.

## Editing Guidelines

- Keep edits scoped.
- Preserve the current single-file prototype unless the user explicitly asks to scaffold a real frontend app.
- Use `apply_patch` for manual edits.
- Do not remove user-created files or generated assets unless explicitly requested.
- Do not reintroduce removed blocks such as order-flow explanation cards unless the user asks.
- Keep Chinese business labels consistent with the latest UI.
- When changing role permissions, update `ai_memory/business_rules.md` and `ai_memory/project_state.md`.
- When changing handoff expectations, update files under `handoff/docs/`.

## Verification

At minimum after editing `index.html`, run:

```bash
node -e "const fs=require('fs'),vm=require('vm');const h=fs.readFileSync('index.html','utf8');const m=h.match(/<script>([\s\S]*?)<\/script>/);if(m)new vm.Script(m[1]);console.log('JavaScript syntax OK')"
```

If working on the handoff copy, also check:

```bash
node -e "const fs=require('fs'),vm=require('vm');const h=fs.readFileSync('handoff/source/index.html','utf8');const m=h.match(/<script>([\s\S]*?)<\/script>/);if(m)new vm.Script(m[1]);console.log('handoff source JavaScript syntax OK')"
```

Browser automation may be unreliable in the current Windows sandbox. If screenshot validation fails because Chrome debugging hangs, record that limitation and rely on static syntax/structure checks plus manual browser refresh.

## Git Notes

The repository uses `main`.

Ignored by design:

- `*-preview.png`
- `*.zip`
- `.env*`
- `node_modules/`
- `dist/`
- `build/`
- `coverage/`

Because the repository may be marked as a different owner in this environment, Git commands may require:

```bash
git -c safe.directory='C:/Users/000/Documents/后台管理' status
```

Commit source and docs, not generated screenshots or zip handoff archives.

## Known Memory Caveat

Some older memory entries mention admin order approval or old online-purchase flows. Treat the latest explicit user instruction and this file as higher priority:

- Sales owns only their own data and order backfill.
- Finance owns order approval.
- Admin manages configuration and internal operations, but does not approve orders.
