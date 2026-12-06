# AI Provider Strategy

## Initial candidate

fal.ai is the initial candidate for image-to-video generation.

It is not yet approved as the production provider.

## Provider evaluation requirements

Before integration, verify:

- Current API pricing per model and generation duration
- Image-to-video model availability
- API authentication and asynchronous job support
- Webhook and status-query behavior
- Commercial usage and output licensing
- Data retention and privacy terms
- Regional availability and payment requirements
- Rate limits and failure behavior

## Adapter strategy

The backend will expose a provider-independent interface.

Individual provider integrations must remain replaceable without rewriting the generation business logic.

Never assume consumer subscriptions include API access.