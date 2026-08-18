# Token Refresh Implementation

## Overview

The frontend now implements automatic token refresh to maintain user sessions securely without requiring re-login.

## How It Works

### 1. **Token Lifecycle**

- **Expiration**: Tokens expire after 30 minutes (configurable in backend)
- **Auto-refresh**: Automatically refreshes 5 minutes before expiration (at 25 minutes)
- **Token rotation**: Each refresh generates a new token and invalidates the old one

### 2. **Automatic Refresh Process**

```typescript
Login → Store Token & Expiration → Schedule Refresh Timer → Refresh at 25 min → Update Token → Repeat
```

### 3. **Implementation Details**

#### AuthService Methods

**`refreshToken()`**

- Calls `/api/refresh` endpoint
- Updates token in localStorage
- Reschedules next refresh
- Automatically logs out on failure

**Important**: The `/api/refresh` endpoint requires token-based authentication (Bearer token). It will return a 401 error if:

- No Authorization header is provided
- Session-based authentication is used instead of token-based
- The current access token has been revoked or is invalid

**`scheduleTokenRefresh(expiresAt: string)`**

- Sets up a timer to refresh 5 minutes before expiration
- Automatically triggers refresh
- Handles edge cases (already expired, expiring soon)

**`clearTokenData()`**

- Cleans up timers
- Removes tokens from localStorage
- Called on logout

### 4. **HTTP Interceptor Integration**

The `AppHttpInterceptorService` now:

- Adds Authorization header to all requests
- Handles 401 responses by clearing tokens and redirecting to login
- Works seamlessly with the refresh mechanism

## Usage

### For Developers

No manual intervention needed! The refresh happens automatically:

```typescript
// Just login as usual
this.authService.onLogin(credentials).subscribe();

// Token will automatically refresh in the background
// User stays logged in seamlessly
```

### For Testing

You can manually trigger a refresh (not typically needed):

```typescript
this.authService.refreshToken().subscribe({
  next: () => console.log("Token refreshed"),
  error: () => console.log("Refresh failed, logged out"),
});
```

### Debug Mode

To monitor token refresh in console, add logging:

```typescript
// In scheduleTokenRefresh method
console.log(`Token will refresh in ${timeUntilRefresh / 1000 / 60} minutes`);
```

## Security Benefits

1. **Reduced exposure window**: 30-minute tokens instead of long-lived sessions
2. **Automatic rotation**: New tokens issued every 25 minutes
3. **Old token cleanup**: Backend removes tokens older than 7 days
4. **Multi-device support**: Keeps last 3 active tokens per user
5. **Graceful failure**: Auto-logout on refresh failure

## Configuration

### Backend (.env)

```env
SANCTUM_TOKEN_EXPIRATION=30  # minutes
```

### Frontend

Refresh buffer is hardcoded to 5 minutes in `auth.service.ts`:

```typescript
const refreshBufferMs = 5 * 60 * 1000; // 5 minutes before expiration
```

## Troubleshooting

### Token not refreshing?

1. Check browser console for errors
2. Verify `expires_at` is stored in localStorage
3. Check backend `/api/refresh` endpoint is accessible
4. Ensure rate limiting allows refresh requests (10/min)
5. **Verify token-based authentication**: The `/api/refresh` endpoint requires an active access token. Session-based authentication (cookies) is not supported for token refresh.

### Getting logged out unexpectedly?

1. Backend token expiration might be too short
2. Refresh endpoint might be failing
3. Check network connectivity
4. Verify CORS configuration allows refresh endpoint

### Error: "Token refresh requires token-based authentication"

This error occurs when attempting to refresh without a valid access token. Common causes:

- Using session-based authentication instead of token-based (Bearer token)
- Token has already expired or been revoked
- Request missing Authorization header

**Solution**: Ensure all API requests use Bearer token authentication:

```typescript
headers: {
  'Authorization': `Bearer ${token}`
}
```

### Multiple tabs/windows?

Each tab maintains its own refresh timer. The backend allows up to 3 concurrent tokens per user, so this should work across devices and tabs.

## Future Enhancements

- [ ] Broadcast channel to sync token refresh across tabs
- [ ] Refresh token grant type (OAuth2 style)
- [ ] Progressive backoff on refresh failures
- [ ] Token refresh notification to user
