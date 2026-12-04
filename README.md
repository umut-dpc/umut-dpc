### Supabase RLS & Storage Audit — Fixed-Price PR Fixes for Lovable & AI Apps *(PR-Only · Zero Live DB Access)*

I help indie founders building with **Lovable, Bolt, Replit, Cursor, and Claude Code** verify and harden multi-tenant Supabase SQL migrations on a clean Git branch—without handing over live database passwords or exposing customer PII.

#### Free Zero-Upload Diagnostic Tools
- **100% Browser-Local SQL Migration & Backup Checker:** [**https://umut-dpc.github.io/supabase-proof-demo/**](https://umut-dpc.github.io/supabase-proof-demo/) *(runs entirely in your browser — 0 bytes uploaded)*
- **Open-Source Real PostgreSQL (`PGlite`) Proof Harness:** [**umut-dpc/supabase-proof-demo**](https://github.com/umut-dpc/supabase-proof-demo) (`npm test` **8/8 passing**, `PROOF_OK=true` — demonstrates `crossTenant 1→0`, `rpcLeak 1→0`, `storageLeak 1→0`, webhook replay `2→1`, frontend secrets `3→0`, and Postgres + Storage SHA-256 restore `0/2 → 2/2`)

#### Fixed-Scope PR-Only Services *(Delivered on Clean Branches & Synthetic Fixtures Only)*
| Package | Turnaround | Deliverable |
| :--- | :---: | :--- |
| **Quick Migration & RLS Triage** | 48 hours | **$149** — Line-by-line review of migrations, `SECURITY DEFINER` RPCs, views, and storage policies + exact SQL fix diffs |
| **4-Pillar Launch & Recovery Proof PR** | 3–4 days | **$349** *(Starter Pilot)* — Multi-tenant RED→GREEN PostgreSQL test suite PR, webhook HMAC + key scan, staging DB+Storage SHA-256 restore drill & 1-page Verification Report |
| **Continuous PR & Recovery Guard** | Monthly | **$149/mo** — Automated RLS regression gate + weekly synthetic Postgres+Storage checksum log |

👉 [**Request a PR-Only Audit via GitHub Intake**](https://github.com/umut-dpc/supabase-proof-demo/issues/new?template=launch-proof-request.yml) *(never share live credentials or real user PII publicly)*

---
*Scope boundary: Reviews and PR test suites verify only the tested migrations/commit on synthetic fixtures; not a penetration test or legal compliance certification.*
