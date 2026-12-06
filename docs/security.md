# Security Plan

Security requirements before production:

- Hash passwords using a suitable password hashing algorithm.
- Enforce authentication and per-resource authorization.
- Validate image formats, file sizes and upload content.
- Keep secrets exclusively in server-side environment variables.
- Use private object storage and short-lived signed URLs.
- Apply rate limits and abuse prevention.
- Verify payment webhook signatures.
- Make payment processing idempotent.
- Protect credit balances with atomic database operations.
- Restrict access to generation jobs and user media.
- Establish retention, deletion and privacy policies.
- Require appropriate rights and consent for identifiable people in uploaded media.

All requirements must be implemented and verified before production launch.