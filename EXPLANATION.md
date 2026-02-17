# Bug Explanation

## What was the bug?

The `HttpClient.request()` method failed to refresh the OAuth2 token when `oauth2Token` was set to a plain object (e.g., `{ accessToken: "stale", expiresAt: 0 }`). The refresh logic only checked for `null` or expired `OAuth2Token` instances, missing the case where the token was a plain object that should be treated as invalid.

## Why did it happen?

The condition on line 21-24 used:
```typescript
!this.oauth2Token || (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
```

When `oauth2Token` was a plain object:
- `!this.oauth2Token` evaluated to `false` (objects are truthy)
- `this.oauth2Token instanceof OAuth2Token` was `false`
- The entire condition was `false`, so no refresh occurred
- The subsequent `instanceof` check on line 28 also failed, leaving no Authorization header

## Why does this fix solve it?

The fix adds `!(this.oauth2Token instanceof OAuth2Token)` to the condition, ensuring that any non-null token that is not an `OAuth2Token` instance triggers a refresh. This handles the plain object case while preserving existing behavior for `null` and expired tokens.

## One realistic edge case not covered

The tests don't cover the scenario where `oauth2Token` is set to an empty object `{}` or an object with unexpected structure (e.g., `{ someOtherProperty: "value" }`). While the current fix handles these cases by refreshing, there's no explicit test verifying the behavior with malformed token objects.
