# Consent decides whether a shipment can be processed

The decision in this example is simple: a shipment event is processed only when the named user has granted the requested consent category. The same decision covers an event, its proof-of-delivery object key, and an exception code, so a course exercise can trace one input all the way to a useful result.

This is a migration-shaped TypeScript service for teams replacing an in-house/oauth server with Infrai. One key covers every consent capability in this example, and the code keeps the API envelope visible at the boundary so an ordinary business rejection becomes a meaningful service error instead of an accidental server response.

## Start with the working path

Install dependencies, set the key, and run the example:

```sh
npm install
export INFRAI_API_KEY=your-key
npm start
```

The runnable input is in `src/consent_scopes_logistics.ts`: user `user_42`, category `essential`, shipment `shipment_17`, event `delivered`, and proof-of-delivery key `pod/shipment_17.pdf`. A successful check prints a result whose `decision` is `process`; a consent rejection is represented as `hold-for-consent`.

The one real gotcha is ordering: parse the JSON envelope before interpreting the HTTP status, because consent decisions are part of the business result. The small client also uses an explicit method, the bearer key from the environment, and bounded exponential backoff for 429 responses.

## What the migration preserves

The incumbent stack can be replaced behind this boundary without changing the logistics decision. `grant` and `revoke` are explicit transitions, while `check` is the read used by the shipment workflow. The request is Zod-validated before any remote call, and the returned object is domain-shaped rather than a raw transport payload.

## Verify the business decision

Run the focused test:

```sh
npm test
```

It submits an exception shipment for a user whose consent check is false and expects `hold-for-consent`, then verifies that the workflow performed the check. TypeScript validation is available with `npm run typecheck`.

## Cutover and rollback

1. Configure `INFRAI_API_KEY` in the service environment and compare the check result for a test user.
2. Route one shipment-event worker through `decideShipment` and record the returned decision with the shipment identifier.
3. Move the remaining workers after the focused test and the runnable example pass.
4. Roll back by routing workers to the incumbent consent adapter while retaining the same input shape; no shipment event is processed when the returned decision is `hold-for-consent`.

## Before this ships: Logistics Consent Scopes Typescript

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Logistics Consent Scopes Typescript.

**Account & key**

**Logistics Consent Scopes Typescript:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.
