# Architecture

## Architecture Summary

The repository is organized into parallel HTTPS and REST deployments with shared Lambda route logic and brand assets. The architecture separates Auth0 M2M Cellar access from Cognito browser login and DynamoDB-backed Chalice sessions.

## Components

- **HTTPS Deployment**: HTTP API deployment using built-in JWT authorizer and Cognito browser flow.
- **REST Deployment**: REST API deployment using Lambda TOKEN authorizer and explicit route/method controls.
- **Lambda Route Handlers**: Python and Node.js handlers for Sommelier, callback, logout, Sipper, Cask, and Barrel route behavior.
- **Auth0 JWT Authorizer**: REST API custom Lambda TOKEN authorizer requiring PyJWT packaging.
- **Shared Brand Assets**: Shared Cognito Managed Login brand assets, icons, favicons, logos, and brand identity reference.

## Execution Model

Users follow HTTP API or REST API runbooks, configure Cognito/Auth0 identity settings, paste or package Lambda code, validate M2M bearer-token routes and browser session routes, and use shared branding assets for Cognito Managed Login.

## Deployment Model

Documented AWS console/CLI deployment model using API Gateway, Lambda, Cognito Hosted UI, DynamoDB sessions, and Auth0 integration. REST implementation includes a packaged Lambda TOKEN authorizer with PyJWT dependency.

## Trust Boundaries

- Auth0 M2M boundary: Auth0 bearer tokens authorize developer or service-client access to Cellar routes.
- Cognito browser identity boundary: Cognito Hosted UI authenticates browser users before callback/session creation.
- Server-side session boundary: DynamoDB session records and HttpOnly cookies separate browser-facing app state from raw Cognito tokens.
