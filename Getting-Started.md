In this guide we'll walk you through how to install particle, create a helm chart and test it.

We'll be using the default `driver` and `provisioner`, which are `kind` and `helm`.

## Step 0: Install all
### Native installation

Before we can do anything, we need to have some tools installed. Those will be `helm` and `kubectl`. `kubectl` is not necessary for `particle` to work correctly, we'll use it only to explore the created cluster.

Let's install it with `brew`:

```bash
brew install kubectl helm
```

If you don't have brew, you'll have to install [helm](https://helm.sh/docs/intro/install/) and [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/) as its documentations states.

Now, you'll need to download particle.

Again, if you use brew:

```bash
brew tap little-angry-clouds/my-brews
brew install particle
```

If you don't, you can get the binary from GitHub's release page, decompress the file and move it to your PATH.

```bash
# You need curl and jq (https://stedolan.github.io/jq/)
curl -s https://api.github.com/repos/little-angry-clouds/particle/releases/latest | jq -r ".assets[].browser_download_url"
# It will return a list of combination of binaries from different architectures and OS, choose the one you want and download it
curl https://github.com/little-angry-clouds/particle/releases/download/v0.0.7/particle_0.0.7_linux_amd64.tar.gz -L -o particle.tar.gz
tar xzf particle.tar.gz
sudo mv particle /usr/local/bin
```

Once downloaded, you should add it your path. It might depend on your system, so you should make sure it's correctly done. Usually moving it to `/usr/local/bin` is enough.

```bash
sudo mv particle /usr/local/bin/
sudo chmod 550 /usr/local/bin/particle
```

Once installed, make sure the CLI is correctly installed and run:

```bash
particle version
```

You should see the CLI version.

## Step 0: Docker instalation

There's a docker image at [littleangryclouds/particle](https://hub.docker.com/r/littleangryclouds/particle). It has installed multiple tools:
- Multiple kubectl versions
- Helm 3
- Bats
- Yamllint
- Kubeval
- Kind
- kube-score
- kube-lint

It does not have an entrypoint, so you can use any of it freely.

The complete docker order would be:

```yaml
docker run -ti --volume $(pwd):/$(pwd | xargs -n1 basename) --volume /var/run/docker.sock:/var/run/docker.sock \
--volume /var/lib/docker/:/var/lib/docker/ --volume $HOME/.kube/kind-config:/root/.kube/config --net host \
--workdir /$(pwd | xargs -n1 basename) littleangryclouds/particle particle test
```

Now, that's a way too long command, so it would be recommended to do an alias to make the dockerized particle behave exactly like native particle would be:

```sh
alias particle="docker run -ti --volume $(pwd):/$(pwd | xargs -n1 basename) --volume /var/run/docker.sock:/var/run/docker.sock --volume /var/lib/docker/:/var/lib/docker/ --volume $HOME/.kube/kind-config:/root/.kube/config --net host --workdir /$(pwd | xargs -n1 basename) littleangryclouds/particle:v0.0.8 particle"
```

## Step 2: Create a helm chart

Now that the CLI is running locally, we'll begin to use it. It's time to create the helm chart. For example purposes, we'll call the chart `nginx`. 

You could create it with `helm chart create nginx`, but you'd need to add some stuff manually. Luckily, `particle` wrapps that command and does that stuff automatically:

```bash
particle init chart nginx
```

If there's no error, this command has created a directory named `nginx`. If you list it, you'll it's pretty much the same as creating the chart with `helm`. The main difference is the `particle` directory, which contains a default `scenario` with some default values.

The `particle.yml` will contain something like:

```yaml
driver:
  name: kind
provisioner:
  name: helm
lint: |-
  set -e
  helm lint
verifier:
  name: helm
```

## Step 3: Modify the chart

At this point we have the skeleton created. We just need to add some example functionality and do some tests. We'll only do cosmetic changes, since this is not the point of this document.

Let's suppose that instead of adding some cool templates to the chart, we only want to change the name of the deployment. We edit `templates/deployment.yaml` and change it:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: particle-{{ include "nginx.fullname" . }}
  # Prior: name: {{ include "nginx.fullname" . }}
  labels:
    {{- include "nginx.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
...
```

## Step 4: Test the chart

The next step would be test the chart. Test implies doing a bunch of stuff. We'll see the steps more deeply, but in a nutshell, testing implis running linters, install the chart in a real cluster and verify its state.

Particle is initialized with the default configuration, which means that all the tools used in the testing are done with the `helm` binary. 

For the sake of simplification in this example, the testing examples are:

- Lint with `helm lint`
- Create the kubernetes cluster with `kind`
- Install the chart with `helm upgrade --install`
- Verify that the state is the one desired with `helm test`
- Destroy the kubernetes cluster

All this, and more, will happen when you execute `particle test`. 

Here you can see a screencast of the execution of particle and the exploration of the cluster state with kubectl.

![Particle screencast](./img/particle.svg "Particle screencast")

To add more tests, you may check [helm's documentation](https://helm.sh/docs/topics/chart_tests/).

And that's it! If you want to continue learning how `particle` works, make sure to check out the rest of the [documentation](https://github.com/little-angry-clouds/particle/wiki/Home).
