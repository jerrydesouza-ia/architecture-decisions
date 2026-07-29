# ADR-001 — Stateless Password Reset with Dynamic JWT Signature

## Overview

Traditional password reset implementations usually store recovery tokens in the database. This requires additional tables, token lifecycle management, cleanup jobs, and extra maintenance.

This approach adopts a stateless strategy by generating the JWT signing secret dynamically.

## Problem

A common implementation stores password reset tokens in the database and marks them as used after a successful password change.

While effective, this approach introduces additional persistence, scheduled cleanup tasks, and unnecessary complexity.

## Solution

Instead of persisting reset tokens, the JWT signing secret is generated dynamically using:

```text
JWT_SECRET + user.passwordHash
```

## How It Works

1. A password recovery JWT is generated.
2. The token expires normally (e.g. 30 minutes).
3. When the user changes the password, the password hash stored in the database changes.
4. Since the signing secret depends on the password hash, every previously issued recovery token immediately becomes invalid.

No database flag is required to indicate that a token has already been used.

## Benefits

- Stateless password recovery
- No reset token table
- No cleanup jobs
- Immediate token invalidation
- Reduced database complexity
- Lower maintenance cost
- Standard JWT expiration remains unchanged

## Trade-offs

This approach requires loading the user's current password hash before validating the recovery token, since it is part of the signing secret.

## Conclusion

By combining a global application secret with the user's password hash, the recovery flow becomes simpler, safer, and easier to maintain while eliminating the need to persist recovery tokens.
