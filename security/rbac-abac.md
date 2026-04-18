# RBAC vs ABAC

> **Status:** `stub` · **Difficulty:** 🟡 Intermediate · **Category:** [Security](./README.md)

Two authorization models. **RBAC** — role-based: users have roles, roles have permissions. **ABAC** — attribute-based: permissions are expressed as policies over attributes of user, resource, action, and environment.

## What it is

RBAC is simple and scales poorly when access rules depend on data (tenant, owner, region). ABAC handles those but requires a policy engine (OPA, Cedar) and policy discipline.

## Why it matters

Most real apps start with RBAC, then graft ad-hoc checks as requirements grow. Moving to ABAC-style policies before it becomes spaghetti is a high-leverage investment.

## Key ideas

- RBAC covers role × permission; ABAC adds resource attributes (owner, tenant, state)
- Externalize policy — don't hard-code it in services
- Audit logs on allow/deny decisions
- ReBAC (relationship-based, e.g. Google Zanzibar) is a third option for relationship-heavy domains

## Implementation in my projects

- [ ] Accel ERP — _Role-based? Tenant-based?_
- [ ] Pertamina Dashboard
- [ ] rf-board — _Firestore rules feel ABAC-ish (attributes per doc)._
- [ ] Not yet implemented

## Related

- [AuthN vs AuthZ](./authn-vs-authz.md)
- [Zero trust](./zero-trust.md)

## References

- NIST RBAC standard
- "Google Zanzibar: consistent, global authorization" (2019)
