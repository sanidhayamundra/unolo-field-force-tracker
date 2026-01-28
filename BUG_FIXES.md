# Bug Fixes Documentation

## Bug 1: Intermittent login failure

**Location:** backend/controllers/authController.js

**Issue:** `bcrypt.compare` was used without `await`, causing password validation to behave inconsistently.

**Fix:** Added `await` to ensure the promise resolves before checking the result.

**Why Correct:** `bcrypt.compare` returns a promise; without awaiting it, authentication logic was unreliable.

**Additional Fix:** Removed password hash from JWT payload to prevent sensitive data exposure.
