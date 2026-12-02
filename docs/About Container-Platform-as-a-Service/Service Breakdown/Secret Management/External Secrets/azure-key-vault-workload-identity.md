# Accessing Azure Key Vault from OpenShift with Workload Identity Federation

Workload identity federation lets External Secrets Operator (ESO) read secrets from Azure Key Vault without storing a client secret in the cluster. The cluster's service account token is exchanged for an Azure AD token that is tied to a managed identity.

## Prerequisites

- Your cluster was created with `azureWorkloadIdentityFederation` enabled and its OIDC issuer published.
- You know the cluster's **issuer URL**, the **tenant ID**, and the target **Key Vault name**.

## Flow

Managed identity → federated credential → Key Vault access → ClusterSecretStore or SecretStore → ExternalSecret

## 1. Create the managed identity (Azure)

1. In the target tenant, create a **user-assigned managed identity**.
2. Note its **Client ID**.

## 2. Add a federated identity credential

On the managed identity, add a federated credential with:

The issuer and audience are the same for every credential:

| Setting  | Value |
|----------|-------|
| Issuer   | The cluster's issuer URL (`spec.issuerURL`) |
| Audience | `api://AzureADTokenExchange` |

The subject depends on the service account the chart creates. Add one federated credential for each subject you use:

| Store | Subject |
|-------|---------|
| Team `ClusterSecretStore` | `system:serviceaccount:<team-name>:azure-kv-reader-<team-name>` |
| Tenant `ClusterSecretStore` | `system:serviceaccount:<tenant-name>-<environment>:azure-kv-reader-<tenant-name>` |
| Tenant `SecretStore` (one per environment) | `system:serviceaccount:<tenant-name>-<environment>:azure-kv-reader-<tenant-name>-<environment>` |

The subject must match the service account name and namespace exactly. Don't use wildcards.

## 3. Grant access to the Key Vault

Assign the managed identity the minimum role it needs on the vault or on individual secrets:

- **Key Vault Secrets User** for read-only access to secrets (RBAC-enabled vaults).
- For vaults using access policies, grant `get` and `list` on secrets instead.

## 4. Create the secret store (OpenShift)

Add the workload identity values to the chart for your team or tenant. The chart creates the service account and the store for you.

### Team chart

Add this block to the team definitions values:

```yaml
secret_management:
  azureWorkloadIdentityFederation:
    clientId: "<MANAGED_IDENTITY_CLIENT_ID>"
    tenantId: "<TENANT_ID>"
    clusterSecretStores:
    - name: "<store-name>"
      keyVaultURL: "https://<vault-name>.vault.azure.net"
```

The chart prefixes the store name with the team name, so the resulting `ClusterSecretStore` is named `<team-name>-<store-name>`. It also creates the service account `azure-kv-reader-<team-name>` in the team namespace `<team-name>`. The store is available to namespaces labeled `soprasteria/team: <team-name>`.

The rendered resource looks like this:

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: <team-name>-<store-name>
spec:
  conditions:
  - namespaceSelector:
      matchLabels:
        soprasteria/team: "<team-name>"
  provider:
    azurekv:
      authType: WorkloadIdentity
      vaultUrl: https://<vault-name>.vault.azure.net
      serviceAccountRef:
        name: azure-kv-reader-<team-name>
        namespace: <team-name>
```

Check that the status is ready:

```bash
oc get clustersecretstore <team-name>-<store-name>
```

### Tenant chart

Add this block to the tenant values:

```yaml
secret_management:
  azureWorkloadIdentityFederation:
    clientId: "<MANAGED_IDENTITY_CLIENT_ID>"
    tenantId: "<TENANT_ID>"
    environment: "<environment>"          # Namespace suffix used for the ClusterSecretStore
    clusterSecretStores:
    - name: "<store-name>"
      keyVaultURL: "https://<vault-name>.vault.azure.net"
    secretStores:
    - name: "<store-name>"
      keyVaultURL: "https://<vault-name>.vault.azure.net"
      environment: "<environment>"        # Environment in which the SecretStore is created
```

The chart creates the following resources:

| Resource | Name | Namespace | Service account |
|----------|------|-----------|-----------------|
| `ClusterSecretStore` (from `clusterSecretStores`) | `<tenant-name>-<store-name>` | `<tenant-name>-<environment>` | `azure-kv-reader-<tenant-name>` |
| `SecretStore` (from `secretStores`) | `<store-name>` | `<tenant-name>-<environment>` | `azure-kv-reader-<tenant-name>-<environment>` |

Keep in mind:

- `environment` is required for the `ClusterSecretStore`. Its service account is created in that namespace.
- The chart creates one service account per environment that has a `SecretStore`. Each one needs its own federated credential (see step 2).
- The `ClusterSecretStore` is available to namespaces labeled `soprasteria/tenant: <tenant-name>`.

The rendered `SecretStore` looks like this:

```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: <store-name>
  namespace: <tenant-name>-<environment>
spec:
  provider:
    azurekv:
      authType: WorkloadIdentity
      vaultUrl: https://<vault-name>.vault.azure.net
      serviceAccountRef:
        name: azure-kv-reader-<tenant-name>-<environment>
        namespace: <tenant-name>-<environment>
```

Check that the stores are ready:

```bash
oc get clustersecretstore <tenant-name>-<store-name>
oc get secretstore <store-name> -n <tenant-name>-<environment>
```

## 5. Create an ExternalSecret

In the namespace where the secret is needed. Set `secretStoreRef` to the store you created in step 4. For a tenant `SecretStore`, use `kind: SecretStore` and create the ExternalSecret in the same namespace as the store (`<tenant-name>-<environment>`):

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: <name>
  namespace: <namespace>
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: <team-name>-<store-name>
  target:
    name: <kubernetes-secret-name>
  data:
  - secretKey: <key-in-k8s-secret>
    remoteRef:
      key: <key-vault-secret-name>
```

## 6. Verify

```bash
oc get externalsecret <name> -n <namespace>     # STATUS should be SecretSynced
oc get secret <kubernetes-secret-name> -n <namespace>
```
