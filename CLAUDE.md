# CLAUDE.md

## What this is

gs-farm.net homelab — a single-node Talos Linux Kubernetes cluster managed
via GitOps (Flux CD). This file orients Claude Code sessions working in this
repo on `gsfarmctl`. For hardware inventory, tool versions, disk layouts,
backup restore procedures, and the running outstanding-items list, see
`CLUSTER.md` in this repo (or the copy kept in the Claude.ai project) — this
file covers working conventions, not the full reference.

## Environment

- **Cluster**: `talos-iok-xpu`, single-node Talos Linux at `10.0.10.10`,
  Talos v1.12.6 / Kubernetes v1.35.2
- **Control host**: `gsfarmctl` (this machine) — Debian 12, user `stecktf`
- **Storage**: TrueNAS SCALE `storage1` — `10.0.0.169` (base) /
  `10.10.10.110` (VLAN10, used for the 10Gb NFS StorageClasses)
- **GitOps**: Flux CD watches `github.com/tomsnj/cillflux` (private),
  secrets encrypted with SOPS/age
- **Tooling**: `talosctl`, `kubectl`, `flux`, `helm` — all already
  configured on this host; nothing to set up

## Core workflow rules

1. **GitOps only.** Persistent changes go through this repo: edit, commit,
   push, let Flux reconcile. Direct `kubectl apply`/`edit`/`delete` against
   the live cluster is for temporary diagnosis only — if it needs to stick,
   it needs a matching commit here, or it should be reverted.
2. **Verify before claiming done.** After something reconciles, check it
   against the live cluster (`kubectl get`, `flux get`, logs, etc.) and show
   the actual output. Don't infer success from the diff alone.
3. **Private repo — don't trust GitHub search.** The GitHub API/web search
   doesn't work reliably against this private repo. Use `grep -rn` locally
   in `~/cillflux` instead.
4. **`vi`, not `nano`**, for any interactive editing.
5. **Document non-trivial changes.** After anything significant, offer a
   dated `CLUSTER-doc-updates-YYYY-MM-DD.md` — a drop-in section in the
   style of the existing ones, not a rewrite of the whole doc.

## Guardrails

- Ask before anything destructive against the live cluster — deleting
  resources, scaling to zero, `zfs rollback`, forced pod deletion — even
  routine-seeming ones. This is live household infrastructure (DNS,
  password manager, cameras, SSO).
- Never print decrypted contents of `*.sops.yaml` files or the age private
  key. Ciphertext is fine to read and reference by name.
- Treat `kubernetes/flux/vars/cluster-settings.yaml` and everything under
  `kubernetes/apps/` as production config, not a scratchpad.
- Default to normal permission mode (ask before running/editing) unless
  told otherwise for the session.

## Known gotchas (don't rediscover these)

- Flux silently reverts manual patches — e.g. `spec.paused: true` on a
  Volsync `ReplicationSource`. Suspend the owning Kustomization first:
  `flux suspend kustomization cluster-apps -n flux-system`.
- Volsync mover pods run under a `Job` with independent retry/backoff —
  scaling the Volsync controller to zero doesn't stop retries; delete the
  `Job` itself.
- `kubectl debug --target` shares the process namespace only, not volume
  mounts — use explicit `hostPath` mounts for real filesystem access.
- Only `kube-system` is PSA-exempted for privileged pods — use it for
  debug/maintenance pods needing elevated access.
- Flux `postBuild` substitution applies to **every manifest the
  Kustomization renders**, including a ConfigMap that a HelmRelease later
  consumes via `valuesFrom`. Both such ConfigMaps in this repo rely on
  it and work: `cilium-values` resolves `${CLUSTER_CIDR}` to
  `10.42.0.0/16` and `kube-prometheus-stack-values` resolves
  `prometheus.${SECRET_DOMAIN}` to `prometheus.gs-farm.net` (verified
  against the live ConfigMaps and `cilium-config`, 2026-09-24). So
  putting variables in a `valuesFrom` ConfigMap is fine, and there is no
  need to duplicate them into `spec.values`.
  What does **not** get substituted is anything Flux never renders: a
  ConfigMap produced by the Helm chart's own templates, one created
  outside Flux (`kubectl`, another tool), or one in a Kustomization
  without `postBuild.substituteFrom`. That last case is the likely
  original culprit — the substitution is a property of the owning
  Kustomization, not of `valuesFrom`. Check with
  `kubectl get kustomization -n flux-system <name> -o jsonpath='{.spec.postBuild.substituteFrom[*].name}'`,
  then confirm the rendered ConfigMap holds a real value rather than a
  literal `${VAR}`.
- Editing a `valuesFrom` ConfigMap does **not** trigger a Helm upgrade.
  Flux applies the ConfigMap immediately and the Kustomization goes
  `Ready`, so the change looks deployed — but the HelmRelease keeps
  serving its previous rendering until its own `interval` elapses (30m
  for `kube-prometheus-stack`). Symptom: the ConfigMap holds the new
  value while the workload is untouched, with no error anywhere. Force
  it with
  `flux reconcile helmrelease <name> -n <namespace>`; `flux reconcile
  kustomization` is not enough. Same family as the Vaultwarden
  `config.json` trap — the diff deployed, the behaviour didn't.
- kube-prometheus-stack's `*SelectorNilUsesHelmValues: true` settings
  make Prometheus select **only** resources labelled
  `release: kube-prometheus-stack`. Anything defined outside the chart is
  silently ignored: the ServiceMonitor or PrometheusRule exists, `kubectl
  get` lists it, and no target or rule group ever appears. On 2026-09-24
  that was 14 of 24 ServiceMonitors and both hand-written
  PrometheusRules. They are now `false` (select everything). If a new
  app's metrics never show up, check these before debugging the exporter:
  `kubectl get prometheus -n observability kube-prometheus-stack -o jsonpath='{.spec.serviceMonitorSelector}'`
  and compare `kubectl get servicemonitors -A` against the live target
  list from `/api/v1/targets`.
- When replacing kube-prometheus-stack's default Alertmanager route,
  **`InfoInhibitor` must be null-routed alongside `Watchdog`** — the
  chart's default matcher is `alertname =~ "InfoInhibitor|Watchdog"`.
  `InfoInhibitor` is not an alert: it fires whenever any `severity=info`
  alert is firing in a namespace with nothing warning-or-critical, and
  exists only to drive the inhibit rule that silences info alerts. Route
  it anywhere real and it mails on every transition, as often as the
  noisiest info alert in the cluster — 83 emails in under a day on
  2026-09-24, roughly one every ten minutes, doubled by
  `send_resolved`. Carry over the chart's three `inhibit_rules` too
  (critical over warning+info, warning over info, InfoInhibitor over
  info); without the third the whole mechanism is inert. Check what a
  live alert will actually do with
  `curl -sk --resolve alertmanager.gs-farm.net:443:10.0.10.1 'https://alertmanager.gs-farm.net/api/v2/alerts?active=true&inhibited=true'`
  (Since kube-prometheus-stack 96.x the Alertmanager image is distroless — no shell or `wget` in the pod, so the old `kubectl exec ... wget` form fails. The ingress path is the replacement; the `--resolve` pins the internal LB because Pi-hole's wildcard covers the name anyway.)
  and read the `receivers` field — the route matters more than the rule.

- After TrueNAS interface changes, NFS may bind to only the most recently
  configured interface — clear with
  `sudo midclt call nfs.update '{"bindip": []}'`.
- Renovate's strict YAML parser crashes on aliases referenced before their
  anchors are defined.
- **Immich's `duplicateDetection` skips any asset that belongs to a
  stack**, in both `force` modes, and gives no signal that it did —
  `asset_job_status.duplicatesDetectedAt` simply stays NULL forever.
  Established 2026-09-26 by a full `force: true` sweep of all 33,041
  assets. Afterwards, of the timeline images holding a CLIP
  embedding: **30,922 unstacked were detected with none missing,
  while 738 of the 752 stacked were not.** So a population of
  permanently-NULL `duplicatesDetectedAt` rows is expected and
  correct, not a backlog — a stack is already the statement that
  those assets are known duplicates of one another. **Do not read
  that NULL count as a gap.** It was misdiagnosed here first, on the
  strength of 704 of them dating from the Google Takeout import
  window — which is really just when the stacks were created.
  Always break the count down by `asset."stackId" IS NOT NULL`
  before concluding anything:
  `SELECT (a."stackId" IS NOT NULL) AS stacked,`
  `(js."duplicatesDetectedAt" IS NOT NULL) AS detected, count(*)`
  `FROM asset a LEFT JOIN asset_job_status js ON js."assetId"=a.id`
  `LEFT JOIN smart_search ss ON ss."assetId"=a.id`
  `WHERE a."deletedAt" IS NULL AND a.type='IMAGE'`
  `AND a.visibility='timeline' AND ss."assetId" IS NOT NULL GROUP BY 1,2;`
  Two genuine exclusions to keep separate from this: hidden
  motion-photo videos (871 here) are never detected because
  detection is image-only, and 13 images carry no CLIP embedding at
  all, so they are invisible to duplicate detection *and* smart
  search. Cost note: that full 33,041-asset sweep never took the
  node past a 70% CPU warn threshold and ended with CPU at 12% — a
  full reprocess is far cheaper than it sounds, and
  `scripts/immich-job-watchdog.py` will pause the queues if a future
  one behaves differently.
- **Copy photo staging folders with `scp -rp` or `rsync -a`, never plain
  `scp -r`.** For any file without an EXIF date, the file mtime is the
  *only* remaining date source: `immich-go` sends it as `FileDate`, and
  Immich files the asset in the timeline by it. A plain `scp -r` resets
  every mtime to the moment of the copy, so those assets land under
  today's date with nothing to flag it — the import reports 100%
  success. Hit on 2026-09-26 with an Apple Photos export: 44 of 183
  files had no EXIF date and no parseable date in the name
  (`IMG_1432.JPG`), and all 183 mtimes had collapsed to two timestamps
  a minute apart. Re-transferred with `-p`, and the mtimes of the 139
  files that *did* carry EXIF matched their EXIF to within **1 second**
  (median 0) — which is what proves the mtime is the capture date
  rather than an export artifact, and therefore that the other 44 can
  be trusted. Check before importing:
  `find <dir> -type f -printf '%TY-%Tm\n' | sort | uniq -c` — a single
  clump means the dates are gone.
  Note `--date-from-name` only rescues files whose *name* carries a
  timestamp, and XMP sidecars do not help: immich-go v0.32.0 logs
  `discovered sidecar` but still reports `CaptureDate=0001-01-01`,
  under both the `IMG_1433.xmp` and `IMG_1433.JPG.xmp` conventions.
- **An auto-updating mobile client will outrun a server pinned in git,
  and the failure surfaces as a vague in-app error.** The Immich server
  version lives in this repo; the Play Store moves the Android app on
  its own schedule. On 2026-09-27 renaming an album from the phone gave
  only "unable to change the title" — server v3.1.0, app
  `immich-android/3.2.1`. v3.2.0 made `album.description` nullable and
  the newer client duly sends `null`, which the older zod schema
  rejected: `400 Invalid input: expected string, received null`. The
  Immich server log showed **nothing** at the default `log` level, so
  the diagnosis came from the ingress access log, which records method,
  status, path and user-agent as JSON:
  `kubectl logs -n network deploy/nginx-external-controller --since=24h | grep '"path": "/api/albums'`
  Two things to know before reaching for that. The phones reach Immich
  through the **external** ingress (Cloudflare tunnel) while browsers on
  the LAN use the internal one — grepping only `nginx-internal` finds
  nothing and looks like the request was never sent. And the log is JSON
  with separate `method` and `path` fields, so the obvious
  `grep '"PATCH /api/albums'` matches nothing either. Summarise client
  versions in one pass by counting the `http_user_agent` field; that is
  what showed all four household accounts were already on 3.2.1. Immich
  does not support a split client/server pair, so treat app-version
  drift as a reason to upgrade, not as an app bug.
- **A HelmRelease that overrides only `image.tag` is invisible to
  Renovate.** Its `helm-values` manager needs a `repository` + `tag`
  pair to build a dependency name; with the repository coming from the
  chart default there is nothing to match, no PR is ever opened, and
  nothing reports the silence. Immich sat on a July release for seven
  weeks that way and was found only when a client outran it (above).
  Where the tag is shared you cannot simply add a repository: Immich's
  `controllers.main.containers.main` is handed to both the server and
  machine-learning sub-charts, so one repository there would drag
  machine-learning onto the server image. Use the regex customManager in
  `.github/renovate.json5` instead — and **quote the value**, because
  its matchString captures `"(?<currentValue>.*)"`, so an unquoted tag
  matches nothing while looking perfectly tracked. Test the regex
  against both spellings before trusting it. Sweep for others by
  comparing running images against tags Renovate has ever proposed:
  `kubectl get deploy -A -o jsonpath='{range .items[*]}{.spec.template.spec.containers[*].image}{"\n"}{end}' | sort -u`
- `home-operations` images aren't published with semver tags — pin by
  digest (`@sha256:...`), which Renovate's docker datasource handles fine.
- Files with `600` permissions block reads as non-root UID in CI — sweep
  periodically: `find kubernetes/ -name "*.yaml" -perm 600`.
- A DNS outage during Helm remediation can deadlock CoreDNS recovery —
  break it by manually applying a `kube-dns` Service + CoreDNS Deployment
  with correct labels before retrying Helm.
- Use the TrueNAS CLI shell (option 7,
  `network interface update/create ... commit ... checkin`) for
  multi-interface reconfiguration, not the web UI.
- NFS over the 10Gb link performs at parity with local disk for this
  workload — the real ceiling is HDD mirror vdev IOPS (~78 combined). The
  ZFS special vdev doesn't help HDD-seek-bound workloads like Frigate
  recording.
- A new Mac (or freshly installed browser) failing to reach any
  `*.gs-farm.net` admin console with a low-level error
  (`ERR_ADDRESS_UNREACHABLE`), while `curl`/`ping`/`dig` from Terminal
  work fine — check System Settings → Privacy & Security → Local
  Network for that browser before chasing DNS/VLAN theories. Terminal
  gets this macOS permission by default; browsers often don't until
  granted. Also: `ping` failing to a Cilium L2-announced LB IP
  (redirect, then "Destination Host Unreachable") is expected and not
  a real problem — Cilium only load-balances TCP/UDP on real Service
  ports, not ICMP; test with `curl`/`nc` against the actual port
  instead.
- Vaultwarden persists any setting ever changed via its Admin Panel to
  `config.json` on its PVC, and that **silently overrides the
  matching HelmRelease env var from then on** — Vaultwarden logs a
  `[WARNING]` listing the overridden vars on startup, easy to miss. A
  git change to one of these env vars can look like it deployed fine
  (pod healthy, no errors) while having zero actual effect. Check what's
  really live with `kubectl exec -n vaultwarden <pod> -- grep -o
  '"KEY":[^,]*' /data/config.json` (skip `admin_token`,
  `smtp_password`, `sso_client_secret`) — if a setting's ever been
  touched in the Admin Panel, change it there too, not just in git.
- Pi-hole's `address=/domain/ip` (in `customDnsmasq`) only overrides
  A/AAAA queries — it does nothing for the newer HTTPS/SVCB record
  type. Without a matching `local=/domain/` entry, a query for that
  type falls through to the public upstream and returns Cloudflare's
  real HTTPS record (advertising ECH + HTTP/3 for their actual edge),
  which internal nginx supports neither. Chrome-family browsers
  (Brave) use that record for connection setup and fail in confusing,
  seemingly-unrelated ways (`ERR_ADDRESS_UNREACHABLE`,
  `ERR_QUIC_PROTOCOL_ERROR`, `ERR_ECH_FALLBACK_CERTIFICATE_INVALID`)
  — Safari doesn't, which is why "it works in Safari but not Brave"
  doesn't necessarily mean a Brave-specific setting is at fault.
  Always pair `address=/domain/ip` with `local=/domain/` for any
  internally-overridden `*.gs-farm.net` domain.
- `gsfarmctl` does **not** use Pi-hole for DNS, and must not. Until
  2026-09-25 its `/etc/resolv.conf` pointed straight at `8.8.8.8`, so
  no `*.gs-farm.net` name resolved from the control host at all — which
  is the real reason so much diagnosis here has gone through
  `kubectl port-forward`. It now runs its own loopback dnsmasq carrying
  the same two directives Pi-hole serves
  (`scripts/setup-gsfarmctl-dns.sh`, revert with `--revert`).
  Do not "simplify" this to `nameserver 10.0.10.6` with a public
  fallback: **glibc falls through to the next `nameserver` only after a
  timeout, and re-pays it on every lookup**, so cluster maintenance
  would add ~5s to every public DNS query on this host. The
  `127.0.0.1` → `1.1.1.1` fallback that is there does not have that
  problem — a dead loopback resolver *refuses* instantly rather than
  dropping, and glibc moves on with no delay. Also note `no-resolv` in
  the dnsmasq config is load-bearing: Debian's dnsmasq otherwise reads
  `/etc/resolv.conf` for upstreams, which now points at itself.
- Alertmanager has a UI at `alertmanager.gs-farm.net` as of
  2026-09-25 (internal class). Before that it was ClusterIP-only and
  the hostname 404'd — the Pi-hole wildcard resolved it, so it looked
  exposed and was not. **It is not read-only**: anyone on the LAN can
  create a silence, the same trust boundary that already exposes
  Prometheus's admin API. Grafana has an Alertmanager datasource
  pointed at it. Note Grafana can list Prometheus *rules* read-only
  through the Prometheus datasource alone, which looks like alerting
  visibility but shows no silences and no inhibition state.
  Ingresses here carry no `secretName` on purpose — `nginx-internal`
  sets `default-ssl-certificate: network/gs-farm-net-production-tls`,
  a `*.gs-farm.net` wildcard.
- Because Pi-hole wildcards `address=/gs-farm.net/10.0.10.1`, **every**
  name under the domain resolves and reaches nginx — so a successful
  lookup and a TCP response prove nothing about whether the route
  exists. Three hosts were reachable-looking and broken in one week
  (2026-09-25): `alertmanager` 404'd with no Ingress at all, `alloy`
  503'd pointing at a closed Service port, and `prometheus` was fine
  but unresolvable from gsfarmctl. Check the status code, not the
  resolution: anything on the internal class should answer 200/302, and
  a 404 or 503 means the route is wrong rather than the app being down.
- **Renovate rewrites its PR branches in place, and the title changes
  with them.** On 2026-09-26 PR #974 was reviewed as
  `kube-prometheus-stack v91.5.3` (a *patch*) and merged minutes later
  as `v91.6.0` (a *minor*) — Renovate had force-updated the branch in
  between. Nothing caught it, because `merge` re-runs the mechanical
  criteria against the **live** head and the new commit was
  independently green, CLEAN and non-major. The criteria were never
  the problem: what was missing was any link between the head whose
  *changelog* was read and the head that merged, and reading the
  changelog is the one criterion in this file that cannot be
  automated. `check` now records the head SHA it evaluated (in
  `~/.local/state/weekly-renovate-review/reviewed.json`) and `merge`
  refuses if the branch has moved since, printing both. A `merge` with
  no recorded `check` is also refused. `--force` overrides both — and
  skips the changelog criterion with them. The hint that day was in
  the first `git pull`: `renovate/… (forced update)`. It happened again on
  2026-10-17: #1013's head moved (`c17095e70` to `0d6c877bd`) after #1011
  merged, so it was re-reviewed before merging. A merge done outside the
  script (see "PRs the script refuses") should be **pinned to the reviewed
  head**, `-f sha=<head>` on the merge API call, which fails if the branch
  was rewritten after review.
- The Alloy chart's ingress backend port is `faroPort`, its only knob
  for that, defaulting to `12347` (the Faro browser-telemetry
  receiver). Faro is not enabled here, so the Service opens only
  `http-metrics` on `12345` and the default pointed at a port that did
  not exist. It is set to `12345` deliberately — do not "correct" it
  back to a Faro port without also enabling a Faro receiver.
- Wiring a new app to Keycloak SSO (per-app realm pattern, e.g.
  `vaultwarden`, `grafana`) means creating a **brand new, empty**
  realm — it has zero users even though `master`/other realms have
  yours. Creating the client and getting a valid OIDC handshake is not
  enough; login will keep silently rejecting correct-looking
  credentials until a user is created *in that specific realm*
  (`kcadm.sh create users -r <realm> ...` + `set-password ... --temporary`
  to hand off a one-time password without ever knowing the user's real
  one). Hit this with Grafana on 2026-09-07; will hit it again for
  Forgejo unless remembered.
- A Helm chart's version and the application it deploys are different
  things, and they publish **separate release notes**. A *minor* chart
  bump can carry a *major* app behaviour change, so reading only the
  chart changelog is not enough — check the app release notes for the
  version that chart actually deploys. This cost nine minutes of public
  DNS on 2026-09-23: external-dns chart 1.22.0's notes listed exactly
  one breaking change (`policy` now required, which we already
  satisfied), while the record-deleting annotation-prefix change was
  documented solely in the app v0.22.0 notes.
- external-dns is pinned to
  `--annotation-prefix=external-dns.alpha.kubernetes.io/` because
  v0.22.0 changed the default to `external-dns.kubernetes.io/` with no
  fallback. **Do not remove that flag** without first migrating every
  `external-dns.alpha.kubernetes.io/*` annotation in the repo — orphaned
  annotations make external-dns lose its CNAME targets, try to publish
  the ingress's private LB IP as a proxied A record (Cloudflare rejects
  with code 9003), and **delete the existing records**. It deletes
  before it creates, so a failed create leaves nothing behind, and it
  does not self-heal.
- A `HelmRelease` with no `chart.spec.version` resolves `*` and pulls
  the newest chart in the repo on **every reconcile** — unattended
  upgrades with no PR, and invisible to Renovate, which cannot propose
  a bump when there is no version to bump. Watch for a mis-indented
  `#      version:` *inside* `chart.spec`: it reads as pinned at a
  glance but is only a comment. Grafana, Alloy and Pi-hole were all
  floating this way until 2026-09-23. Sweep with
  `kubectl get helmcharts -A | awk '$3=="*"'`.
- A Flux `HelmRelease` can sit `Stalled: True (MissingRollbackTarget)`
  indefinitely while the app runs perfectly on its last good revision.
  Nothing alerts, and it silently refuses all further updates.
  `flux get helmreleases -A` renders it as `Unknown`, which reads like
  a transient "reconciliation in progress" — Grafana hid in that state
  for nine days. Changing the spec clears it.
- There are **two** `GitRepository` sources: `flux-system` and
  `home-kubernetes`. Most app Kustomizations track `home-kubernetes`, so
  `flux reconcile source git flux-system` reports success while leaving
  them on the previous commit. If a pushed change will not appear,
  check the revision column of `flux get kustomizations -A` for a split,
  and reconcile the source that actually owns it.
- Two Kustomizations quietly managed Flux's own components for 172
  days: `flux` (the `flux-manifests` OCI artifact, patched to cpu
  2/2Gi with `--concurrent=8` and the API-QPS bumps) and
  `flux-system`/`cluster` (the checked-in
  `kubernetes/flux/flux-system/gotk-components.yaml`, stock 1/1Gi and
  unpatched). Both reconciled every 10m, so the controller pod
  template was rewritten continuously — a new ReplicaSet and a new pod
  each time, **deployment revision 142326** on kustomize-controller,
  about 34 rollouts an hour. Every symptom was downstream and looked
  like something else: `CPUThrottlingHigh` flapping in `flux-system`
  (startup throttling on pods seconds old), the tuning only in effect
  half the time, and controllers that were always mid-restart when
  anything else went wrong. Nothing alerted, because at any instant
  every Deployment was `1/1` and every Kustomization `Ready`.
  Resolved 2026-09-25 by deleting `gotk-components.yaml` — Flux now
  comes from the OCI artifact alone, and a version bump is a one-line
  tag change Renovate can track instead of a `flux bootstrap` re-run.
  The general check: `kubectl get deploy -A -o custom-columns=\
  'NS:.metadata.namespace,NAME:.metadata.name,REV:.metadata.annotations.deployment\.kubernetes\.io/revision'`
  and look for a revision count that cannot be explained by the number
  of times anyone has actually changed that Deployment.
- Flux computes pruning by diffing a Kustomization's **previous
  inventory** against the newly applied set, so *removing* a resource
  from a path deletes it — even if another Kustomization also manages
  it. `flux-system` and `cluster` shared 29 objects with `flux`,
  including the `flux-system` Namespace and all 11 Flux CRDs; dropping
  `gotk-components.yaml` with `prune: true` would have collected those
  CRDs and cascade-deleted all 38 Kustomizations, 28 HelmReleases and
  24 HelmRepositories in the cluster. Safe handover is three commits:
  set `prune: false` on every Kustomization applying that path, then
  remove the resources and verify the survivors, then restore
  `prune: true` — by which point the stored inventory already matches,
  so there is nothing to collect. Check for overlap first with
  `kubectl get kustomization -n flux-system <name> -o jsonpath='{.status.inventory.entries[*].id}'`
  on both sides and compare.
- Pod `STATUS` is not readiness. A pod that is `Running` but `0/1`
  passes a naive `STATUS != Running` check while being entirely
  unavailable — cluster DNS was down mid-CoreDNS-rollout on 2026-09-23
  while exactly such a check reported healthy. Compare the READY
  columns instead:
  `kubectl get pods -A --no-headers | awk '{split($3,r,"/"); if ($4!="Completed" && (r[1]!=r[2] || $4!="Running")) print}'`.
  For network-layer charts, readiness still is not enough — test the
  data path. Cilium's L2-announced LB IPs do not answer ICMP, so use
  `nc -z <ip> <port>` against the real Service port.
- `flux diff kustomization` compares the **HelmRelease CR**, not what
  the chart renders, so for a chart version bump it proves almost
  nothing. To see the real effect, `helm template` both versions
  against the live values and diff the output. Expect two false
  positives: unsubstituted `${VAR}` (a local build skips Flux's
  `postBuild` envsubst) and a stale PR branch appearing to revert a
  newer merge (check with `git merge-tree --write-tree main <branch>`).
  Note that not every HelmRelease keeps values in `spec.values` —
  `kube-prometheus-stack` uses `valuesFrom` the
  `kube-prometheus-stack-values` ConfigMap (key `values.yaml`), and a
  jsonpath on `.spec.values` returns empty, so a render built from it
  silently uses chart defaults and proves nothing.
- `crds: CreateReplace` on a HelmRelease satisfies the "run these ten
  `kubectl --server-side` commands" step that kube-prometheus-stack
  majors ship with — verified on the 89→91 jump, where all ten
  `monitoring.coreos.com` CRDs went 0.93.1 → 0.94.1 automatically. It
  works because those CRDs are unlabelled (installed from the chart's
  `crds/` directory, so not Helm-owned) and single-version. Confirm
  both before relying on it for another chart.
- Legacy `kubernetes.io/service-account-token` Secrets are still
  populated by the control plane on Kubernetes **v1.35.2** (verified
  2026-09-24 with a disposable probe Secret). kube-prometheus-stack
  >= 90 depends on this for *all* control-plane scraping, so re-run
  that probe after any major Kubernetes upgrade — if it stops working,
  apiserver/kubelet/coredns metrics break.
- Scraping `kube-controller-manager` and `kube-scheduler` on Talos needs
  **two** things, and neither works alone: `bind-address: 0.0.0.0` in the
  Talos machine config (Talos binds both to `127.0.0.1` by default) *and*
  a correct `endpoints` address in the kube-prometheus-stack
  `helmvalues.yaml`. Both were wrong until 2026-09-24 — the endpoint was
  `10.10.1.110`, an address that does not exist on this network,
  inherited from a k3s-derived template along with its "duplicate labels
  provided by k3s" relabeling comments. Fixed; both targets now scrape.
- Changing the Talos machine config **never requires reading it** — it
  holds the cluster CA private key, etcd CA key, service-account signing
  key and join tokens. `talosctl patch machineconfig` merges a patch
  containing only the changed fields, server-side. Safe sequence:
  `--dry-run` (prints the merged diff, changes nothing), then
  `--mode=try` (applies and auto-reverts after its timeout, so you can
  verify before committing), then `--mode=no-reboot`. Keep `try`'s
  default 1m timeout — `--timeout=5m` silently fails to apply. And
  despite the "Applied configuration without a reboot" message, a
  permanent apply **does** restart the control-plane static pods: the API
  server refused connections on 6443 for ~30s before recovering on its
  own. Ordinary serving workloads ride through it (Immich, Vaultwarden,
  Pi-hole, ingress, NFS all kept serving), but **anything that talks to
  the API server does not** — four Flux controllers crash-looped five
  times each with `exitCode 1` until the API returned, then recovered
  unaided. Don't do it mid-migration or during a backup window.
  Patches live in `~/talos-config/` and are tracked in `talos/patches/`;
  the machine config itself is deliberately not in git.
- Loki's `deploymentMode: SingleBinary` here means the ruler runs
  in-process, and two chart defaults combine to make it load nothing
  silently. First, `loki.rulerConfig.storage` defaults to
  `{type: local}` with no directory, and Loki's own default for an
  unset local directory is `""` — the ruler scans nothing, with no
  error anywhere. Set `storage.local.directory` explicitly (`/rules`
  here). Second, the chart's own `sidecar.rules` mechanism (a
  k8s-sidecar watching ConfigMaps labelled `loki_rule`, enabled by
  default) writes matched files **flat** into one folder — but Loki's
  local ruler storage requires `<directory>/<tenant-id>/<file>.yaml`,
  and with `auth_enabled: false` the tenant is always `fake`
  (`-auth.no-auth-tenant` default). A flat `/rules/nanostation.yaml`
  is therefore invisible to the ruler; it needs to land at
  `/rules/fake/nanostation.yaml`. Sidestepped here by mounting a
  plain ConfigMap directly via `singleBinary.extraVolumes` +
  `extraVolumeMounts` at `/rules/fake`, bypassing the sidecar/label
  mechanism entirely. Verify any Loki alerting rule actually loaded
  with `curl .../loki/api/v1/rules` (lists rule groups by file) and
  `curl .../prometheus/api/v1/rules` (shows `health`/`lastError` per
  rule) rather than trusting that the ConfigMap/HelmRelease applied
  cleanly — added 2026-10-02 for the NanoStation reboot alert.
- Alloy's `loki.source.syslog` has two traps that only show up against
  a real device, not synthetic test lines — both hit building the
  NanoStation ingestion on 2026-10-02. First, `use_incoming_timestamp:
  true` makes ingestion depend entirely on the sending device's clock
  being right; a device with no battery-backed RTC (the NanoStation)
  resets to its firmware build date on every power cycle, and every
  resulting entry silently vanishes at `loki.write` once it's older
  than Loki's `reject_old_samples_max_age` (168h here) — visible only
  in Alloy's own pod logs, nowhere else. Leave it `false` unless the
  source's clock is known-good; Alloy's own receipt time is almost
  always the better choice for a remote device. Second, for a BSD/
  RFC3164 `"TAG: message"` line, the parser strips `"TAG: "` from the
  stored line text entirely — it survives only as the internal
  `__syslog_message_app_name` label, which `loki.relabel` must
  explicitly promote (to `app` here) or that information is gone for
  good. A match expression written against the *literal* tag text
  (e.g. `|= "system: Start"`) will never match anything real, even
  though it looks reasonable and will happily pass against a
  hand-crafted test line that doesn't go through the real parser path.
  Check what label a value actually landed under — don't assume text
  survives a parser you haven't read the source of.
- **Every pod in `flux-system` is ingress-isolated.** Flux's upstream
  `allow-scraping` NetworkPolicy (applied on purpose by the `flux`
  Kustomization since 2026-09-25) has an empty `podSelector` and admits
  only TCP 8080. Anything else placed in that namespace needs its own
  ingress policy — Weave GitOps 504'd for a week without one
  (`allow-weave-gitops-ingress`, added 2026-10-03). It will look
  healthy while broken: kubelet probes and `kubectl port-forward` are
  host traffic, which Cilium exempts, so the pod stays `1/1` with zero
  restarts and a port-forward test returns 200. Test from a pod in
  another namespace instead:
  `kubectl run -n kube-system t --rm -i --restart=Never --image=curlimages/curl:8.11.1 --command -- curl -sm8 -o /dev/null -w '%{http_code}' http://<svc>.<ns>.svc:<port>/`
- **Never `kubectl apply` an app folder from `kubernetes/apps/` by
  hand.** The manifests carry no namespace (Kustomizations set
  `targetNamespace`) and no substituted variables (`postBuild` is
  Flux's), so a plain apply lands in `default` with literal
  `${SECRET_DOMAIN}`s — and can still install most of a working
  release. On 2026-10-02 that left a full second Loki in `default` for
  ten hours (10Gi PVC included), visible only as a "failed"
  HelmRelease because the Ingress alone was rejected. If something
  must be applied by hand, render it with
  `flux build kustomization <name> --path <dir>`. Sweep for strays:
  `kubectl get hr -A -o json | jq -r '.items[] | select(.metadata.labels["kustomize.toolkit.fluxcd.io/name"]==null) | .metadata.namespace+"/"+.metadata.name'`
- **A second install of a chart steals the first one's cluster-scoped
  objects** — ClusterRoles, ClusterRoleBindings and webhooks are named
  per release, not per namespace. The stray Loki above re-created
  `loki-clusterrole`/`loki-clusterrolebinding` bound to *its*
  ServiceAccount, and production Loki's rules sidecar went
  `403 Forbidden` ~5,700 times in 6h with nothing alerting. Removing
  the stray **deletes** those shared objects outright, so follow it
  immediately with
  `flux reconcile helmrelease <name> -n <real-ns> --force` and check
  `kubectl get clusterrolebinding <name> -o jsonpath='{.subjects}'`
  names the real namespace.

- **A Helm chart that changes a Deployment's `spec.selector` cannot
  upgrade — or roll back — over the existing Deployment, whatever the
  size of the version bump.** `spec.selector` is immutable. On
  2026-10-10 a *patch* bump of csi-driver-nfs (4.13.4 → 4.13.5) failed
  with `snapshot-controller ... spec.selector ... field is immutable`:
  the live Deployment selected on `app.kubernetes.io/instance` +
  `app.kubernetes.io/name`, the chart now rendered `app:
  snapshot-controller`. Helm's automatic rollback hit the same wall, so
  the HelmRelease sat `RollbackFailed` and everything that `dependsOn`
  it (Pi-hole) was blocked — while the workload kept running on its old
  pods, every pod stayed `1/1`, and a pod-readiness check passed. Only
  the HelmRelease/Kustomization checks in `weekly-renovate-review.sh
  health` showed it. The release notes said nothing. Fix: ask first,
  then `kubectl delete deploy <name> -n <ns>` and
  `flux reconcile helmrelease <name> -n <ns> --force` (done here for
  `snapshot-controller`; snapshot handling, which Volsync uses, was
  unavailable for a few seconds, PVCs untouched). Safe for stateless
  controllers; check PVC ownership before doing it to anything stateful.
  To catch it before merging, `helm template` both versions against the
  live values and diff the `selector:` blocks.
- **A PGO `image:` pin that does not match the operator's pgBackRest
  fails silently.** `postgres-forgejo` pinned
  `crunchy-postgres:ubi8-16.4-0` (pgBackRest 2.52.1) while the
  operator's sidecars and repo host run 2.59.0, so stanza-create exited
  39 (`expected value '2.52.1' ... got '2.59.0'`), `stanzaCreated` stayed
  `false`, and `pg_stat_archiver` logged 801 failed archives with nothing
  alerting. Found 2026-10-13, fixed by dropping the pin so the operator
  picks a matching image (`postgres-infra-local` already worked that
  way). After any PGO image change check
  `kubectl get postgrescluster -n <ns> <name> -o jsonpath='{.status.pgbackrest.repos}'`
  for `stanzaCreated: true`, and `pg_stat_archiver` for a `failed_count`
  that stops rising.
- **PGO 6.0.3 cannot run `postgres_exporter` against Postgres 18.**
  Enabling `monitoring.pgmonitor.exporter` on `postgres-infra-local`
  (PG18) left the sidecar unable to log in (`password authentication
  failed for user "ccp_monitoring"` — the role is never created), the
  operator logged `use OTel for postgres 18 and later`, and its
  reconcile failed about every 11s. The Prometheus target still showed
  `up`, because that is the exporter's HTTP port, not its database
  connection. Check `pg_exporter_last_scrape_error` (0 is healthy), not
  `up`. The exporter works on Postgres 16 (`postgres-forgejo`). Metrics
  for an 18 cluster need `spec.instrumentation` (OTel), which is not set
  up here — see the `CLUSTER-doc-updates-2026-10-14.md` follow-ups.
- **A `PodMonitor` (or any namespaced object) with no
  `metadata.namespace` breaks the whole apply when its Kustomization has
  no `targetNamespace`.** Flux rejects it with `namespace not specified`
  and applies nothing from that Kustomization, so a dependent one
  (`forgejo` dependsOn `postgres-forgejo`) goes `not ready` while the
  workloads keep running. `kubectl apply --dry-run=server` will not catch
  it: `kubectl` falls back to the kubeconfig's default namespace, Flux has
  none. Render with `kubectl kustomize <path>` and check every namespaced
  object carries a namespace. Hit 2026-10-13 (#999, fixed in #1000).
- **`REINDEX DATABASE <db>` only works while connected to that database.**
  From any other it fails with `can only reindex the currently open
  database`, so run it as `psql -d <db> -c 'REINDEX DATABASE <db>;'`.
  It takes exclusive locks table by table, so the app is unavailable for
  the duration (about 55s for the 16 MB Forgejo database).
- **A Postgres `collation version mismatch` is a warning, not an error,
  and it means text indexes may be out of order.** It appears when the OS
  glibc changes under an existing database (Forgejo: created on 2.28, new
  image on 2.34). Compare
  `datcollversion` with `pg_database_collation_actual_version(oid)` in
  `pg_database`. The fix is in this order: take a backup, `REINDEX`, then
  `ALTER DATABASE <db> REFRESH COLLATION VERSION` on each affected
  database **and `template1`**. Refreshing first only silences the
  warning. A cluster whose image was built on the newer glibc from the
  start (`postgres-infra-local`, PG18) has no mismatch and needs nothing.
- **Two Helm releases can own the same object, and the release you are
  about to bump may not be the owner.** On 2026-10-17 the review of the
  piraeus `snapshot-controller` bump (#1012) found that
  `storage/snapshot-controller` was deployed by that chart *and* by
  csi-driver-nfs (`externalSnapshotter.enabled`); the live Deployment
  belonged to csi-driver-nfs (selector `app: snapshot-controller`) since
  the 10-10 fix. Bumping the other release would very likely have hit the
  immutable selector and ended `RollbackFailed` (predicted, never run).
  Both HelmReleases sat `Ready` meanwhile: nothing happens until one is
  bumped. Before merging a chart bump, compare the live object's
  `meta.helm.sh/release-name` annotation with the release being upgraded,
  and compare `helm get manifest <release>` kind/name lists between
  releases for overlap.
  To retire one without a Helm uninstall (which, from understanding of
  Helm and not tested, deletes by the recorded manifest and could take the
  shared Deployment, ServiceAccount and CRDs): re-point anything that
  `dependsOn` it; add `kustomize.toolkit.fluxcd.io/prune: disabled` to its
  HelmRelease in git; remove the Kustomization that manages it (the
  kustomize-controller log then shows `garbage collection completed` and
  the event `HelmRelease/... skipped`); then `flux suspend` the
  HelmRelease, patch `metadata.finalizers` to null **and read it back
  before deleting**, delete it, and delete its `sh.helm.release.v1.<name>.vN`
  secrets. Export the shared objects read-only first. Done as #1020-#1022;
  the live Deployment kept its UID and a throwaway PVC + VolumeSnapshot
  reached `readyToUse` afterwards.
- **A `helm template` diff can mislead three ways.** (a) Normalising
  `helm.sh/chart` hides a rollout: Grafana's chart puts
  `helm.sh/chart: grafana-<version>` on the **pod template**, so a chart
  bump alone replaces the pod (2026-10-17, 14.0.1, after the render was
  described as "identical"); app-template does not, so its 5.3.0 bump
  rolled nothing. Check `.spec.template.metadata.labels` before saying "no
  restart". (b) A selector block can differ only in label order
  (app-template 5.3.0 swaps `name` and `instance`): compare sorted
  key/value pairs before calling it a selector change. (c) Some charts
  regenerate secrets on every render (cilium's CA/TLS secrets; Pi-hole's
  admin Secret, which a real upgrade keeps via `lookup`): filter those
  lines and never print them. Render with the live values piped in
  (`-f <(kubectl get hr ... -o jsonpath='{.spec.values}')`), not saved to
  a file: in-cluster values are already substituted and can hold secrets
  (the Pi-hole admin password did).
- **Judging a Renovate bump takes more than the changelog.** A "major"
  chart bump can be chart-level only (Grafana 14.0.0 added a values schema;
  `appVersion` unchanged): render the new chart against the live values (a
  schema rejection fails `helm template`) and compare `appVersion`. When a
  GitHub release body is only checksums (cloudflared), the notes are in the
  repo: `gh api repos/cloudflare/cloudflared/contents/RELEASE_NOTES`. When
  an image bundles components (Pi-hole's names FTL, Web and Core), read
  *their* releases too: the `/` behaviour change and the `gravity.db`
  migration were described there, not in the image notes.
- **Pre-test in a throwaway pod rather than triggering the real thing.** A
  CronJob script on a new interpreter: run the same logic against a temp
  database (Python 3.14 to 3.15 for the Frigate backup); triggering the
  CronJob writes a real backup and uses one of its retained copies. A
  DNS-critical image: run the new image with the chart's exact env and
  securityContext, a scratch volume, **no Service labels**, and a copy of
  the real database (Pi-hole 2026.10.0: `gravity.db` migrated 20 to 21,
  FTL answered on 53). It cannot reproduce the real volume's permissions
  (NFS): say so and check those live afterwards.
- **Pi-hole FTL 6.8 answers 404 at `/`** (it was 403) because `/` now
  honours `webserver.serve_all=false`; the admin UI is fine. The ingress
  check reads 404 as a broken route, so confirm against the web LB
  directly (`curl http://10.0.10.5/`) before concluding. Fixed with
  `nginx.ingress.kubernetes.io/app-root: /admin/` on the ingress (#1019).
  FTL 6.8 also logs `CAP_*` "not available" warnings that 6.7.1 never did;
  port 53 still binds, so they are informational.
- **`git commit` without `-a` leaves edits behind, and a render of the
  working tree still passes.** #1022 shipped its file deletions without the
  `kustomization.yaml` edit and failed `flux-diff`; merged, `cluster-apps`
  would not have built. Validate what was *committed*, in a clean worktree
  (`git worktree add <dir> HEAD`), with `flux build kustomization
  cluster-apps --path ./kubernetes/apps --kustomization-file
  ./kubernetes/flux/apps.yaml --dry-run`. `kubernetes/apps` has no
  `kustomization.yaml` (Flux generates one), so a plain `kustomize build`
  does not mirror CI. Check `git status` is clean before pushing.
- **Flux reacts to a merge within seconds** (there is a `flux-webhook`
  ingress), so a "before" snapshot taken after merging may already be
  post-event: the snapshot-controller Kustomization was gone before the
  "baseline" ran. Capture baselines or read-only exports *before* the
  merge, and use `kubectl logs -n flux-system deploy/kustomize-controller`
  and `kubectl get events -n flux-system` for the real sequence.

- **Never put `fsGroup` on a Volsync `moverSecurityContext` for a
  node-local source.** The kubelet applies it to every volume the mover pod
  mounts, including the **source**, and regroups it. On 2026-11-18
  `fsGroup: 0` on the `postgres-forgejo-pgdata` mover changed `/pgdata` from
  `0:26` to `0:0` mode 2770 (setgid + group rw is the kubelet's signature).
  PGO's Postgres runs as uid/gid 26 and reaches `/pgdata` only through
  group 26, so it was locked out. **Patroni then reports an unreadable
  data dir as empty** (`released leader key voluntarily as data dir empty
  and currently leader`, then `waiting for leader to bootstrap`), stops
  Postgres, and Forgejo went down for about six minutes. The data was
  intact the whole time. Check `kubectl exec -n <ns> <pg-pod> -c database
  -- stat -c '%A %u:%g %n' /pgdata` before believing it is empty. Repair:
  revert the mover change, then delete the stopped Postgres pod; PGO runs
  it with `fsGroup: 26` and `fsGroupChangePolicy: OnRootMismatch`, so the
  kubelet reapplies group 26 on the way up. It worked here (`/pgdata`
  `0:26`, Patroni `Leader running`).
  Why it was tried: the cause of the failing movers
  (`open /cache/CACHEDIR.TAG: permission denied`) is real but different.
  The `local-hostpath` **cache** dir is `drwxrws--- 0:0`, writable only by
  group 0, so a non-root mover with primary group 1000 or 26 cannot write
  it. Deleting the cache PVCs does not help (a fresh one is identical).
  Give the mover group 0 with `supplementalGroups: [0]`, which adds the
  group without changing ownership of any volume, and keep `runAsGroup` at
  the source's group (PGDATA needs gid 26 to read `/pgdata`). Do **not**
  copy `immich/postgres/volsync.yaml`'s `runAsGroup: 0` + `fsGroup: 0`: it
  works only because Immich's data dir is already `999:0`. Test a mover
  context on a throwaway pod that mounts **only the cache PVC** (no data
  PVC, no `fsGroup`) and `touch`es a file, never against the live source.
  Details in `docs/CLUSTER-doc-updates-2026-11-17.md`.

## Where things live

- Repo root: `~/cillflux`
- Cluster vars: `kubernetes/flux/vars/cluster-settings.yaml`
- App manifests: `kubernetes/apps/`
- Observability configs: `kubernetes/apps/observability/`
- Backup monitoring script: `/root/check-backups.sh` on TrueNAS (canonical
  copy also at `/mnt/storage1/home/stecktf_a/check-backups.sh`)
- talosconfig: `~/.talos/config` on `gsfarmctl`
- Control-host DNS: `scripts/setup-gsfarmctl-dns.sh` (writes
  `/etc/dnsmasq.d/gs-farm.conf` and `/etc/resolv.conf`; original saved
  to `/etc/resolv.conf.pre-dnsmasq`)
- Talos machine-config patches: `talos/patches/` in this repo, with
  `talos/README.md` covering the apply workflow. The machine config
  *itself* is deliberately not in git (CA private keys, signing keys,
  join tokens) — it lives in `~/talos-config/` on `gsfarmctl`, which is
  gitignored along with `talosconfig`, `worker.yaml` and
  `controlplane-*.yaml`.

## Full reference

For anything not covered above — hardware inventory, exact tool versions,
disk layouts, backup/restore procedures, and the outstanding-items list —
see `CLUSTER.md` and the dated `CLUSTER-doc-updates-*.md` files.
## Weekly Renovate Review

Renovate opens PRs on a Saturday schedule. Most patch/digest bumps are
handled by `renovate.json` automerge rules and never need review — what
shows up here is the remainder: minors, majors, and anything automerge
rules excluded.

**Entry point:** `~/cillflux/scripts/weekly-renovate-review.sh`
Run `--dry-run` first if it's been a while since the last review, or if
`renovate.json` automerge rules changed recently.

### Workflow

Tom reviews at the end of the run, not per-PR — the whole point is to
walk away and come back to one summary, not baby-sit each PR. That
means nothing in this workflow blocks mid-run waiting on an answer.

1. `git pull --ff-only` before touching anything (avoids push conflicts
   if a PR needs a manual tweak mid-review).
2. For each open Renovate PR:
   - Read the PR diff **and** the linked changelog/release notes — not
     just the file diff. The diff shows *what* changed; the changelog
     shows *whether it's safe*.
   - Classify as one of:
     - **Auto-mergeable** — see criteria below. Merge immediately, no
       need to wait for anything.
     - **Needs Tom** — do NOT merge. Add it to a queue with a 1-3
       sentence risk summary and move on to the next PR. Don't guess
       "to save time" — a wrong guess here costs more than the time
       saved, and queuing costs nothing since no one's waiting on it.
   - Snapshot `kubectl get pods -A` before and after each auto-merge.
   - `flux reconcile source git flux-system` after each auto-merge so
     status reflects the new commit, not stale state.
3. Run `scripts/weekly-renovate-review.sh health` at the end (always,
   regardless of how many PRs were merged) and report anything wrong. It
   checks kustomizations, HelmReleases (a release can sit `Stalled` while
   its Kustomization is `Ready`), pod *readiness* rather than STATUS,
   charts floating on `*`, Talos patch drift, Deployment rollout churn,
   and internal ingress reachability.

   Two of those are not snapshots of cluster state. **Rollout churn**
   compares each Deployment's `deployment.kubernetes.io/revision`
   against the previous run's, stored in
   `~/.local/state/weekly-renovate-review/rollouts.json`, so the weekly
   cadence gives a week-over-week rate
   (`scripts/weekly-renovate-review.sh rollout-churn`).
   **Ingress reachability** is the only check that leaves the cluster
   and speaks to the data path: it GETs every internal-class host and
   flags anything not answering 200/3xx/401/403
   (`scripts/weekly-renovate-review.sh ingress-check`). It needs this
   host's own resolver, and says so plainly if nothing resolves rather
   than reporting every ingress as broken. Quiet a known-bad host with
   `INGRESS_SKIP="host.gs-farm.net"`, but record why — an undocumented
   skip is how a broken route becomes permanent.
4. `git pull --ff-only` again at the end to sync local `main` — no push
   needed, merges happen on GitHub.
5. Present one consolidated end-of-run summary (see below). Then stop
   and wait — don't act on the queued PRs until Tom responds.

### End-of-run summary format

- **Merged automatically:** PR list, one line each, with update type
  (patch/minor) and package name.
- **Queued — needs a decision:** PR list, each with the 1-3 sentence
  risk summary from step 2. This is the only part Tom needs to read
  closely.
- **Pod/kustomization health:** anything not `Running`/`Ready`, with
  what's already been investigated (see Post-merge investigation below).
- **Nothing to report** is a valid summary — say so plainly rather than
  padding the update with restated details.

### Auto-merge criteria (ALL must be true)

- Update type is `minor` or `patch` (never auto-merge `major`)
- All CI checks green, including `flux-diff`
- Changelog contains no mention of breaking changes, config schema
  changes, or required manual migration steps
- PR does **not** touch any of:
  - `kubernetes/apps/database/**` (CrunchyData PGO / postgres-infra)
  - `kubernetes/apps/vaultwarden/**`
  - `kubernetes/apps/forgejo/**`
  - `kubernetes/apps/minio/**`
  - `kubernetes/apps/keycloak/**`
  - any `*.sops.yaml` file
  - any CRD definition
- PR does not change a HelmRelease's `chart.spec.version` major number

If any of these is false, it's "Needs Tom" — no exceptions, even if the
diff looks trivial. The namespace list above is deliberately broader
than "things that are currently stateful," because misjudging that
boundary is exactly the failure mode this guardrail exists to prevent.

### PRs the script refuses (guarded path, major)

These stay "Needs Tom". When Tom approves one, he merges it on GitHub, or
explicitly tells Claude to. `merge <n> --force` is the script's override,
and the permission system refused it as a CI bypass on 2026-10-17 (#1006):
do not retry it or look for a way round the refusal; say what was refused
and let Tom choose. If Tom explicitly instructs a merge, re-check the
head and CI first (Renovate rewrites branches), merge pinned to that head
SHA, then reconcile and verify against a baseline captured **before** the
merge. Done that way on 2026-10-17 for #1010 and #1013. #1006 was merged
by Tom, and #1014 (which passed the script's criteria) through the script
after Tom's go-ahead; both were verified against a baseline too.

### Post-merge investigation

If the after-merge pod snapshot shows anything not `Running`/`Completed`:
- Don't just flag it and move on — investigate immediately, in the same
  run. `kubectl describe` the pod, `kubectl logs --previous` if it's
  restarted, and correlate against the PR that just merged.
- If it's a transient rollout (pod still starting, image pulling),
  keep going — recheck it before the run ends and only report it if
  it's still not settled.
- If it's a genuine failure, do NOT roll back or patch anything
  unprompted. Put it in the summary's health section with what you
  found and a proposed fix, and wait for Tom's go-ahead — this applies
  even if the merge that caused it was auto-mergeable.

### Hard rules (apply regardless of the above)

- Never print decrypted SOPS contents or the age private key.
- Never `git push --force` to `main`.
- GitOps-only: no direct `kubectl apply`/`kubectl edit` as a substitute
  for a committed change, except documented break-glass recovery.
- All commands run from `gsfarmctl`, never the MacBook.
