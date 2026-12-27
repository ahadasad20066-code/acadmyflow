# Project memory

## Product intent & audience

- Project: **attendance.flow** — attendance management web app (cloned from github.com/gymflowhqq-ctrl/attendance.flow).
- Core pages/features: attendance, students, classes & sections, fees, analytics, staff, reports, settings, login.
- Audience: staff/admins managing attendance and student records. Admin-only actions exist (e.g. delete); staff accounts have scoped permissions.
- Data model relationships: students have attendance marks, verifications, call jobs, and fee records; classes contain sections, attendance sessions, and fee records; staff have historical work records; attendance sessions track `submitted_by`; audit log is append-only and references actor ids.

## Brand personality & voice

- No explicit brand voice established yet.

## Visual design & UX direction

- React SPA (Vite + React) with multi-page layout; destructive actions styled red and disabled when not applicable (e.g. deleting own staff account).
- Deletion UX pattern (established): reusable confirmation dialog that names the record, states deletion is permanent, lists related-record warnings, shows server refusal errors inline in the dialog, and never deletes on error. Success feedback via toast; UI refreshes automatically after mutations.
- Deactivate is preferred as the softer alternative to delete for students in day-to-day use.

## Decisions, constraints & rationale

- Backend is Cloudflare (Worker + D1) and must remain so — no Supabase migration, no infrastructure changes. Data layer connects to the existing Cloudflare API.
- All delete endpoints are implemented in the Worker (admin-only, matching existing route style) as of this turn; frontend `DELETE /api/students/:id`, `/api/staff/:id`, `/api/classes/:id`, `/api/class-sections/:id`, `/api/fees/:id` all now have working backends.
- Deletion is dependency-aware and transactional (all-or-nothing; nothing deleted on error), with each delete writing to the append-only audit log:
  - Students: paid fee records block deletion (financial history); attendance marks, verifications, call jobs, unpaid fees removed with the student in one transaction; submitted attendance sessions never deleted.
  - Staff: refuses deleting own account and the last administrator; name is cleared from marks/verifications/payment verifications, submitted sessions are reassigned to the acting administrator, audit-log entries keep content (references nulled).
  - Classes/sections: refused with exact dependent counts while students, sessions, or fee records reference them (archive recommended); empty classes cascade their sections.
  - Fees: only unpaid records deletable; paid refused.
- Fee delete buttons remain hidden for paid records; server also refuses.
- Endpoints require Worker redeployment (`npm run deploy`, needs user's Cloudflare credentials) — preview delete calls will show connection errors until then. That terminal proxy error = deployed Worker unreachable, not a code bug.
- Type check and production build pass. Git unavailable in workspace; repo imported via zip extraction.

## Open questions & assumptions

- Authentication: login system exists; credential handling must stay in secure storage (no hard-coded secrets in code or memory).
- Unknown: full extent of server-side validation rules beyond those surfaced in delete dialogs.
- Confirm whether archive flows should be made more prominent, since the API recommends archiving over deleting active records.
- User still needs to redeploy the Worker for delete endpoints to take effect.