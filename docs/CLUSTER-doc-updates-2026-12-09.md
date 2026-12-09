# Cluster Doc Update — 2026-12-09

Weekly Renovate review: seven PRs merged, two majors/minors reviewed in
detail, plus a Prometheus restart investigation. Times are UTC.

## Summary

- Merged automatically (6): #1087, #1088, #1089, #1090, #1091, #1092.
  All were patch or minor, with no breaking changes in their notes.
- Merged after review (2): #1084 (Loki 3.6.22 → 3.7.11) and #1093
  (kube-prometheus-stack 93.11.1 → 94.6.0, a major). Both went through
  the review steps below and passed the post-merge checks.
- Health after every merge: 0 pods not ready, all Kustomizations and
  HelmReleases Ready.
- Prometheus restarts (38 total, last 2026-12-08 11:55:14) were investigated.
  The cause is kubelet liveness kills; the likely root is the base-network
  NFS volume. Decision: accept for now (option 2).

## Merges

| PR | Change | Commit | Notes |
|----|--------|--------|-------|
| #1087 | cloudflared 2026.11.1 → 2026.12.0 | `994dc14a` | Patch; release notes show no breaking change |
| #1088 | PGO 6.0.3 → 6.0.4 | `ac35ded5` | Patch; maintenance and installer updates only |
| #1089 | pihole chart 2.2.2 → 2.2.4 | `6f85df2d` | Patch; metrics exporter auth fix |
| #1090 | reloader chart 2.2.20 → 2.2.21 | `cac8d969` | Patch; bug fixes only |
| #1091 | kube-prometheus-stack 93.6.1 → 93.11.1 | `40712e34` | Minor; sub-chart changes only |
| #1092 | grafana chart 14.5.0 → 14.7.1 | `4b063d0a` | Minor; probe default moves to `/healthz` |
| #1084 | Loki 3.6.22 → 3.7.11 | `69f144ed` | Minor; see below |
| #1093 | kube-prometheus-stack 93.11.1 → 94.6.0 | `b2409b64` | Major; see below |

### #1084 — Loki 3.7.11

The 3.7.0 release notes list breaking changes. Checked against this cluster:

- **Structured metadata** (parsed labels no longer override it): nothing in the
  repo writes structured metadata. The one parser, `| logfmt` in the Loki
  dashboard, is unaffected.
- **Query engine and scheduler changes:** not configured in this cluster. The
  default engine setting was not confirmed from the docs.
- **Ruler and NanoStation alerts:** the rules match stream labels and line
  filters only.
- **Upgrade guide:** the 3.7 upgrade guide has no 3.7 section.

Pre-merge: the live Loki config, exported from the `loki` ConfigMap, was run
through `-verify-config` with `grafana/loki:3.7.11` in a scratch namespace,
which was then deleted. Result: `config is valid`.

Post-merge: `loki-0` runs 3.7.11, is 2/2 Running with 0 restarts, and `/ready`
returns 200. Both ruler rules report `health: ok`. The dashboard query
`{namespace="observability"} | logfmt` returns results. Alloy shows no push
errors. Memberlist failed to join for about 50 seconds after the restart and
then joined.

Open: the NanoStation has sent no logs since 2026-12-01 08:39. That is before
this merge.

### #1093 — kube-prometheus-stack 94.6.0 (major)

The PR head moved after the dry-run (`508f9340f` → `682c0a1dc`), so the review
was repeated against the current head.

94.0.0 is the major change. It stops mounting ServiceAccount tokens into
Alertmanager, Thanos Ruler and the admission webhook by default, and it narrows
the admission webhook job's RBAC. 94.1–94.6 are dependency bumps.

Rendered with `helm template` against the live values (93.11.1 vs 94.6.0):

- CRDs: identical. No CRD upgrade step is needed.
- Operator image: unchanged.
- Pod template checksums: no changes. No workloads roll.
- Images: only the cert-gen image moves, 1.11.1 → 1.11.2 (runs as a hook).
- kube-state-metrics ServiceAccount: `automountServiceAccountToken` goes
  true → false. Its pod spec sets `true` itself, and the pod-level setting
  overrides the ServiceAccount, so its API access is unchanged.
- Admission webhook RBAC: narrowed to the `kps-kube-prometheus-stack-admission`
  objects.

The script refuses major bumps without `--force`, and CLAUDE.md does not allow
working around that. The merge was done as an explicit instruction from the
user: the head was re-checked (unchanged, `682c0a1dc`), CI was green (SUCCESS),
and a baseline was captured. The merge went through the GitHub API with
`sha=682c0a1dc`.

Post-merge: the HelmRelease reports `chart kube-prometheus-stack@94.6.0`
(release `observability/kube-prometheus-stack.v441`). Prometheus targets:
33 of 33 up. Rules: 0 not `ok`. `count(kube_pod_info)` returned 74, so
kube-state-metrics still has API access. Alertmanager is 2/2 Running with no
errors. Its `cluster` status reads `disabled`, which I believe is the existing
single-replica setup; I didn't check that against the pre-upgrade state.

Open: no admission webhook job or pod is present after the upgrade. The
webhook may be disabled in our values; this was not confirmed.

## Prometheus restarts

`prometheus-kube-prometheus-stack-0` had 38 restarts over 24 days. The last one
was at 2026-12-08 11:55:14, and the container was ready again at 11:55:22.

- Each restart is a clean shutdown: SIGTERM, exit 0. The WAL replays on
  start. The pod keeps its creation time (2026-11-14), so the container
  restarted in place.
- The kubelet's probe counter shows 355 failed liveness probes on this
  container. That matches the 38 restarts, since each kill needs six failures
  in a row.
- The liveness probe is `/-/healthy`, every 5 s, with a 3 s timeout and a
  failure threshold of 6. About 30 seconds of unresponsiveness kills the
  container.
- The Prometheus CRD has no probe fields. The operator hardcodes the probes,
  so they can't be tuned through our values.
- Prometheus writes to StorageClass `gsks0`. That is NFS against `10.0.0.169`,
  the base-network address. The repo defines only StorageClasses on this
  address. I couldn't find a 10Gb StorageClass in the repo.
- WAL fsync p99 peaked at 2.63 s in the last 24 hours. This is the likely
  cause of the probe timeouts. It is correlation, not proof: the kubelet
  doesn't log probe failures at default verbosity, so individual restarts
  could not be matched to storage spikes.
- PVC fill is 8% of 10Gi, so disk space is not the problem.

Decision: accept for now (option 2). Impact is about 30 seconds of gap in
scrapes and rule evaluation, roughly every 15 hours. Revisit if the restart
rate rises markedly, or if a 10Gb StorageClass is confirmed on TrueNAS, in which
case moving the TSDB to it is the fix that addresses the storage path.

## Open items

- **NanoStation:** no logs since 2026-12-01 08:39. Check the device's power
  (the PoE injector replacement was ordered, with an ETA of 2026-10-09) and the Alloy
  listener on UDP 51514.
- **Admission webhook:** confirm whether it is disabled in our
  kube-prometheus-stack values, or check its pod and job if it is supposed to
  run.
- **Alertmanager `cluster: disabled`:** confirm this matches the pre-upgrade
  state.
- **Prometheus storage:** no 10Gb StorageClass is defined in the repo. If one
  exists on TrueNAS, add it and plan the TSDB move.
- **Loki rollback:** reverting to 3.6.22 is a one-line change. Whether
  3.7-written TSDB data reads cleanly on 3.6.22 was not tested.
