## Examples

### Yamllint
Yamllint is a linter for YAML files. It's not usable for the helm template files, since is not plain YAML. But we can use it with the `values.yaml` and `Chart.yaml` files1

#### Install

The quick way is:

```sh
sudo pip install yamllint
```

Check [their documentation](https://yamllint.readthedocs.io/en/stable/quickstart.html#installing-yamllint) to see more ways.

#### Example

```yaml
driver:
  name: kind
provisioner:
  name: helm
lint: |-
  set -e
  yamllint values.yaml
  helm lint
verifier: |-
  set -e
  helm test nginx
dependency:
  name: helm
```

### Kubeval
Kubeval is a tool for validating a Kubernetes YAML or JSON configuration file. It does so using schemas generated from the Kubernetes OpenAPI specification, and therefore can validate schemas for multiple versions of Kubernetes.

#### Install

If you have brew:

```sh
brew tap instrumenta/instrumenta
brew install kubeval
```

Check [their documentation](https://www.kubeval.com/installation/) to see more ways.

#### Example

```yaml
driver:
  name: kind
provisioner:
  name: helm
lint: |-
  set -e
  helm template . | kubeval
  helm lint
verifier: |-
  set -e
  helm test nginx
dependency:
  name: helm
```

### Kube-score
Kube-score is a tool that performs static code analysis of your Kubernetes object definitions. The output is a list of recommendations of what you can improve to make your application more secure and resilient. 

Some of the rules are pretty opiniated, so keep it in mind.

#### Install

If you have brew:

```sh
brew install kube-score/tap/kube-score
```

Check [their documentation](https://www.kubeval.com/installation/) to see more ways.

#### Example

The next example disables all the tests that by default would be activated when creating an empty chart. Is your job to make you chart comply with theese checks and then you stop ignoring them.

```yaml
---
driver:
  name: kind
provisioner:
  name: helm
lint: |-
  set -e
  yamllint values.yaml
  helm template . | kube-score score --ignore-test pod-probes --ignore-test \
    pod-networkpolicy --ignore-test container-resources --ignore-test \
    container-image-pull-policy --ignore-test container-security-context \
    --ignore-test container-image-tag --ignore-test container-security-context -
  helm lint
verifier: |-
  set -e
  helm test nginx
dependency:
  name: helm
```

You can see a list of the checks and its IDs [here](https://github.com/zegl/kube-score/blob/master/README_CHECKS.md).

### KubeLinter

#### Install

If you have brew:

```sh
brew install kube-linter
```

Check [their documentation](https://docs.kubelinter.io/#/?id=installing-kubelinter) to see more ways.

#### Example

The next example disables all the tests that by default would be activated when creating an empty chart. Is your job to make you chart comply with theese checks and then you stop ignoring them. To deactivate all the examples, you should create a `.kube-linter.yml` file at the root of your directory with the next contents:

```yaml
---
checks:
  addAllBuiltIn: true
  exclude:
    - "privileged-ports"
    - "default-service-account"
    - "no-liveness-probe"
    - "no-read-only-root-fs"
    - "no-readiness-probe"
    - "required-annotation-email"
    - "required-label-owner"
    - "run-as-non-root"
    - "unset-cpu-requirements"
    - "unset-memory-requirements"
```

And the next is the `particle` configuration:

```yaml
---
driver:
  name: kind
provisioner:
  name: helm
lint: |-
  set -e
  yamllint values.yaml
  helm template . | kube-linter lint -
  helm lint
verifier: |-
  set -e
  helm test nginx
dependency:
  name: helm
```

You can see a list of the checks and its IDs [here](https://docs.kubelinter.io/#/generated/checks).
