# Migrating team and tenant files to plain values

Team and tenant definition files are now plain Helm values files. The `values: |` string wrapper is gone, and the team name is set only through `team.name`.

!!! warning "Use one format"
    The ApplicationSet and the definition files must use the same format. A file in the old format will not work with the new ApplicationSet, and the reverse.

## What changed

| | Before | After |
|---|---|---|
| Team name | `teamname` and `team.name` | `team.name` only |
| Values | A YAML string under the `values` key | Plain YAML at the root of the file |
| Format marker | None | `schemaVersion: 2` |
| Chart version override | None | Optional `chartVersion` |
| ApplicationSet | Inline `helm.values` | The file is passed to Helm as a values file |

## Team files

Before:

```yaml
teamname: <team name>
values: |
  team:
    name: <team name>
  rbac:
    team_edit: <Azure AD group>
```

After:

```yaml
schemaVersion: 2

team:
  name: <team name>
rbac:
  team_edit: <Azure AD group>
```

`team.name` sets both the Application name prefix and the destination namespace.

## Tenant files

Before:

```yaml
appname: <tenant name>
values: |
  namespace:
    name: <tenant name>
```

After:

```yaml
schemaVersion: 2

appname: <tenant name>
namespace:
  name: <tenant name>
```

Keep `appname` and `namespace.name` as separate settings.

## Converting a file

1. Add `schemaVersion: 2` as the first line.
2. Remove `teamname:` (teams only).
3. Remove `values: |` and move its contents to the root, indented one level less.
4. Quote boolean-like and numeric strings, for example `"false"` and `"123"`.

## Using the old format

All examples in this documentation are written in the new format. If your ApplicationSet still expects the old format, the same parameters work unchanged. The only difference is the wrapper:

1. Remove `schemaVersion: 2`.
2. For teams, add `teamname:` with the same value as `team.name`.
3. Put the rest of the example under `values: |`, indented two spaces.

```yaml
teamname: <team name>
values: |
  team:
    name: <team name>
  rbac:
    team_edit: <Azure AD group>
```

## Pinning the chart version

The Helm chart that provides the team or tenant is selected by the ApplicationSet. To use a different chart version for one team or tenant, set `chartVersion` at the root of its file:

```yaml
schemaVersion: 2

chartVersion: <chart version>
team:
  name: <team name>
```

If `chartVersion` is not set, the ApplicationSet default is used. This key was previously called `targetRevision`.

## ApplicationSet

Each matched file is passed to Helm as a values file, after the global defaults. The git generator uses a fully qualified git reference instead of `HEAD` (see [Use fully qualified git references](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/#use-fully-qualified-git-references)):

```yaml
generators:
  - git:
      repoURL: <definitions repository>
      revision: refs/heads/main
      files:
        - path: "<path>/*/*.y*ml"
sources:
  - chart: <chart name>
    targetRevision: '{{ dig "chartVersion" "<default>" . }}'
    helm:
      valueFiles:
        - "$values/{{ .path.path }}/{{ .path.filename }}"
  - repoURL: <definitions repository>
    targetRevision: refs/heads/main
    ref: values
```

## Validating

The validators detect `schemaVersion: 2` automatically:

```bash
python3 team_validator.py team.yaml
python3 tenant_validator.py tenant.yaml
```

Use `--format values` or `--format legacy` to force a format.
