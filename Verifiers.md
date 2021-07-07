## Examples

### Bats

[Bats](https://github.com/bats-core/bats-core) is an automated testing system. It provides an extensible framework to do automated testing. 

#### Install libraries

To install bats, check its [documentation](https://bats-core.readthedocs.io/en/stable/installation.html). The next bit it's to install interesting bats libraries. 

```bash
#!/bin/bash

set -euo pipefail

# Install libraries
mkdir -p bats/lib/
git clone https://github.com/ztombol/bats-support bats/lib/bats-support
git clone https://github.com/ztombol/bats-assert bats/lib/bats-assert
detiktmp="$(mktemp -d detik.XXXXX)"
cd "${detiktmp}"
wget https://github.com/bats-core/bats-detik/archive/refs/heads/master.zip
unzip master.zip
cd ..
cp ${detiktmp}/bats-detik-master/lib/*.bash bats/lib/
rm -rf "${detiktmp}"
chmod +x bats/lib/*.bash
```

#### Example test

Save the next file at `particle/default/test.bats`:

```bash
# Beware, this test assumes that the chart is called "nginx" and the provider is helm

# It uses relatives paths because of how bats loads its libraries
load "../../bats/lib/detik"
load "../../bats/lib/linter"
load "../../bats/lib/bats-support/load"
load "../../bats/lib/bats-assert/load"

DETIK_CLIENT_NAME="kubectl"

@test "verify the deployment" {
    run verify "there are 2 pods named 'nginx'"
    assert_success
    
    run verify "there is 1 service named 'nginx'"
    assert_success
}
```

Change the verifier configuration on your `particle.yml` file:

```yaml
verifier: |-
  set -e
  ./bats/bin/bats particle/default/test.bats
```

If your test fails, it won't show bats's error. To do so, enable the `--debug` flag.

There's more examples [https://github.com/bats-core/bats-detik#examples](here). And this one is a [real test](https://github.com/little-angry-clouds/charts/blob/master/alertmanager-actions/particle/default/test.bats) that I use for my charts.
