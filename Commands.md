## Commands

In this section we'll see each command that `particle` supports and explain its function.

### Cleanup

It deletes whatever is installed in the kubernetes cluster. That is all that the `converge` and `prepare` commands install.

### Converge

It installs the main kubernetes manifests to the cluster. For example, when using the `helm` `provisioner` it will install the developed helm chart.

### Create

It creates the kubernetes cluster. For example, when using the `kind` `driver` it will create a `kind` cluster on your computer.

### Dependency

It adds the dependencies that the tests might need. For example, when using the `helm` `provisioner` it will add the helm repositories locally executing `helm repo add`. 

An example use case would be if you're developing an application that connects to a MySQL database, in this section you'd declare the helm chart that you want to deploy before your application. 

### Destroy

It destroys the kubernetes cluster. For example, when using the `kind` `driver` it will destroy the `kind` cluster on your computer.

### Init

It creates all the local files, from the kubernetes manifests to the `particle.yml` file. For example, when using the `helm` `provisioner` it will basically wrap the `helm init` command.

### Lint

It checks that all the files are correctly linted. There's no default linting method, since there might be an infinite amount, and you might want to execute multiple of them at a time, it doesn't make sense for `particle` to wrap them. The configuration for the linting is basically a list of commands that you want to execute in this step, and `particle` executes them. You can see more in the [configuration page](https://github.com/little-angry-clouds/particle/wiki/Configuration). 

### Prepare

It installs the dependencies that the `dependency` command makes available. For example, when using the `helm` `provisioner` it will install all the declared charts.

### Syntax

It checks that `particle.yml` has the correct syntax. It basically checks its schema, if it has keys that particle doesn't support, it will fail.

### Verify

It executes the tests. For example, if you're using the `helm` `provisioner`, it will basically execute `helm test`.
