### Test Cases for Session Handling:
1. Test for cross-site request forgery (CSRF)
1. Test for predictable CSRF tokens
1. Test for missing session revocation on logout
1. Test for missing session regeneration on login
1. Test for missing session regeneration when changing credentials
1. Test for missing revocation of other sessions when changing credentials
1. Test for missing Secure flag on session cookies
1. Test for missing HttpOnly Flag on session cookies
1. Test for non-restrictive domain on session cookies
1. Test for non-restrictive or missing path on session cookies
1. Test for predictable session identifiers
1. Test for session identifier collisions
1. Test for session fixation
1. Test for insecure transmission of session identifiers
1. Test for external session hijacking
1. Test for missing periodic expiration of sessions