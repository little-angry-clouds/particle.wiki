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
