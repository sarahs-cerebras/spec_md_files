# Project Specification

## Overview
The Mentorship Platform connects mentors and mentees via a searchable directory, a rule‑based matching engine, and integrated real‑time communication. It must enable fast, transparent discovery and scheduling while remaining scalable and reliable.

## Goals
- Enable mentees to locate qualified mentors within seconds.
- Provide mentors a simple workflow to review requests and set availability.
- Ensure a transparent, fair matching process.
- Achieve **≥ 100 successful matches per month** after General Availability (GA).
- Maintain **99.5 % uptime** and **≤ 2 s search latency**.

## Non‑Goals
- Formal certification or accreditation of mentors.
- Hosting curriculum or course content.
- **TODO:** List additional out‑of‑scope items (e.g., payment processing, third‑party integrations, analytics beyond usage metrics).

## Users & Primary Use Cases
| Role | Primary Activities |
|------|--------------------|
| **Mentee** | Search mentors, send connection requests, chat, schedule meetings. |
| **Mentor** | Review requests, accept/decline, track mentee progress, set availability. |
| **Administrator** | Monitor platform health, moderate content, handle support tickets, review verification documents. |

### Example Flows
1. **Search & Request** – A mentee filters mentors, views a profile, and sends a request.
2. **Request Review** – A mentor accepts the request and schedules an introductory meeting.
3. **Admin Oversight** – An admin reviews dashboards, resolves abuse reports, and approves verification documents.

## Requirements
### Functional
- **Registration & Profiles** – Email/SSO sign‑up, role selection, required profile fields, and credential verification (student ID or faculty badge).
- **Search & Filters** – Keyword, expertise, availability, rating filters; pagination.
- **Matching Engine** – Rule‑based scoring on expertise, availability, and preferences; swipe‑style UI for expressing interest.
- **Messaging** – Real‑time chat with persistence.
- **Notifications** – Email and in‑app alerts for requests, messages, and admin actions.
- **Admin Dashboard** – User management, verification queue, analytics, audit logs.
- **Onboarding Flow** – Step‑wise wizard with progress indicator, tutorial, and confirmation email.
- **Verification & Drop‑off Mitigation** – Inline tips and optional “skip later” flag.
- **Calendar Integration** – TBD (Google Calendar, Outlook, or native scheduler). 
  - *Functional:* sync availability, propose times, send invites, update event status.
  - *Privacy:* explicit consent, minimal metadata, revocable access, GDPR‑compliant handling.
  - **TODO:** Finalize integration strategy, define API contracts, and detail UI/UX flows.
- **TODO:** Enumerate any additional functional features (e.g., reporting tools, user ratings).

### Non‑Functional
- **Scalability** – Support up to 10 k concurrent users; horizontal scaling of API and messaging services.
- **Performance** – Search ≤ 2 s; message delivery ≤ 500 ms.
- **Reliability** – 99.5 % SLA; automatic failover for DB & Redis.
- **Usability** – WCAG 2.1 AA compliance; mobile‑responsive UI.
- **Maintainability** – Modular codebase, documentation, CI/CD pipelines.
- **Security** – OWASP Top 10 mitigation, rate limiting, audit logging.
- **Compliance** – GDPR, CCPA readiness.
- **EU Data Residency** – **TODO:** Specify required data‑center locations, contractual clauses, and cross‑border transfer restrictions.
- **TODO:** Add other NFRs (e.g., localization, data‑retention policies).

## Architecture
### High‑Level Design
- **Frontend** – React SPA served via CDN.
- **API Layer** – Node.js/Express REST services.
- **Data Stores** – PostgreSQL (relational) + Redis (caching & message queue).
- **Real‑time** – WebSocket server for chat.
- **Observability** – Centralized logging (ELK), metrics (Prometheus), tracing (OpenTelemetry).
- **UI Component** – Reusable swipe‑card component.
- **Diagram** – **TODO:** Add architecture diagram reference (e.g., `assets/architecture.svg`).

### Core Services
1. **Web Application** – UI/UX.
2. **Auth Service** – JWT/OAuth authentication.
3. **Match Service** – Scoring algorithm, swipe handling.
4. **Messaging Service** – Real‑time chat.
5. **Notification Service** – Email & push.
6. **Admin Service** – Verification workflow, moderation, analytics.

### Data Flow Overview
1. User registers → Auth Service creates account.
2. Credential upload → Admin Service verifies → account activation.
3. Mentee searches → Match Service returns filtered results.
4. Swipe right → Match Service creates a pending *MatchRequest*.
5. Mentor accepts → Notification Service alerts mentee.
6. Chat messages → Messaging Service stores in Redis, persists to PostgreSQL.
7. Admin actions → Audited via Observability pipeline.

## API Reference (excerpt)
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/auth/register` | Register new user (payload: email, password, role, profile data). |
| `POST` | `/api/v1/auth/login` | Authenticate and receive JWT. |
| `GET`  | `/api/v1/mentors` | Search mentors (query: expertise, availability, page, size). |
| `POST` | `/api/v1/matches` | Submit a match request (payload: menteeId, mentorId). |
| `GET`  | `/api/v1/conversations` | Retrieve chat history for a user. |
| `POST` | `/api/v1/notifications` | Trigger a custom notification. |
| **TODO** | Add request/response schemas, error codes, pagination format. |

## Data Model (key entities)
- **User** – `id, name, email, role, createdAt, updatedAt`
- **MentorProfile** – `userId, expertise[], availability, rating`
- **MenteeProfile** – `userId, interests[], goals, preferredAttributes`
- **MatchRequest** – `id, menteeId, mentorId, status, createdAt, updatedAt`
- **Conversation** – `id, participantIds[], createdAt`
- **Message** – `id, conversationId, senderId, content, timestamp`
- **Notification** – `id, userId, type, payload, read, createdAt`
- **VerificationDocument** – `id, userId, type, fileUrl, status, reviewedAt`
- **TODO:** Provide ER diagram (`assets/er-diagram.svg`) and clarify auxiliary tables (e.g., `AuditLog`).

## Observability
- **Logging** – Structured JSON to ELK/Splunk.
- **Metrics** – Prometheus: request latency, error rate, active users.
- **Tracing** – OpenTelemetry across services.
- **Alerting** – PagerDuty integration for SLA breaches and error spikes.

## Security & Privacy
- **Auth** – OAuth 2.0 / OIDC with short‑lived JWTs.
- **Authorization** – Role‑Based Access Control (RBAC).
- **Data Protection** – AES‑256 at rest, TLS 1.2+ in transit.
- **Privacy** – GDPR‑compliant consent workflow, data export, deletion endpoints.
- **Audit** – Immutable logs for admin actions.
- **Third‑Party Review** – **TODO:** Schedule external security audit and list certifications (e.g., ISO 27001).

## Rollout Plan
1. **Alpha** – Internal testing (~20 mentors/mentees); validate core flows.
2. **Beta** – Invite‑only public release; collect NPS and match success metrics.
3. **GA** – Open registration, full feature set.
4. **Post‑Launch** – Continuous monitoring, weekly retrospectives, feature iteration.

**Success Metrics** – Monthly active users, matches/month, match conversion rate, NPS ≥ 40, average onboarding completion time ≤ 5 min.

## Trade‑offs & Alternatives
- **Monolith vs. Microservices** – Started with modular monolith for rapid MVP; migration path to microservices defined.
- **Real‑time Chat** – WebSocket chosen; fallback to long‑polling if needed.
- **Matching Algorithm** – Rule‑based now; future ML‑enhanced ranking scoped for Phase 2.
- **TODO:** Document additional trade‑off analyses (e.g., cloud provider selection, CI/CD tooling).

## Risks & Open Questions
| Risk | Impact | Mitigation |
|------|--------|------------|
| Low mentor participation | Fewer matches | Incentive program, targeted outreach, referral bonuses. |
| Real‑time messaging scalability | Service degradation under load | Load‑test messaging stack, auto‑scale Redis, enable back‑pressure. |
| GDPR “right to be forgotten” automation | Compliance breach | Build automated data‑purge pipeline; validate with legal counsel. |
| Onboarding drop‑off | Reduced activation rate | Step‑wise flow, progress bar, optional “skip later”. |
| Calendar integration decision | User friction for scheduling | **Open Question:** Evaluate third‑party APIs vs. native scheduler. **TODO:** Define integration approach, functional & privacy specs. |
| EU data residency requirements | Legal risk | **Open Question:** Confirm required data‑center locations and contractual clauses. |
| **TODO:** Capture additional risks identified in design reviews. |

## Open Questions Summary
- Optimal onboarding flow (answered – step‑wise with progress indicators).
- Full automation of GDPR erasure requests.
- Calendar/scheduling integration strategy.
- Additional compliance certifications (e.g., SOC 2).
- **TODO:** Resolve each question with stakeholder input and update the spec accordingly.

---
*Document version: 1.1 (2026‑01‑20)*
