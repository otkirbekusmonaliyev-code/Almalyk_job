# Olmaliqda Ish Top — Implementation TODO

## 0) Repo analysis
- [x] NestJS skeleton + Prisma presence confirmed

## 1) Architecture scaffolding
- [ ] Create module structure under `src/modules/*`
- [ ] Add common folders: `src/common/{auth,guards,rbac,decorators,interceptors}`

## 2) Database (Prisma) — phase 1
- [ ] Design and implement initial Prisma schema with required entities
- [ ] Generate Prisma client
- [ ] Create seed scripts for enum/code tables (languages, skills categories, locales)

## 3) Auth & Onboarding
- [ ] JWT access + refresh token strategy
- [ ] RBAC guards for Candidate/Employer/Admin
- [ ] First-visit onboarding flow persistence (language/theme/role)

## 4) Core marketplace
- [ ] Companies + vacancies lifecycle
- [ ] Applications + status tracking
- [ ] Almalyk-only location enforcement

## 5) Payments + unlock gating
- [ ] Payment intent + webhook handler scaffolding (gateway adapter)
- [ ] Applicant unlock entitlements enforcement
- [ ] Featured job entitlements (paid visibility)

## 6) Trust/Badges/ratings
- [ ] Verification workflow (admin approval)
- [ ] Trust badges (non-sellable)
- [ ] Automatic performance badges
- [ ] Rating + feedback models

## 7) Chat (WS)
- [ ] WebSocket gateway + message authorization (unlocked only)
- [ ] File sharing via pre-signed URLs

## 8) AI integration layer
- [ ] AI service abstraction + async jobs
- [ ] Vacancy description generation + validation pipeline
- [ ] Spam/fake detection + job quality scoring
- [ ] Matching score generation

## 9) Notifications + audit logs
- [ ] Event bus + notification handlers (email/push/in-app stubs)
- [ ] Audit logging for sensitive actions

## 10) QA
- [ ] Unit tests for critical services
- [ ] E2E tests for auth + vacancy lifecycle

