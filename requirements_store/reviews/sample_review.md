# Past Review: Auth Service
## Issue: Hardcoded secret key
File: auth.py:83
Severity: critical
The JWT secret key was hardcoded as a string literal.
Fix: Move to environment variable os.getenv('JWT_SECRET')
Rule: security_checklist.md#secrets

## Issue: Missing input validation
File: auth.py:22
Severity: major
User email was not validated before database query — SQL injection risk.
Fix: Use parameterized queries and validate email format with a regex or Pydantic validator.
Rule: security_checklist.md#injection

## Issue: Bare except clause
File: auth.py:105
Severity: major
except: pass was silently swallowing authentication errors.
Fix: except ValueError as e: logger.error(f"Auth error: {e}"); raise
Rule: python_standards.md#error-handling
