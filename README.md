# fleet-gitops-01

Deploy the AKS Store Demo to every member cluster in an Azure Kubernetes Fleet Manager by using Flux on the hub cluster and Fleet Manager resource placement.

Namespace onboarding and `flux-applier` authorization are managed from Git. After a one-time bootstrap, adding a namespace is a pull request: no `kubectl apply` or portal *Apply YAML* steps, and no manual RBAC on member clusters.

## Repository layout

The repository is split into two views:

- **Platform** (`bootstrap/`, `platform/`): owned by the fleet operator. Namespaces, `flux-applier` RBAC and the placements that distribute them.
- **Apps** (`apps/`): owned by application teams. Flux sources, Kustomizations and the Fleet placements and overrides for each workload.

| Path | Purpose |
|---|---|
| [bootstrap/](./bootstrap) | One-time, hub-only objects: the `GitRepository` and Flux `Kustomization`s that sync this repo, plus RBAC for the platform layer. They live in `flux-system`, so they never reach member clusters. |
| [platform/tenants/base/](./platform/tenants/base) | Reusable template for an onboarded namespace: `Namespace`, `flux-applier` ServiceAccount + RoleBinding, and the Fleet placements that distribute them. |
| [platform/tenants/aks-store-demo/](./platform/tenants/aks-store-demo) | Overlay that onboards the `aks-store-demo` namespace. |
| [apps/aks-store-demo/](./apps/aks-store-demo) | The application: suspended Flux `OCIRepository` and `Kustomization`, plus the Fleet placement and override that distribute and unsuspend them on member clusters. |

## 1. Enable Flux on the Fleet Manager hub cluster

```bash
az k8s-extension create --resource-group {rg-fleet-test-group} --cluster-name {fleet-name} --cluster-type fleets --name flux --extension-type microsoft.flux
```

## 2. Bootstrap the hub (one time)

Get hub credentials and apply the bootstrap folder:

```bash
az fleet get-credentials --resource-group {rg-fleet-test-group} --name {fleet-name}
kubectl apply -f bootstrap/
```

This creates two Flux `Kustomization`s in `flux-system`:

1. **`platform-tenants`** reconciles [platform/tenants](./platform/tenants). For each onboarded namespace it creates on the hub:
   - the `Namespace`
   - a `flux-applier` ServiceAccount and a RoleBinding to the built-in `admin` ClusterRole (full rights inside the namespace only)
   - a `ClusterResourcePlacement` (`selectionScope: NamespaceOnly`) that distributes the namespace to all member clusters
   - a `ResourcePlacement` that distributes `flux-applier` and its RoleBinding into that namespace on all member clusters
2. **`app-aks-store-demo`** reconciles [apps/aks-store-demo](./apps/aks-store-demo) and `dependsOn` `platform-tenants`, so the namespace and `flux-applier` exist before the app objects are applied.

> The bootstrap Kustomizations run in `flux-system` and impersonate `flux-system/flux-applier`, which [bootstrap/flux-system-rbac.yaml](./bootstrap/flux-system-rbac.yaml) binds to `cluster-admin` on the hub so it can create namespaces, RBAC and placements. Replace it with a narrower ClusterRole if required.

## 3. Enable Flux on member clusters

```bash
az k8s-extension create --resource-group {rg-test-group} --cluster-name {cluster-name} --cluster-type managedClusters --name flux --extension-type microsoft.flux
```

No manual RBAC is needed: Fleet Manager places `flux-applier` and its RoleBinding into the namespace on each member cluster.

> If a member cluster already has a FluxConfig ARM resource that created `flux-applier` in the same namespace, Fleet Manager may report an apply conflict for that object. Remove the existing one, or configure the placement's apply strategy to take over existing resources.

## Onboard another namespace

1. Copy `platform/tenants/aks-store-demo` to `platform/tenants/<namespace>`.
2. In the copied `kustomization.yaml`, replace every `aks-store-demo` with `<namespace>`.
3. Add `- <namespace>` to [platform/tenants/kustomization.yaml](./platform/tenants/kustomization.yaml).
4. Add the app under `apps/<app-name>` and add a Flux `Kustomization` for it in [bootstrap/fleet-sync.yaml](./bootstrap/fleet-sync.yaml) with `path: ./apps/<app-name>` and `dependsOn: platform-tenants`.

## What happens on the hub cluster?

When Flux synchronizes the app folder, the manifests in `apps/aks-store-demo` are applied:

- [app-kustomization.yaml](./apps/aks-store-demo/app-kustomization.yaml) - Kustomization that runs on each member cluster, deploying the contents of the OCIRepository.
- [app-source.yaml](./apps/aks-store-demo/app-source.yaml) - OCIRepository source that points to the artifact to deploy.
- [fleet-resource-override.yaml](./apps/aks-store-demo/fleet-resource-override.yaml) - A Fleet Manager resource placement override that removes the `suspend` from the app components when they are distributed to member clusters.
- [fleet-resource-placement.yaml](./apps/aks-store-demo/fleet-resource-placement.yaml) - A Fleet Manager resource placement that selects the OCIRepository and Kustomization resources and distributes them to all clusters.
- [hub-kustomization.yaml](./apps/aks-store-demo/hub-kustomization.yaml) - Kustomization that runs on the Fleet Manager hub cluster and is responsible for processing the manifests in the folder.

> Note: both app components are bundled with `suspend` set to `true` so that the resources aren't reconciled on the Fleet Manager hub cluster. The hub cluster can't schedule workloads, so there's no impact other than an unnecessary use of scheduler time on the hub.

## Migrating from the previous manual setup

If you followed the earlier version of this README, the hub has a `GitRepository` (`git-repo-fleet-config`) and `Kustomization` (`kustonize-fleet-config`) in the `aks-store-demo` namespace, a hand-applied `flux-applier` Role and RoleBinding, and a `ClusterResourcePlacement` named `distribute-test-app`.

A RoleBinding's `roleRef` can't be changed in place, so **before** running the bootstrap, delete the old `flux-applier` RoleBinding and Role on the hub **and on every member cluster** where you applied them manually:

```bash
kubectl delete rolebinding flux-applier -n aks-store-demo
kubectl delete role flux-applier -n aks-store-demo
```

Then, on the hub, remove the old bootstrap objects and namespace placement:

```bash
kubectl delete kustomization.kustomize.toolkit.fluxcd.io kustonize-fleet-config -n aks-store-demo
kubectl delete gitrepository git-repo-fleet-config -n aks-store-demo
kubectl delete clusterresourceplacement distribute-test-app
```

> **Expect a redeploy.** Deleting `distribute-test-app` removes the `aks-store-demo` namespace from member clusters, and deleting `kustonize-fleet-config` (which uses `prune: true`) removes the app objects and their placement from the hub. The new `platform-tenants` and `app-aks-store-demo` Kustomizations recreate everything on their next reconcile. To avoid removing the namespace, rename the `ClusterResourcePlacement` in [platform/tenants/aks-store-demo/kustomization.yaml](./platform/tenants/aks-store-demo/kustomization.yaml) to `distribute-test-app` and skip deleting it, so the new definition takes over the existing placement.

## View the running application

You can view the workloads and services configured by the sample application on the member clusters.

### Workloads

![Application workloads](./img/petstore-workloads.png)

### Services

![Application services](./img/petstore-services.png)

View the admin and store front web applications by selecting the `External IP` which will open them in the web browser.

![Application services](./img/petstore-storefront.png)
