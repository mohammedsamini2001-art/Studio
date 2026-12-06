# System Architecture

## Project structure

- frontend/: independently deployable web application
- backend/: API and generation orchestration
- shared/types/: shared TypeScript types
- shared/contracts/: API request and response contracts
- docs/: architecture, security, providers and commercial planning

## Planned infrastructure

- GitHub: source control
- Vercel or approved commercial host: frontend
- Render or approved commercial host: API and background workers
- MongoDB Atlas: application database
- Cloudflare R2: private media storage
- AI provider APIs: video generation
- Paystack: payment processing

## Generation lifecycle

1. User authenticates.
2. User uploads an authorized image.
3. Backend validates the upload and request.
4. Backend checks available credits.
5. Backend creates a generation job.
6. Worker submits the job to an AI provider.
7. Provider status is tracked asynchronously.
8. Backend records the result and actual cost.
9. User receives access to the generated video.

## Architectural requirements

- Provider-independent adapters
- Asynchronous jobs
- Secure media access
- Atomic credit accounting
- Idempotent payment and webhook processing
- Cost tracking and operational observability

This is the planned architecture, not an implemented production system.