# Route one Slack app to per-agent gateways

Slack delivers each Events API payload to one of the app's open Socket Mode
connections, chosen by Slack with no channel affinity. When several OCE Agents
share one Slack app, every gateway opens its own connection and a message posted
in one Agent's channel can arrive on another Agent's gateway, where the channel
allowlist discards it. Channel allowlists admit or reject an event after it has
already reached a gateway; they cannot choose the gateway.

This recipe deploys a Slack router that owns the only Slack connection, maps the
channel ID to one gateway, and forwards the event to that Agent's gateway over
the gateway's `/slack/events` endpoint. It implements Design B: no Installation
or Helm input changes, no channel egress proxy change, and one public HTTPS
endpoint. The router service itself lives in a separate repository; this
repository owns only its deployment recipe.

## Design

```
Slack workspace
  │  HTTPS POST /slack/events, signed
  ▼
Route slack-router (edge TLS, public)
  ▼
oce-slack-routing/slack-router:8080
  │  verify X-Slack-Signature
  │  channel -> gateway id from routes.json
  ▼  HTTPS POST /slack/events, trusted private CA
Agent gateway Services (openclaw-system, port 8080)
  one entry per Agent, taken from the operator-supplied route table
```

The router listens on plain HTTP 8080; the OpenShift Route terminates TLS.
Gateways change from `mode: socket` to `mode: http` and verify the router's
requests with the Slack signing secret. Each gateway keeps its own bot token for
outbound Slack calls, so Agents remain separate pods with separate Secrets.

The route table is deployment input, not repository content. It lives in a file
on the operator's machine (for example `~/.config/slack-router/routes.json`,
mode `600`) and holds the real channel IDs and gateway URLs. The committed
`manifests/slack-router/routes-configmap.yaml` is an illustrative example of the
schema only; `scripts/prepare-slack-router --routes-file …` renders the
operator's file over it in a private output directory. The repository never
contains real channel IDs or gateway hostnames.

## Prerequisites from Phase 0

1. **Gateway ingress reachability.** An Agent gateway must serve
   `POST /slack/events` and accept a connection from outside its own namespace.
   Run the probes in `scripts/phase0-checks.sh`: a `405` or `400` response means
   the path exists and rejects the unsigned request; `404` means HTTP mode is not
   served on that port and the base URL is wrong.
2. **Trusted CA.** The router verifies the gateway certificate. The CA must come
   from the namespaced private CA Issuer used by the gateway listener, not from
   `--insecure` or a public root. `scripts/prepare-slack-router` reads it from
   the `oce-agent-gateways` Gateway's `https` listener certificate; pass
   `--ca-file` when that shape differs.
3. **Slack app.** The app can set an Events API **Request URL** and exposes its
   **Signing Secret**. Socket Mode must be turned off before Slack posts events
   to the Request URL, which is the cutover step. Keep `app_mention` and
   `message.channels` subscribed; the bot stays invited to every channel.
4. **NetworkPolicy.** The Agent gateway must permit ingress from the router
   namespace. The router's own policy permits egress only to DNS and to gateway
   pods in `openclaw-system`. Add a `namespaceSelector` to
   `manifests/slack-router/networkpolicy.yaml` for every other Agent namespace.
5. **Deployment inputs.** A router image pinned by digest, a file containing the
   Slack signing secret outside both checkouts, a JSON route table outside the
   repository, and cert-manager only if a custom host outside the cluster
   wildcard is required.

`scripts/validate-installation` is not applicable: this recipe changes no
Installation, `values.yaml` or `deploy/` input.

## Deploy the router

Run from this repository root with the dedicated cluster kubeconfig.

```bash
umask 077

export KUBECONFIG='/absolute/path/to/cluster/kubeconfig'

export SLACK_ROUTER_IMAGE='quay.io/<org>/oce-slack-router@sha256:<digest>'

export SLACK_SIGNING_SECRET_FILE="$HOME/.local/state/oce/slack-signing-secret"

export SLACK_ROUTER_ROUTES_FILE="$HOME/.config/slack-router/routes.json"

test -s "$SLACK_SIGNING_SECRET_FILE"

test -s "$SLACK_ROUTER_ROUTES_FILE"

chmod 600 "$SLACK_ROUTER_ROUTES_FILE"

oc whoami
```

## The route table

Keep the real route table outside the repository, for example at
`~/.config/slack-router/routes.json` with mode `600`:

```json
{
  "gateways": {
    "gateway-a": {
      "baseUrl": "https://gateway-a.example.invalid:8443",
      "channel": "C0EXAMPLE_TRIAGE",
      "caBundleFile": "/etc/slack-router/ca/ca.crt"
    }
  }
}
```

`scripts/prepare-slack-router --routes-file FILE` (or
`SLACK_ROUTER_ROUTES_FILE`) validates that file against the schema the router
enforces and renders it into the generated `routes-configmap.yaml`. It refuses a
missing or empty file, invalid JSON, a non-`http(s)` `baseUrl`, an empty
`gateways` map, a channel claimed by two gateways, and a file inside the
repository. It warns when the file's mode is not `600`. The committed
`manifests/slack-router/routes-configmap.yaml` is illustrative only and is never
edited by the helper.

Render into a private directory outside the checkout. The default host is
`slack-router.<cluster apps domain>`; pass `--host` to choose another name. The
helper refuses an unpinned image, an existing Secret without `--force`, and an
existing output directory without `--force`. It prints no secret values.

```bash
scripts/prepare-slack-router --routes-file "$SLACK_ROUTER_ROUTES_FILE"
```

The helper writes the routes file's content into the rendered
`routes-configmap.yaml` verbatim after validating it. Review the rendered
`routes.json` before applying; correct any mistake in the source file and render
again rather than editing the rendered copy.

Apply the prepared directory, not the template component. The template still
contains the Route host placeholder and the illustrative route table, and the
rendered directory also contains the signing Secret and gateway CA ConfigMap.

```bash
export SLACK_ROUTER_OUTPUT_DIRECTORY="${SLACK_ROUTER_OUTPUT_DIRECTORY:-$HOME/.local/state/oce/slack-router}"

# A server dry run of the whole directory needs the namespace to exist already.
oc apply -f "$SLACK_ROUTER_OUTPUT_DIRECTORY/namespace.yaml"

oc apply --dry-run=server -k "$SLACK_ROUTER_OUTPUT_DIRECTORY"

oc apply -k "$SLACK_ROUTER_OUTPUT_DIRECTORY"

oc -n oce-slack-routing rollout status deployment/slack-router --timeout=2m

export SLACK_ROUTER_HOST="$(oc -n oce-slack-routing get route slack-router -o jsonpath='{.spec.host}')"

curl -fsS "https://$SLACK_ROUTER_HOST/healthz"

curl -fsS "https://$SLACK_ROUTER_HOST/readyz"
```

Check the rendered output against the cluster with
`oc kustomize manifests/slack-router`; that offline render proves the template
is valid YAML but is not deployable until `scripts/prepare-slack-router`
substitutes the host, image and gateway URLs.

## Point the Slack app at the router

In the Slack app configuration:

1. **Event Subscriptions → Request URL**:
   `https://$SLACK_ROUTER_HOST/slack/events`. Slack sends a `url_verification`
   challenge; the router must echo the `challenge` value before the URL is
   saved.
2. Keep the bot event subscriptions already in use (`app_mention`,
   `message.channels`, and direct-message events if required).
3. Copy the **Signing Secret** into the file named by
   `SLACK_SIGNING_SECRET_FILE`; never paste it into a manifest, values file or
   command line.
4. Leave Socket Mode enabled until every Agent has been moved to `mode: http`
   and deployed. Slack does not post events to a Request URL while Socket Mode
   is enabled, so disabling Socket Mode is the final cutover action.

## Change each Agent to HTTP mode

Repeat for every Agent. Each gateway already allowlists exactly one channel; the
channel allowlist stays as it is.

1. Create or reuse an OCE Secret in the Agent's namespace holding the Slack
   signing secret. Values are write-only through the OCE API.
2. Grant the Agent's service principal (`service-agent-<agentId>`) `operate` on
   that Secret. A configuration binding alone does not deliver the value.
3. Fetch the live configuration, clone `values`, and change only the Slack
   channel settings. A configuration PATCH replaces the whole `values` document,
   so send the complete document with `expectedGeneration`.

```json
{
  "channels": {
    "slack": {
      "mode": "http",
      "enabled": true,
      "signingSecret": {
        "id": "SLACK_SIGNING_SECRET",
        "source": "env",
        "provider": "default"
      },
      "channels": {
        "C0EXAMPLE_TRIAGE": { "requireMention": true, "users": ["*"] }
      }
    }
  }
}
```

Add the binding to the same PATCH:

```json
{
  "secretBindings": {
    "SLACK_SIGNING_SECRET": {
      "source": {
        "kind": "secret",
        "namespaceId": "ns_...",
        "id": "sec_..."
      },
      "delivery": { "type": "env" }
    }
  }
}
```

Keep the existing `botToken` and `appToken` bindings. `mode: http` does not use
`appToken`, and keeping it makes the rollback PATCH a single key change.

PATCH the configuration with the complete `values` document, the complete
`secretBindings` map and the `generation` you read. A stale generation returns
`409 RESOURCE_CONFLICT` and writes nothing. Then deploy and wait for the new
revision:

```bash
: "${B:?OCE API base URL, for example the authenticated local proxy}"
: "${NS:?Agent OCE namespace id}"
: "${AGENT:?Agent id}"

curl -s -X POST "$B/namespaces/$NS/agents/$AGENT/deploy"
```

Require the new revision to report `succeeded` and its Gateway source to be
`available` before moving to the next Agent.

## Verify

1. `GET /healthz` and `GET /readyz` on the Route return 200.
2. Router logs show a channel-to-gateway decision for the test event and no
   signature failure. Logs must not contain the signing secret, request
   signatures or message bodies.
3. Mention the bot from an allowed real Slack user in each channel with a unique
   phrase, and require the reply to contain that phrase. A stored credential or a
   connected socket is not proof of delivery.
4. `POST /slack/events` for a channel absent from `routes.json` must not be
   delivered to any gateway; the router answers without forwarding.
5. Reject a request with a stale or invalid signature and confirm the router
   returns 401 and forwards nothing.
6. After all Agents are on `mode: http`, turn off Socket Mode in the Slack app
   and repeat step 3 once more.

## Roll back

Roll back one Agent at a time; Slack events then reach that Agent through the
route table again.

1. PATCH the Agent's configuration back to `mode: "socket"`, remove the
   `SLACK_SIGNING_SECRET` binding, keep `appToken`, validate, and deploy.
2. Wait until the gateway reports its Socket Mode connection, then confirm a
   mention in its channel.
3. When every Agent is back on sockets, re-enable Socket Mode in the Slack app.
4. Remove the router resources. The namespace deletion also removes the
   rendered Secret and CA ConfigMap, which are namespace-scoped.

```bash
oc delete -k manifests/slack-router
```

If you applied the rendered directory, `oc delete -k
"$SLACK_ROUTER_OUTPUT_DIRECTORY"` removes the same resources. Keep the private
output directory until the rollback is verified, then delete it.

## Security notes

- **The Route is public.** Signature verification is the authentication
  boundary: validate `X-Slack-Signature` over the raw body with
  `X-Slack-Request-Timestamp`, reject timestamps older than five minutes, and
  compare in constant time. Reject before parsing or forwarding.
- **Slack source IPs are not a control.** An optional
  `haproxy.router.openshift.io/ip_whitelist` with Slack's published ranges
  narrows exposure, but the ranges change and are not a substitute for signature
  verification.
- **Secret handling.** The signing secret lives only in `slack-router-signing`
  and in the Agents' OCE Secrets. The helper writes it to a private file and
  never prints it; do not commit the rendered directory.
- **Route table handling.** The real channel IDs and gateway URLs live in the
  operator's `routes.json` (mode `600`), not in this repository. The committed
  ConfigMap is an example; the rendered ConfigMap lands in the private output
  directory and is rendered from the operator's file.
- **Least privilege.** The router runs non-root with a read-only root
  filesystem, drops all capabilities, disables service account token
  automounting, and is admitted under the `restricted` Pod Security Standard.
- **Bounded egress.** The NetworkPolicy permits DNS and gateway pods only. The
  router has no Slack egress: Slack posts to it.
- **Upstream TLS.** The gateway CA bundle is mounted from a ConfigMap rendered
  from the private CA. Keep certificate verification enabled; never add an
  insecure-skip-verify option.
- **Image integrity.** Pin the router image by digest. The template's
  `REPLACE_ME` digest is intentional and the helper refuses to render it outside
  `--render-only`.
- **Availability.** One replica is enough for the rollout. A restart drops only
  in-flight forwards; Slack retries an unacknowledged delivery. Do not scale
  past one replica until the router service supports shared delivery state.

### Why there is no `certificate.yaml`

The Route uses edge termination, so the OpenShift ingress router serves the
cluster's wildcard certificate; cert-manager has nothing to issue for this
endpoint. The upstream gateway CA is public trust material, not a serving
certificate, and is delivered as `slack-router-gateway-ca` by the helper. If the
Route must use a host outside the cluster wildcard, add a cert-manager
`Certificate` following `manifests/widgets/certificate.yaml` and reference its
Secret from the Route before exposing the endpoint.
