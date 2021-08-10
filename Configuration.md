At the moment of writing the documentation, the default configuration file is the next. The default `driver` is `kind`, the default `provisioner` is `helm`, the default `verifier` is `helm` and the default `linter` is `helm`. This is a minimal example:

```yaml
---
driver:
  name: kind
provisioner:
  name: helm
linter: |-
  set -e
  helm lint
verifier: |-
  set -e
  helm test chart
dependency:
  name: helm
```

And this is a more complete example:

```yaml
---
driver:
  name: kind
  values:
    kind: Cluster
    apiVersion: kind.x-k8s.io/v1alpha4
    nodes:
      - role: control-plane
        kubeadmConfigPatches:
          - |
            kind: InitConfiguration
            nodeRegistration:
              kubeletExtraArgs:
                node-labels: "ingress-ready=true"
        extraPortMappings:
          - containerPort: 80
            hostPort: 8080
            protocol: TCP
provisioner:
  name: helm
  values:
    ingress:
      enabled: true
      hosts:
        - paths:
            - /
lint: |-
  set -e
  helm lint
  yamllint values.yaml
  helm template . | kubeval
verifier: |-
  set -e
  bats particle/default/test.bats
dependency:
  name: helm
```

## Driver
- **name**: The driver name. **Required**
  - Supported values: `kind`
- **kubernetes-version**: The kubernetes version. The versions are `kind`'s node [tags](https://hub.docker.com/r/kindest/node/tags?page=1&ordering=last_updated). **Optional**
- **values**: The configuration for the driver. When using `kind`, it would be the values for the [kind cluster](https://kind.sigs.k8s.io/docs/user/configuration/). **Optional**

```yaml
driver:
  name: kind
  kubernetes-version: v1.21.2
  values:
    kind: Cluster
    apiVersion: kind.x-k8s.io/v1alpha4
    nodes:
      - role: control-plane
        kubeadmConfigPatches:
          - |
            kind: InitConfiguration
            nodeRegistration:
              kubeletExtraArgs:
                node-labels: "ingress-ready=true"
        extraPortMappings:
          - containerPort: 80
            hostPort: 8080
            protocol: TCP
```

## Provisioner
- **name**: The `provisioner` name. **Required**
  - Supported values: `helm`
- **values**: The configuration for the provisioner. When using `helm`, it would be the values for the helm chart. **Optional**

```yaml
provisioner:
  name: helm
  values:
    ingress:
      enabled: true
```

## Verifier
It doesn't accept any parameter, just a list of commands that are executed at the OS level. It's recommendable that the first line is `set -e`. This way the step will fail when any of the commands return a failure.

```yaml
verifier: |-
  set -e
  helm test chart
```

## Dependency
- **name**: The `dependency` manager name. **Required**
- **charts**: A list of dependencies to install. **Optional**
  - **repository-name**: The name of the helm repository.
  - **repository-url**: The url of the helm repository.

```yaml
dependency:
  name: helm
  charts:
    - repository-name: drone
      repository-url: https://drone.github.io/charts
```

You may see examples [here](https://github.com/little-angry-clouds/particle/wiki/Verifiers).

## Prepare
- **name**: The name of the helm chart.
- **values**: The configuration for the preparation. When using `helm`, it would be the values for the helm chart. **Optional**
- **version**: The version of the helm chart. **Optional**

```yaml
prepare:
  - name: drone/drone
    version: 0.1.7
    values:
      env:
        DRONE_SERVER_HOST: localhost
```

## Linter
It doesn't accept any parameter, just a list of commands that are executed at the OS level. It's recommendable that the first line is `set -e`. This way the step will fail when any of the commands return a failure.

```yaml
linter: |-
  set -e
  helm lint
```

You may see examples [here](https://github.com/little-angry-clouds/particle/wiki/Linters).
