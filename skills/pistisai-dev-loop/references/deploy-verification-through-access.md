# Proving a deploy that sits behind an access proxy

A post-deploy check answers one question: is the host serving the image just published?
It cannot answer it through an edge that refuses the probe before the origin ever sees it.

## Diagnose in one command

```bash
for p in / /health /api/health /service-version; do
  printf '%-18s ' "$p"
  curl -s -m 10 -o /dev/null -w '%{http_code}\n' "https://api.example.com$p"
done
```

Every path answering the same status tells you which layer is lying, and the status is the
discriminator:

- **302 with a proxy server header** — an access wall. The origin may be perfectly healthy
  behind it. A wait loop that requires a 2xx will never match, whatever the timeout, and a
  patient wait on that state reports a working deploy as failed while hiding the cause. When
  the wait script can tell the difference it must say `Cloudflare Access` and exit in seconds
  instead of printing `Timed out`.
- **502 / 503 on every path** — the wall admitted you and the edge then reached for an origin
  that is not there. This is routing, not a deploy: read the tunnel's ingress target and check
  something actually listens on that port on the host. Never re-run a deploy on a 502 before
  that check.
- **200 with the wrong version** — a real deploy problem, or a cache: keep polling, then
  compare the served build to the tag.

## Green yesterday, 302 today: check for a credential rotation

A 302 proves the wall refused *this* credential. When the same job was green recently, the
question is not "is the policy wrong" but "did the credential change". Compare two timestamps
before touching any policy:

```bash
gh api repos/O/R/actions/secrets --jq '.secrets[]|select(.name|test("CF_ACCESS"))|"\(.name) \(.updated_at)"'
gh api 'repos/O/R/actions/workflows/deploy-web.yml/runs?per_page=10' \
  --jq '.workflow_runs[]|"\(.head_branch) \(.conclusion) \(.updated_at)"'
```

- Secrets written **after** the last green deploy: the rotation broke it. A new secret value is
  a new `token_id`, and the app's `non_identity` policy still lists the old one — so the deploy
  fails on every tag until the policy admits the new id. Named and dated, this is a one-edit fix
  and an auth decision for the owner; it is not "the deploy is broken, cause unknown".
- Secrets older than the last green deploy: the credential is unchanged, so look at the edge —
  a policy edited, a path newly protected, an ingress rule repointed.
- `token_id` in a policy and `client_id` in a secret are the same value in different clothes;
  reading one from `.env` and the other from the policy API and calling them "a mismatch" without
  the rotation timestamps leaves the actual cause unnamed for days of looping.

## Prove the deploy before you believe the check

A failed proof is not evidence that the deploy failed. Read the version from inside the host
before changing anything:

```bash
docker exec <api-container> curl -s http://127.0.0.1:8080/health        # container is up
docker exec <api-container> curl -s http://127.0.0.1:8080/service-version
curl -sk --resolve api.example.com:443:127.0.0.1 https://api.example.com/service-version
```

If the container reports the new build, the rollout worked and only the edge path is wrong.
Fixing routing is a one-line change; re-running a healthy deploy costs a rollout for nothing.

## Three ways to prove it

| Approach | What it costs | When it fits |
|---|---|---|
| Service credential in the probe headers (chosen) | A service credential plus a non-identity policy on that one app | Default: nothing becomes public, the probe sees exactly what CI needs |
| Exclude one read-only path (a version endpoint) from the proxy | One public path that leaks a build string | The app has a genuinely harmless endpoint and the credential route is unavailable |
| Verify from inside the host (container, orchestrator, SSH) | Needs a path to the host from CI | Diagnostics and emergencies, not the routine proof — it proves the container, not the routing |

Whichever is chosen, the proof must be one the CI job can run unattended, on every tag.

## Wiring the header probe

- Env: `CF_ACCESS_CLIENT_ID` and `CF_ACCESS_CLIENT_SECRET`. **Both or neither** — half a
  credential is a configuration bug; refuse it before the first request so the log says so.
- Send `CF-Access-Client-Id` and `CF-Access-Client-Secret` headers on every request the
  wait makes, including the ones that follow a redirect.
- Keep three outcomes distinct in the script's output: *matched* (2xx + expected version),
  *wall* (redirect/403 from the proxy, fail fast), *wrong version* (keep polling until timeout).
  Collapsing them into one exit code is what makes a real outage and a configuration mistake
  look identical in the report.
- Test against a mock server that replays a wall first and the real payload second: this is
  the only way to know the header path works without waiting on a production timeout.

## A wall and a typo look identical from the log

Before blaming the edge, prove the job had all the *other* pieces. A workflow line that maps
an environment variable from a secret nobody ever created does not error — it expands to the
empty string, the trigger script's configuration check fails, and the script refuses its API
fallback after the webhook answers 302. The error names the wall; the cause is a name.

```bash
# every secret the deploy job reads must exist under that exact name
gh api repos/O/R/actions/secrets --jq '.secrets[].name' | sort > /tmp/have
python3 - <<'PY'
import re, pathlib
src = pathlib.Path('.github/workflows/deploy-web.yml').read_text()
need = sorted(set(re.findall(r'secrets\.([A-Z0-9_]+)', src)))
print('\n'.join(need))
PY
```

Diff the two lists. A sibling workflow is the reference for the right name: if the backend job
reads `secrets.DOKPLOY_BACKEND_COMPOSE_ID` and the web job reads a `..._WEB_...` variant while
the repository holds the unprefixed name, the web job has been shipping an empty id, and its
fallback has been dead the whole time — every failing run blamed the proxy.

The guard test is the second half: if `scripts/tests/` asserts the same nonexistent literal,
the test enforces the bug and goes red the moment you fix it. Correct the assertion in the same
PR and say why in the commit message; do not delete the check.

## Minting the credential (connected proxy connector)

The provider's own connector is the working path. `tool_search` for it
(`connectors__<provider>_mcp__EXECUTE`), then run a request against the provider's API:
create the service credential, capture `client_id` / `client_secret` once (the secret is
never readable again), write it to `.env` with `0600`, and set the CI secrets from stdin.

- A credential scoped only to read access applications and policies returns
  `1010 auth.forbidden` on create: a missing permission, not a transient error. Retrying
  never fixes it.
- A short alphanumeric value stored beside a username field is usually a **global API key**
  (`X-Auth-Email` + `X-Auth-Key`), not a bearer token; sending it as `Authorization: Bearer`
  fails in a way that reads like a dead credential. Check the item's field shape first.
- Never print the secret. Print `client_id[:8] + "..."` only.

## Admitting the credential to one app

A service credential is admitted per application, by a policy on that application:

```json
{ "name": "Service Auth - deploy verification", "decision": "non_identity",
  "include": [ { "service_token": { "token_id": "<id>" } } ] }
```

- An email allowlist never admits a machine, and a `non_identity` policy added to one app does
  not admit the same credential to another app. Each host the probe touches needs its own.
- Read the policy and app list back after creating it. Then prove the host is still private as
  well as reachable: no credential → 302, bogus credential → 302, real credential → 200.

## Repointing a policy by API — the edit usually works when the token scope does not

Reading applications and policies needs the policies scope; the credential-management
endpoints can refuse the very same credential with `1010 auth.forbidden`. That is not the
end of the road: editing a policy is a different permission, and it is the one the fix
actually needs. Test the write you need before telling anyone they must do it by hand.

```bash
ACC=<account>; APP=<app id>; T=<api token>
# 1. read every policy on the app, whole
curl -s -H "Authorization: Bearer $T" \
  "https://api.cloudflare.com/client/v4/accounts/$ACC/access/apps/$APP/policies?per_page=50" \
  | jq '.result[] | {id,name,decision,include,exclude,require,precedence}'
# 2. PUT the policy back, keeping every existing include and adding the working token
curl -s -X PUT -H "Authorization: Bearer $T" -H "Content-Type: application/json" \
  --data '{"name":"<same name>","decision":"non_identity","include":[{"service_token":{"token_id":"<old id>"}},{"service_token":{"token_id":"<id the working app accepts>"}}],"exclude":[],"require":[],"precedence":2}' \
  "https://api.cloudflare.com/client/v4/accounts/$ACC/access/apps/$APP/policies/<policy id>"
```

- **A `PUT` replaces the policy whole.** Read it first and send `name`, `precedence`,
  `exclude` and `require` back unchanged, or the rule you meant to widen is silently rewritten.
- **Add to the existing `non_identity` policy; do not create a second one.** The old id stays
  admitted while the new one is proven, so a wrong guess costs nothing and the revert is one
  field.
- **`success: true` from the API is not the proof.** Read the policy back (`include` lists both
  ids, `updated_at` moved), then re-run the CI job that was failing — that job is the only
  evidence the wall now admits what CI presents. A deploy that then lands, visible as the
  served version moving, is the end-to-end confirmation.

## Preconditions — probe these BEFORE cutting the tag

1. The service credential exists at account level: list the account's service credentials.
   Distinguish *none exist* from *not permitted to look*: a list endpoint that answers
   `success: true, count: 0` while a direct `GET .../access/service_tokens/<id>` answers
   `1010 auth.forbidden` is a permission scope, not an empty account — reading
   `access/apps`, `access/apps/<id>/policies` and `access/identity_providers` fine does not
   imply the service-token scope came with the same credential. The discriminator is 404
   (gone) versus 403 / `1010 auth.forbidden` (cannot see). Reporting "the account has no
   service tokens" off the empty list is the wrong diagnosis, and it points the fix at
   creating a credential when the real job is an edit permission.
2. **Compare the `token_id` each app's policy names against the app that still works.** Two
   apps in one account routinely name *different* credentials: the host whose policy lists
   the id the CI actually holds answers 200, and the other answers 302 to the same headers.
   The working app is the reference — read its policy, then repoint the broken one at that
   same `token_id`. That is one field on one policy, not a re-built credential.
3. The app has a policy that admits it: decision `non_identity` (Service Auth), including
   `{"service_token": {"token_id": ...}}`. An email allowlist alone does not admit a machine.
4. The CI secrets are present and were set from the same credential that exists now.
5. The edge can reach the origin: the tunnel ingress hostname points at the port the stack
   actually publishes, and that port is listening.

A probe whose credential does not exist can only fail, and discovering that after the tag
means a release that cannot be verified.

## Tunnel ingress must match how the stack publishes

A stack that uses `expose: <port>` plus reverse-proxy labels listens on the container network
only — no host port exists. An ingress rule still pointing at an old host port (for example a
`127.0.0.1:<port>` left from before the stack moved behind the proxy) answers 502 on every
path while the container is healthy.

- Route the hostname to the reverse proxy instead: service `https://127.0.0.1:443` with
  `originRequest: { originServerName: "<hostname>", noTLSVerify: true }` when the proxy serves
  its default self-signed certificate. Do not route to `http://127.0.0.1:80` when the proxy
  redirects http to https — the redirect loops back through the edge.
- Confirm the container's published ports (`docker inspect -f '{{json .NetworkSettings.Ports}}'`)
  before writing an ingress rule, so the target is a port something listens on.
- Read the tunnel configuration back after the write and confirm the full ingress list, not
  just your line — the config is replaced whole, catch-all included.
