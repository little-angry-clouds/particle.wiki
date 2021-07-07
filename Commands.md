In this section we'll see each command that `particle` supports and explain its function.

## Cleanup

It deletes whatever is installed in the kubernetes cluster. That is all that the `converge` and `prepare` commands install.

## Converge

It installs the main kubernetes manifests to the cluster. For example, when using the `helm` `provisioner` it will install the developed helm chart.

## Create

It creates the kubernetes cluster. For example, when using the `kind` `driver` it will create a `kind` cluster on your computer.

## Dependency

It adds the dependencies that the tests might need. For example, when using the `helm` `provisioner` it will add the helm repositories locally executing `helm repo add`.

An example use case would be if you're developing an application that connects to a MySQL database, in this section you'd declare the helm chart that you want to deploy before your application.

## Destroy

It destroys the kubernetes cluster. For example, when using the `kind` `driver` it will destroy the `kind` cluster on your computer.

## Init

It creates all the local files, from the kubernetes manifests to the `particle.yml` file. For example, when using the `helm` `provisioner` it will basically wrap the `helm init` command.

## Lint

It checks that all the files are correctly linted. It's not integrated in `particle`, in the sense that it doesn't offer an API. You can pass to it any number of verifiers and the ones you want. It will all be executed as a shell script.

By default, it will execute `helm lint`.

You can see more in the [configuration page](https://github.com/little-angry-clouds/particle/wiki/Configuration).

## Prepare

It installs the dependencies that the `dependency` command makes available. For example, when using the `helm` `provisioner` it will install all the declared charts.

## Syntax

It checks that `particle.yml` has the correct syntax. It basically checks its schema, if it has keys that particle doesn't support, it will fail.

## Verify

It executes the tests that check that what's deployed in the cluster, it's in the desired state. It's not integrated in `particle`, in the sense that it doesn't offer an API. You can pass to it any number of verifiers and the ones you want. It will all be executed as a shell script.

By default, it will execute `helm test`.

You can see more in the [configuration page](https://github.com/little-angry-clouds/particle/wiki/Configuration).
