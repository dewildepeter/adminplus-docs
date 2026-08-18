# IP Whitelisting Implementation Guide

## Overview

IP whitelisting has been implemented to restrict access to sensitive routes based on client IP addresses. This is particularly useful for protecting admin routes or when the application is used internally.

## ⚠️ CRITICAL SECURITY: Trusted Proxies Configuration

**IMPORTANT:** IP whitelisting relies on `$request->ip()` which honors `X-Forwarded-For` headers from trusted proxies. Misconfiguring trusted proxies allows attackers to bypass IP whitelisting by spoofing their IP address.

### The Vulnerability

If `TrustProxies` is configured to trust all proxies (`$proxies = '*'`), an attacker can add an `X-Forwarded-For` header with any IP from your whitelist to bypass IP restrictions:

```bash
# Attacker request with spoofed IP
curl -H "X-Forwarded-For: 192.168.1.100" https://yourapp.com/admin/users
```

### Required Configuration

**You MUST configure `TRUSTED_PROXIES` in your `.env` file:**

```env
# SECURITY CRITICAL: Only list your actual reverse proxy/load balancer IPs
# Do NOT use '*' or leave this misconfigured
TRUSTED_PROXIES=

# Examples:

# For Docker with nginx reverse proxy (use your Docker network range)
TRUSTED_PROXIES=172.18.0.0/16

# Specific proxy IPs (recommended for production)
TRUSTED_PROXIES=10.0.1.50,10.0.1.51

# Single load balancer
TRUSTED_PROXIES=192.168.1.1

# Multiple proxies/load balancers
TRUSTED_PROXIES=192.168.1.1,192.168.1.2,10.0.0.1
```

### How to Find Your Proxy IPs

**For Docker environments:**

```bash
# Find your Docker network gateway
docker network inspect fialibra_default | grep Gateway

# Or inspect your nginx container
docker inspect <nginx-container-id> | grep IPAddress
```

**For cloud load balancers:**

- AWS ELB: Check VPC CIDR ranges or use AWS-provided IP ranges
- Google Cloud: Check load balancer forwarding rule details
- Cloudflare: Use [Cloudflare IP ranges](https://www.cloudflare.com/ips/)
- Azure: Check application gateway subnet

**For traditional reverse proxy:**

```bash
# Check nginx/Apache access logs to see the connecting IP
tail -f /var/log/nginx/access.log
```

### Implementation Details

**Locations:**

- Middleware: `backend/app/Http/Middleware/TrustProxies.php`
- Configuration: `backend/config/security.php`

The middleware now:

- Reads from `config('security.trusted_proxies')` (populated from `TRUSTED_PROXIES` env variable)
- Defaults to trusting NO proxies (most secure)
- Supports comma-separated list of IPs or CIDR ranges
- Requires explicit configuration to trust proxies
- **Config cache safe**: Uses `config()` instead of `env()` for production deployment compatibility

### Testing Your Configuration

Add a test route to verify detected IPs:

```php
Route::get('/debug/ip', function(Request $request) {
    return response()->json([
        'detected_ip' => $request->ip(),
        'all_ips' => $request->ips(),
        'headers' => [
            'X-Forwarded-For' => $request->header('X-Forwarded-For'),
            'X-Real-IP' => $request->header('X-Real-IP'),
        ]
    ]);
});
```

**Test without trusted proxy header:**

```bash
curl https://yourapp.com/debug/ip
# Should show your real public IP
```

**Test with proxy header (should be ignored without proper trust):**

```bash
curl -H "X-Forwarded-For: 192.168.1.100" https://yourapp.com/debug/ip
# Should still show your real public IP, not 192.168.1.100
```

## Implementation

### 1. Middleware Created

**Location:** `backend/app/Http/Middleware/IpWhitelist.php`

**Features:**

- Single IP whitelisting (e.g., `192.168.1.100`)
- CIDR notation support (e.g., `192.168.1.0/24` for entire subnet)
- **CIDR mask validation**: Validates masks are numeric and in range [0-32], prevents security issues from malformed ranges
- Comma-separated list support
- Disabled by default (no whitelist = allow all)
- **Config cache safe**: Uses `config()` instead of `env()` for production compatibility

**Security:**

- Invalid CIDR masks (non-numeric, negative, >32) are treated as non-matching to prevent bypass attempts
- All IP addresses validated before matching
- Safe bit operations with validated inputs

### 2. Configuration File

**Location:** `backend/config/security.php`

Contains centralized security configuration including:

- `ip_whitelist`: IP addresses/ranges allowed to access protected routes
- `trusted_proxies`: Proxy IPs to trust for X-Forwarded-\* headers

This configuration approach ensures compatibility with Laravel's config caching (`php artisan config:cache`), which is essential for production deployments.

### 3. Middleware Registered

The middleware is registered as `ip.whitelist` in `bootstrap/app.php`

## Configuration

### Environment Variables

Add to your `.env` file:

```env
# IP Whitelist (comma-separated, supports CIDR notation)
# Leave empty to disable IP whitelisting
IP_WHITELIST=

# Examples:
# Single IP
# IP_WHITELIST=192.168.1.100

# Multiple IPs
# IP_WHITELIST=192.168.1.100,192.168.1.101,10.0.0.50

# Subnet with CIDR notation
# IP_WHITELIST=192.168.1.0/24

# Mix of IPs and subnets
# IP_WHITELIST=192.168.1.0/24,10.0.0.50,203.0.113.25
```

**Important:** These values are read from the `config/security.php` configuration file, which uses `env()` to populate from `.env`. This ensures compatibility with Laravel's config caching.

### Config Caching (Production)

For production deployments, Laravel recommends caching configuration:

```bash
# Cache all config files (including security.php)
php artisan config:cache

# Clear config cache if you need to update values
php artisan config:clear
```

After caching, changes to `.env` require running `php artisan config:cache` again to take effect. The middleware uses `config()` instead of `env()` to ensure cached values are properly used.

## Usage

### Option 1: Protect Specific Route Groups

Apply to admin routes (recommended):

```php
// In routes/api.php
Route::middleware(['role:admin', 'throttle:60,1', 'ip.whitelist'])->group(function () {
    Route::get('/users', [UserController::class, 'index']);
    Route::post('/users', [UserController::class, 'store']);
    // ... other admin routes
});
```

### Option 2: Protect All API Routes

Apply globally to all authenticated routes:

```php
Route::middleware(['auth:sanctum', 'throttle:api', 'ip.whitelist'])->group(function () {
    // All your protected routes
});
```

### Option 3: Protect Specific Routes

Apply to individual routes:

```php
Route::get('/sensitive-data', [SensitiveController::class, 'index'])
    ->middleware('ip.whitelist');
```

## Examples

### Development Environment

```env
# Allow local development
IP_WHITELIST=127.0.0.1,::1,localhost
```

### Office Network

```env
# Allow entire office network
IP_WHITELIST=192.168.1.0/24
```

### Multiple Locations

```env
# Office + specific remote workers + production server
IP_WHITELIST=192.168.1.0/24,10.0.0.0/8,203.0.113.25,198.51.100.42
```

### Production Internal App

```env
# Only allow from internal network
IP_WHITELIST=10.0.0.0/8
```

## Testing

### Check Your Current IP

```bash
# In terminal
curl https://api.ipify.org

# Or visit
https://whatismyipaddress.com/
```

### Test the Middleware

1. Set your IP in `.env`:

   ```env
   IP_WHITELIST=YOUR.IP.ADDRESS.HERE
   ```

2. Apply middleware to a test route

3. Access the route - should work

4. Change IP in `.env` to something else

5. Access the route - should get 403 error

## Important Notes

### Docker/Reverse Proxy

**CRITICAL:** See the [Security section](#️-critical-security-trusted-proxies-configuration) above about configuring trusted proxies. Failure to properly configure `TRUSTED_PROXIES` allows IP spoofing attacks.

If using Docker or behind a reverse proxy (nginx, Apache), you MUST configure which proxy IPs to trust:

```env
# In .env - configure your actual proxy IPs
TRUSTED_PROXIES=172.18.0.0/16
```

**Check your real IP:**

```php
// Temporarily add to a route to see what IP Laravel detects
Route::get('/my-ip', function(Request $request) {
    return response()->json([
        'detected_ip' => $request->ip(),
        'all_ips' => $request->ips(),
        'remote_addr' => $_SERVER['REMOTE_ADDR'] ?? 'not set',
        'forwarded_for' => $request->header('X-Forwarded-For'),
    ]);
})->middleware('auth:sanctum');
```

### IPv6 Support

The middleware supports IPv6 addresses:

```env
IP_WHITELIST=2001:db8::1,2001:db8::/32
```

### Dynamic IPs

If you have dynamic IPs, consider:

- Using CIDR ranges for your ISP's IP block
- Implementing VPN access instead
- Using authentication + 2FA instead of IP whitelisting

## Disable IP Whitelisting

Simply leave the variable empty or remove it:

```env
IP_WHITELIST=
```

Or comment it out:

```env
# IP_WHITELIST=192.168.1.0/24
```

## Security Considerations

1. **Configure Trusted Proxies** - **CRITICAL**: Properly configure `TRUSTED_PROXIES` environment variable. Never use `*` or misconfigure this - it allows IP spoofing attacks that completely bypass IP whitelisting.
2. **CIDR notation validation** - The middleware validates CIDR masks (must be numeric and 0-32). Invalid CIDR ranges (e.g., `192.168.1.0/abc`, `192.168.1.0/-5`, `192.168.1.0/33`) are treated as non-matching for security.
3. **Not a replacement for authentication** - Use IP whitelisting as an additional layer, not the only security measure
4. **Test thoroughly** - Ensure you don't lock yourself out in production
5. **Document allowed IPs** - Keep track of why each IP is whitelisted
6. **Regular review** - Periodically review and update the whitelist
7. **Emergency access** - Have a backup way to access the system if locked out
8. **Monitor logs** - Watch for 403 errors that might indicate blocked legitimate users or attack attempts

## Recommended Setup

For admin routes:

```php
Route::middleware(['auth:sanctum', 'role:admin', 'throttle:60,1', 'ip.whitelist'])->group(function () {
    // Admin routes here
});
```

This provides:

- Authentication required
- Admin role required
- Rate limiting (60/min)
- IP whitelisting

## Support

If you get locked out:

1. Access via SSH to server
2. Update `.env` file to add your IP
3. Or temporarily set `IP_WHITELIST=` to disable
4. Run `php artisan config:clear` if needed
