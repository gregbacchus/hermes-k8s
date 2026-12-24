# hermes-k8s

Hermes Agent on the Talos home-lab cluster, with bot-marshal as its only way to the internet.

- **Hermes** runs from the community chart [jyje/hermes-agent-helm](https://github.com/jyje/hermes-agent-helm)
  (1.35.0, Hermes image `v1.1.0`), hardened to Pod Security `restricted`.
- **bot-marshal** runs beside it in the same namespace. Hermes's LLM and GitHub credentials live in
  marshal and are injected on the way out, so Hermes never holds them.
- **NetworkPolicies** deny everything in the namespace except marshal, then let Hermes reach only
  marshal and DNS.

```
             ┌──────────────── namespace: hermes (PSS restricted) ────────────────┐
 you ──NodePort 30920────▶ hermes-agent ──HTTPS_PROXY :8081──▶ marshal ──▶ allowlisted hosts
             │   (no other egress, no ingress)                (CA, secrets,     (openrouter.ai,
             │                                                 allowlist)        github.com …)
             └─────────────────────────────────────────────────────────────────────┘
```

Paperclip is out of scope for now (see [Later: Paperclip](#later-paperclip)).

## Layout

| path | what it is |
|---|---|
| `talos/flannel-network-policies.yaml` | Talos patch so Flannel enforces NetworkPolicy |
| `namespace.yaml` | `hermes` namespace with Pod Security `restricted` |
| `bot-marshal/` | kustomization: marshal Deployment, config, Hermes profile, NetworkPolicies |
| `hermes/values-talos.yaml` | hardened Hermes values (image, storage, Webapp, security context) |
| `hermes/values-bot-marshal.yaml` | proxy settings, CA trust, labels for the policies |
| `access/webapp.yaml` | NodePort 30920 for the Webapp, LAN-only; NetBird rule ready to uncomment |

## Prerequisites

- `kubectl`, `helm` (v3.8+ for OCI charts), `talosctl` and Nushell on your machine.
- The `marshal` CLI, only to create the CA once. Build it from
  [gregbacchus/bot-marshal](https://github.com/gregbacchus/bot-marshal) (`cargo build --release -p marshal-cli`).
- A default StorageClass on block storage (local-path, OpenEBS, Longhorn, Ceph RBD...), not NFS:
  Hermes keeps SQLite in WAL mode. Talos ships none; see
  [Talos local storage](https://docs.siderolabs.com/kubernetes-guides/csi/local-storage).
- A CNI that enforces NetworkPolicy. **Talos's default Flannel does not, until step 1.**
  Cilium and Calico do already.

```nu
kubectl get storageclass   # one should say (default)
```

## 1. Make the cluster enforce NetworkPolicy (Flannel only)

Without this, every policy below is accepted and ignored, and `HTTPS_PROXY` is only a request.

Talos 1.14+ (for 1.13, use the legacy snippet in the file's comments):

```nu
let nodes = "10.0.0.11,10.0.0.12,10.0.0.13"   # all your nodes
talosctl --nodes $nodes patch mc --patch @talos/flannel-network-policies.yaml
```

[Talos: Flannel](https://docs.siderolabs.com/kubernetes-guides/cni/flannel) has the details. Step 6
checks that it took effect.

## 2. Namespace

```nu
kubectl apply -f namespace.yaml
```

## 3. bot-marshal

Create marshal's CA once, on your own machine. The key goes only into marshal's Secret; Hermes gets
the certificate.

```nu
mkdir ca
"tls:\n  ca_cert: ca/ca.crt\n  ca_key: ca/ca.key\nprofile:\n  default_action: deny\n" | save -f ca/ca-init.yaml
marshal --config ca/ca-init.yaml ca init

kubectl -n hermes create secret generic marshal-ca --from-file=ca.crt=ca/ca.crt --from-file=ca.key=ca/ca.key
kubectl -n hermes create configmap marshal-ca-cert --from-file=ca.crt=ca/ca.crt
```

`ca/` is gitignored. Keep `ca/ca.key` somewhere safe or delete it once the Secret exists: whoever has
it can impersonate every site Hermes reaches.

The real credentials go to marshal:

```nu
let openrouter = (input -s "OpenRouter API key: ")
let github = (input -s "GitHub token (fine-grained, your repos only): ")
let management = (random chars --length 40)
kubectl -n hermes create secret generic marshal-env $"--from-literal=MARSHAL_MANAGEMENT_KEY=($management)" $"--from-literal=OPENROUTER_API_KEY=($openrouter)" $"--from-literal=GITHUB_TOKEN=($github)"
```

Using Anthropic or OpenAI instead? Swap the host and secret in `bot-marshal/profiles/hermes.yaml`
(alternatives are in its comments), store that key here instead, and change `config.model.provider`
in `hermes/values-talos.yaml`. No GitHub? Delete the two GitHub secrets and hosts from the profile
and leave `GITHUB_TOKEN` out.

```nu
kubectl apply -k bot-marshal
kubectl -n hermes rollout status deploy/marshal
```

## 4. Hermes's own Secret

Hermes gets no real keys. The provider variable is a placeholder that marshal overwrites; the
username and password protect the Webapp.

```nu
let password = (random chars --length 32)
kubectl -n hermes create secret generic hermes-env "--from-literal=OPENROUTER_API_KEY=injected-by-marshal" "--from-literal=HERMES_DASHBOARD_BASIC_AUTH_USERNAME=greg" $"--from-literal=HERMES_DASHBOARD_BASIC_AUTH_PASSWORD=($password)"
print $"Webapp password: ($password)"
```

## 5. Install Hermes

Set your model in `hermes/values-talos.yaml` (`config.model.default`) first. Then render and
server-side dry-run before the real install:

```nu
let chart = "oci://ghcr.io/jyje/hermes-agent-helm/hermes-agent"
let values = ["-f" "hermes/values-talos.yaml" "-f" "hermes/values-bot-marshal.yaml"]

helm template hermes-agent $chart --version 1.35.0 -n hermes ...$values | kubectl apply --dry-run=server -f -
helm upgrade --install hermes-agent $chart --version 1.35.0 -n hermes ...$values --wait --timeout 10m
```

The first start can take a few minutes while Hermes syncs its bundled skills onto the volume.

## 6. Check the lockdown

```nu
# Policy enforcement: going around the proxy must fail (times out).
kubectl -n hermes exec deploy/hermes-agent -- curl -sS --max-time 5 --noproxy '*' https://example.com

# Through marshal, a host not on the allowlist is refused.
kubectl -n hermes exec deploy/hermes-agent -- curl -sS --max-time 5 https://example.com

# Through marshal, an allowed host works (expect 200).
kubectl -n hermes exec deploy/hermes-agent -- curl -sS -o /dev/null -w "%{http_code}\n" https://openrouter.ai/api/v1/models

# marshal's decisions, one JSON line each.
kubectl -n hermes logs deploy/marshal --tail 20
```

If the first command gets a response, NetworkPolicy isn't enforced: go back to step 1.

## 7. Use it

Set your LAN subnet in `access/webapp.yaml` (the `ipBlock` line), then:

```nu
kubectl -n hermes apply -f access/webapp.yaml

# The node running Hermes: externalTrafficPolicy Local means only that node answers on 30920.
let node = (kubectl -n hermes get pod -l app.kubernetes.io/name=hermes-agent -o jsonpath="{.items[0].status.hostIP}")
print $"http://($node):30920"
```

Open that address and sign in as `greg` with the password from step 4. The old dashboard on 9119 is
deprecated upstream and left off.

Plain `http://` to a LAN IP works, but browsers switch off secure-context features there: Hermes's
Agent Screen viewer, microphone, clipboard paste and notifications. `kubectl -n hermes port-forward
svc/hermes-webapp 9120:9120` and http://localhost:9120 keeps them, as does HTTPS later.

**Later, through NetBird:** uncomment the NetBird rule in `access/webapp.yaml`, matching your
NetBird pod's namespace and labels, and reach `hermes-webapp.hermes.svc:9120` (or its ClusterIP)
over NetBird. Once that works you can set the Service `type: ClusterIP` and delete the LAN rule, so
nothing on the LAN can reach it directly.

Hermes's CLI inside the pod:

```nu
kubectl -n hermes exec -it deploy/hermes-agent -- hermes
```

## Day-to-day

**Let Hermes reach another host:** add it to `bot-marshal/profiles/hermes.yaml`, add a secret entry if
it needs a credential, then `kubectl apply -k bot-marshal`. The ConfigMap name changes, so marshal
restarts with the new profile.

**Upgrade Hermes:** bump `image.tag` (and the init container's image in `values-bot-marshal.yaml`),
check the chart's changelog, rerun step 5. One gateway per data volume, so the rollout is Recreate.

**Upgrade marshal:** bump the image in `bot-marshal/marshal.yaml`, `kubectl apply -k bot-marshal`.

**Back up:** everything Hermes knows is on the `hermes-agent` PVC (`/opt/data`).

## Why it's built this way

- **The chart's own NetworkPolicy stays off.** It always adds an internet rule (`0.0.0.0/0`), and
  policies add up, so turning it on would reopen the internet whatever the other policies say.
- **One namespace.** bot-marshal's policies match pods by label inside their own namespace.
- **`terminal.backend: local`.** Hermes runs tool commands in its own container. The Docker backend
  would need a privileged Docker-in-Docker sidecar sharing `/opt/data` (a separate DinD service can't
  see Hermes's bind-mount paths), which would drop the namespace to Pod Security `privileged`. The pod's lockdown is the sandbox: non-root uid 10000, read-only root filesystem, no
  capabilities, no service-account token, no network but marshal.
- **CA trust.** marshal intercepts TLS. Hermes's Python trusts `SSL_CERT_FILE` on top of the system
  store; git, curl and pip get a bundle built by an init container; Node gets `NODE_EXTRA_CA_CERTS`.
- **No real keys in Hermes.** A prompt-injected Hermes can print its environment and find only a
  placeholder.
- **Helm replaces arrays.** `values-bot-marshal.yaml` repeats the volume lists from
  `values-talos.yaml` on purpose; keep them in step if you edit either.

## What won't work under this lockdown

These Hermes features ignore `HTTPS_PROXY`, so they're blocked rather than leaking: the Telegram,
Photon and A2A platform adapters, Nous Portal experiments, and gateway connections over SSH.
`git` over SSH is blocked too; use HTTPS remotes (marshal injects the token).

## Tightening further

- **DNS as a leak path:** delete the DNS rule in `bot-marshal/network-policies.yaml` and set
  `HTTPS_PROXY`/`HTTP_PROXY` to marshal's Service IP (`kubectl -n hermes get svc marshal`).
- **Request checks:** bot-marshal's `dlp` and `rules` layers can stop a credential going out or
  limit write methods; see `config/profiles/coding-agent.yaml` in the bot-marshal repo.

## Troubleshooting

| symptom | likely cause |
|---|---|
| pod rejected with a Pod Security message | a values file lost the security context; check both are passed |
| Hermes crashes at start, s6 errors about `/run` | `/run` not writable or mounted `noexec`; the tmpfs mounts are missing |
| TLS / certificate errors in Hermes logs | `marshal-ca-cert` missing or out of date vs. the marshal-ca Secret |
| `403`/refused for a host you need | it's not in `profiles/hermes.yaml`; marshal's log names the host |
| PVC stays Pending | no default StorageClass |
| marshal won't start, complains about `state_dir` | the volume's permissions changed; it needs `fsGroupChangePolicy: OnRootMismatch` |

## Later: Paperclip

To add Paperclip as Hermes's board, allow the Paperclip host in `profiles/hermes.yaml` and inject its
board-scoped API key from `marshal-env` the same way as the LLM key.

## What was and wasn't checked

Checked: both values files against the chart's `values.schema.json`; `bot-marshal/config.yaml` and the
Hermes profile with `marshal config check` (v0.14.0 source); a local marshal run with this config
allowed `openrouter.ai`, refused `example.com`, and loaded all three injected secrets.

Not checked: a real `helm template` render, an install on Talos, the `ghcr.io/gregbacchus/marshal:0.14.0`
image tag being published, Hermes starting with a placeholder provider key, and the NodePort with
`externalTrafficPolicy: Local` matching the LAN rule under Flannel's policy enforcement. Step 6 is the test for the important part.
