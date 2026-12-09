# Fleet Cluster Inventory

The list of clusters in the fleet, and the few settings that differ from one cluster to
another.

This repository is one half of a pair. Its companion,
[`fleet-cluster-addons`](https://github.com/akuity/fleet-cluster-addons), holds the
shared addon settings and the Kargo pipeline that reads this inventory. Fork both. The
companion's `docs/why-two-repos.md` explains why the fleet uses two repositories.

Changes here are **not** promoted through rollout waves. A merge to `main` reaches the one
cluster it is about, on its next sync. Fleet-wide changes belong in `fleet-cluster-addons`.

## Layout

```
.
└── clusters/
    └── <cluster>/            # one folder per cluster; the folder name is the cluster's identity
        ├── params.yaml       # facts about the cluster that its name can't express
        └── <addon>/
            └── values.yaml   # optional: this cluster's Helm values for the addon
```

Every cluster in the fleet has exactly one folder under `clusters/`. To add a cluster, add a
folder. To remove a cluster, delete its folder. The Kargo TargetSet in `fleet-cluster-addons`
discovers clusters by globbing `clusters/*/params.yaml`.

## Cluster naming

The folder name is the cluster's name and its only identity. It follows this pattern:

```
<env>-<cloud>-<geo>-<country>-<city>-<id>
```

Example: `prd-aws-na-us-virginia-003`

| Segment | Meaning | Values used in this repo |
|---|---|---|
| `env` | Environment | `tst`, `stg`, `prd` |
| `cloud` | Cloud provider | `aws`, `gcp`, `azure` |
| `geo` | Geography (a group of countries) | `na`, `latam`, `eu`, `apac`, `gov` |
| `country` | ISO 3166-1 alpha-2 country code | `us`, `de`, `jp`, ... |
| `city` | City (or US state), with no spaces or punctuation | `virginia`, `frankfurt`, `saopaulo`, ... |
| `id` | Zero-padded 3-digit number, unique within the city | `001`, `002`, ... |

The same name is used everywhere: the folder here, the Kargo Target, the Argo CD cluster, the
Applications of its addons, and the cluster's name in its cloud provider. Nothing translates
between them.

Rules:

- Segments contain only lowercase letters and digits, and are separated by `-`. A segment
  never contains `-` itself (`saopaulo`, not `sao-paulo`), so the name always splits into
  exactly six segments.
- No segment's value is used by another segment (for example, no `geo` is named `aws`), so a
  pattern like `*-aws-*` matches only the cloud.
- Names are at most 40 characters, the longest cluster name GKE allows. EKS, GKE and AKS all
  accept this format.
- Names are never reused or renamed. A cluster's name is how Kargo and Argo CD track it.
  Renaming a folder removes one cluster and adds a different one.

Every segment except `id` becomes a label you can select clusters by, such as `env=prd`,
`geo=eu`, `cloud=gcp` or `country=de`. Rollout waves, addon selection and configuration all
key off these labels. A city name is only unique within its country, so select a city together
with its `country`.

## `params.yaml`

`params.yaml` holds only facts about a cluster that **cannot be derived from its name**.
Today that is the cloud provider's region identifier, because the same place maps to a
different region name on each cloud (`us-virginia` is `us-east-1` on AWS, `us-east4` on GCP
and `eastus` on Azure).

It also opts the cluster in to **optional addons**, one key per addon, such as
`addon.external-dns: "true"`. Addons that every cluster runs need no key.

```yaml
# clusters/prd-aws-na-us-virginia-003/params.yaml
region: us-east-1
addon.external-dns: "true"
```

Rules:

- **`params.yaml` is input to the TargetSet only.** It becomes the cluster's Kargo Target
  params. Never put Helm chart values in it. An addon's chart values for this cluster go only
  in `clusters/<cluster>/<addon>/values.yaml`.
- **Don't repeat what the name already says.** Leave `env`, `cloud`, `geo`, `country`, `city`
  and the cluster name out of the file. Duplicates go stale.
- **Values must be flat strings.** Use `key: "value"` only: no nested maps, lists, numbers
  or booleans. Quote values YAML would otherwise parse as non-strings (`"true"`, `"1.30"`).
  The TargetSet generator rejects a file that breaks this rule, and that cluster gets no
  Target.
- **The file must not be empty.** Every cluster has at least `region`.
- Keys are `camelCase`, except the `addon.<addon>` opt-in keys, which use the addon's name.

## Per-cluster addon values

`clusters/<cluster>/<addon>/values.yaml` holds Helm values for one addon on one cluster.
They are layered on top of the addon's shared and group values in
`fleet-cluster-addons` (`addons/<addon>/values.yaml` and `values-<group>.yaml`), and win where
they set the same key.

Rules:

- Only what's specific to this cluster: data assigned to it, such as the DNS zones it may
  manage, or an exception, such as more memory on an unusually large cluster. Anything the
  same across a group of clusters, such as a cloud or an environment, goes in the addon's
  group values instead.
- Don't write values that can be derived from the cluster's name or `params.yaml` (cluster
  name, env, cloud, region, ...). They are filled in automatically, so a copy would only go
  stale.
- A missing file is fine: most addons need none on most clusters.
- A change here applies to its cluster on merge, without waiting for a rollout wave. Review it
  like any production change to that cluster.
- If a new addon version needs a new per-cluster value, merge the value here **before** that
  version is promoted.

## Adding a cluster

1. Create the cluster in its cloud, and register it with Argo CD, under its fleet name.
2. Create `clusters/<cluster>/params.yaml` with at least `region`, and an
   `addon.<addon>: "true"` key for each optional addon it runs.
3. Add `clusters/<cluster>/<addon>/values.yaml` for any addon that needs per-cluster values,
   such as the DNS zones for external-dns.
4. Merge to `main`.

Kargo re-reads the inventory every few minutes and creates the new Target. From then on the
cluster is part of every Stage whose selectors match its labels. Because its per-cluster
values are already on `main`, its addons have them from their first sync.
