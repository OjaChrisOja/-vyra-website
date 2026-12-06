# E.X.I.T. – Backend implementation plan

## Current state
The Workspace preview is a static web application. Its interactive demonstration stores data in browser localStorage only. It has no server, user authentication, shared database, public messaging, or production moderation. Do not enter sensitive personal data.

## Production target
Use a managed backend (recommended candidate: Supabase or an equivalent service) with:
- managed PostgreSQL database;
- email/password or passwordless authentication with verified email;
- row-level security (RLS) on every user-owned table;
- server-side authorization for moderation and governance actions;
- private object storage with access policies;
- rate limiting, abuse reporting, audit logs, backups and deletion workflows;
- HTTPS-only deployment and secret management outside the repository.

## Proposed initial data model
- profiles: user_id (auth subject), display_name, visibility, created_at, updated_at
- conversations: id, created_by, visibility, created_at
- conversation_members: conversation_id, user_id, role, joined_at
- messages: id, conversation_id, sender_id, body, created_at, edited_at
- reports: id, reporter_id, target_type, target_id, reason, status, created_at
- core_checks: id, actor_id, proposal, result, ruleset_version, created_at
- governance_events: id, actor_id, event_type, summary, evidence_ref, created_at
- journal_entries: id, owner_id, title, body, created_at, updated_at

## Security gates before public launch
1. Create the backend project in the account controlled by the project owner.
2. Configure allowed origins, redirect URLs, email verification and recovery.
3. Apply database migrations and deny-by-default RLS policies.
4. Keep service-role keys exclusively in server-side secret storage. Never put them in HTML, JavaScript, GitHub, or a public Pages build.
5. Test cross-account data isolation, unauthenticated access, message membership, account deletion, export, abuse reports and rate limits.
6. Complete privacy notice, legal review, threat model and independent security review.
7. Deploy backend functions and frontend only after tests pass.

## Required owner setup
A real backend cannot be provisioned from this repository alone. The owner must create/authorize the hosting and database project and provide its public project URL and publishable/anon key through the hosting provider's secret/configuration interface. Never send a service-role key in chat or commit it to Git.
