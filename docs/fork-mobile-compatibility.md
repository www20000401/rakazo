# Official mobile app compatibility

This fork uses the standard iOS and Android apps with a self-hosted server. Their release
schedule is independent of the server. Keep every existing mobile interaction working,
including when importing changes from upstream. No custom mobile build is required.

The initial source reference is `be70c45176df8f410e668fe7ba9bf4df3d7fe4f9`. It does not
identify the builds in the app stores. Record the actual app version, build, OS, server
revision and result for each device test. Retain previously supported cases as the server evolves.

## Review changes

- Compare `packages/contracts/src/rpc/app-contract.ts`, its imported schemas, auth routes,
  API handlers, web proxy and `apps/mobile/lib/api` with the last working release. Check
  behavior as well as types. A protocol change can occur outside the shared contracts.
- Add optional inputs with unchanged defaults. Preserve existing outputs, nullability,
  error codes and meaning. Check that older decoders accept extra fields. Gate unfamiliar
  enum values, block types, notifications and stream events by an explicit capability.
  If necessary, add a separate procedure while retaining the old one.
- Retain valid older sessions and the no-build-header path. Leave the mobile entry in
  `RAKAZO_MIN_CLIENT_BUILD` unset. Keep authentication, authorization and origin checks.
  Preserve the mobile protocol beyond any database migration compatibility window.
- For each changed interaction, exercise a previous client's request against the candidate
  server and decode the result using the previous client's expectations. Cover opt-in
  behavior separately. Keep anonymized fixtures free of user data and secrets.

## Release checks

1. Reproduce the custom-server probe from `apps/mobile/lib/api/endpoint.ts`. Send
   `POST /rpc/health` with `Origin: rakazo://`, JSON content type and `{"json":{}}`.
   Expect a successful response within eight seconds, at most 64 KiB, with
   `json.ok === true` and no error. A plain `GET /health` does not cover this.
2. Use **Use a custom server** in each stock app with the same trusted HTTPS origin.
   Test sign-in, session restore, space and bot selection, sending, reply updates,
   attachments, background and foreground catch-up, reconnect without duplicates,
   sign-out and switching servers. Verify that credentials stay on the intended origin.
3. Read the same conversation on the Windows desktop and both phones. Include the
   actual installed version and the current store build when different. Report any
   untested device, feature or build explicitly. A source check alone cannot certify it.
4. Keep the last working server artifacts and database recovery point. Hold a release
   that breaks an existing interaction until the original behavior is restored.
