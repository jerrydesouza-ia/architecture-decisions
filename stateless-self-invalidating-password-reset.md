# Stateless Self-Invalidating Password Reset Tokens

## Overview

While implementing the password recovery flow for ASFControl, I wanted to eliminate the need to store password reset tokens in the database.

The solution was to generate a dynamic JWT signing secret based on the user's current password hash.

This produces a stateless recovery mechanism where previously issued tokens become invalid immediately after a successful password change.

---

## Traditional Approach

A common implementation stores password reset tokens in a database table.

Although effective, this approach typically requires:

- Additional database tables
- Token lifecycle management
- Cleanup jobs for expired tokens
- Extra queries and maintenance

---

## Proposed Solution

Instead of persisting reset tokens, the JWT is signed using a dynamic secret:

```text
JWT_SECRET + user.passwordHash
```

The user's current password hash becomes part of the signing key.

---

## How It Works

1. A recovery token is generated.
2. The token expires normally (for example, after 30 minutes).
3. The user resets the password.
4. The password hash stored in the database changes.
5. Since the signing secret also changes, every previously generated recovery token immediately becomes invalid.

No database flag is required to indicate that a token has already been used.

---

## Benefits

- Stateless architecture
- Immediate token invalidation
- No reset token table
- No cleanup jobs
- Reduced database complexity
- Lower maintenance cost
- Standard JWT expiration remains unchanged

---

## Validation

The implementation was validated with automated tests covering:

- Password hash verification
- Invalid password detection
- Automatic invalidation of recovery tokens after password changes

---

## Conclusion

Using the current password hash as part of the JWT signing secret produces a self-invalidating password recovery mechanism that is both simpler and more secure than approaches based on persistent reset tokens.

This design reduces operational complexity while preserving a clean and stateless authentication architecture.
