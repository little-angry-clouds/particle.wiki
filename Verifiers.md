## Examples

### Bats

[Bats](https://github.com/bats-core/bats-core) is an automated testing system. It provides an extensible framework to do automated testing. 

#### Install

```bash
#!/bin/bash

set -euo pipefail

# Install bats
tag=1.1.0
batstmp="$(mktemp -d bats-core-"${tag}".XXXXX)"
cd "${batstmp}"
curl -sSLO https://github.com/bats-core/bats-core/archive/v"${tag}".tar.gz
tar -zxvf v"${tag}".tar.gz
cd ..
mkdir -p bats
bash "${batstmp}"/bats-core-"${tag}"/install.sh bats/
rm -rf "${batstmp}"

# Install libraries
mkdir -p particle/bats/lib/
git clone https://github.com/ztombol/bats-support particle/bats/lib/bats-support
git clone https://github.com/ztombol/bats-assert particle/bats/lib/bats-assert
wget https://raw.githubusercontent.com/bats-core/bats-detik/master/lib/detik.bash -O particle/bats/lib/detik.bash
wget https://raw.githubusercontent.com/bats-core/bats-detik/master/lib/linter.bash -O particle/bats/lib/linter.bash
wget https://raw.githubusercontent.com/bats-core/bats-detik/master/lib/utils.bash -O particle/bats/lib/utils.bash
chmod +x particle/bats/lib/*.bash
```

#### Example test

There's more examples [https://github.com/bats-core/bats-detik#examples](here).

Save the next file at `particle/default/test.bats`:

```bash
# Beware, this test assumes that the chart is called "nginx" and the provider is helm

# It uses relatives paths because of how bats loads its libraries
load "../bats/lib/detik"
load "../bats/lib/linter"
load "../bats/lib/bats-support/load"
load "../bats/lib/bats-assert/load"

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
