## Environment Setup
You can pull our official docker image or install the dependencies manually.

### Use our docker image

#### Get latest docker image
```bash
docker pull secondstate/oasis-ssvm
```

#### Get latest oasis-core & oasis-ssvm-runtime
```bash
git clone https://github.com/oasisprotocol/oasis-core.git --branch v20.9
git clone https://github.com/second-state/oasis-ssvm-runtime.git --branch ssvm
```

#### Launch environment
```bash
docker run -it \
  --name oasis-ssvm \
  --security-opt apparmor:unconfined \
  --security-opt seccomp=unconfined \
  -e OASIS_UNSAFE_SKIP_AVR_VERIFY=1 \
  -e OASIS_UNSAFE_SKIP_KM_POLICY=1 \
  -v $(pwd):/root/code \
  -w /root/code \
  secondstate/oasis-ssvm \
  bash
```

#### Build oasis-core & oasis-ssvm-runtime
```bash
cd ~/code/oasis-ssvm-runtime
rustup target add x86_64-fortanix-unknown-sgx
make -C ../oasis-core
make symlink-artifacts OASIS_CORE_SRC_PATH=../oasis-core
make
```

#### Check results
- After compilation, you'll get the following binaries:
    - `oasis-core/go/oasis-node/oasis-node`
    - `oasis-ssvm-runtime/target/default/debug/gateway`
    - `oasis-ssvm-runtime/target/default/debug/oasis-ssvm-runtime`

### Setup environment manually

#### Install dependencies
```bash
export GO_VERSION=1.15.1
export GO_PROTOC_VERSION=3.6.1
export GO_PROTOC_GEN_GO_VERSION=1.21.0
export GOLANGCILINT_VERSION=1.28.2
export GOCOVMERGE_VERSION=b5bfa59ec0adc420475f97f89b58045c721d761c
export GOFUMPT_VERSION=abc0db2c416aca0f60ea33c23c76665f6e7ba0b6
export RUST_NIGHTLY_VERSION=2020-08-29

export DEBIAN_FRONTEND=noninteractive

apt-get update -qq && apt-get upgrade -qq && apt-get install -qq \
    build-essential git gdb cmake \
    curl wget unzip \
    pkg-config software-properties-common \
    python python-pyelftools \
    # for gitlint
    python-pip \
    # for rust openssl
    libssl-dev libcurl4-openssl-dev \
    # for benchmarks
    python3-prometheus-client \
    # for seccomp Go bindings support
    libseccomp-dev \
    # for bubblewrap
    libcap2 && \
    apt-get autoclean && apt-get autoremove && rm -rf /var/cache/apt/archives/* && \
    # for linting Git commits
    pip install gitlint

export GOPATH="/go"
export PATH="${HOME}/.cargo/bin:/go/bin:/usr/local/go/bin:${PATH}"

# Install protobuf (apt system v3.0 fails to compile our protos).
wget https://github.com/google/protobuf/releases/download/v${GO_PROTOC_VERSION}/protoc-${GO_PROTOC_VERSION}-linux-x86_64.zip && \
    unzip protoc-${GO_PROTOC_VERSION}-linux-x86_64.zip -x readme.txt -d /usr && \
    rm protoc-${GO_PROTOC_VERSION}-linux-x86_64.zip && \
    chmod a+rx /usr/bin/protoc

# Install Rust.
curl "https://sh.rustup.rs" -sfo rustup.sh && \
    sh rustup.sh -y --default-toolchain nightly-${RUST_NIGHTLY_VERSION} && \
    rustup target add x86_64-fortanix-unknown-sgx && \
    rustup component add rustfmt && \
    cargo install --version 0.4.0 fortanix-sgx-tools && \
    cargo install --version 0.8.2 sgxs-tools && \
    cargo install cargo-audit

# Install Go and utilities.
wget https://dl.google.com/go/go${GO_VERSION}.linux-amd64.tar.gz && \
    tar -C /usr/local -xzf go${GO_VERSION}.linux-amd64.tar.gz && \
    rm go${GO_VERSION}.linux-amd64.tar.gz && \
    mkdir -p /go/bin && \
    # Install a specific version of protoc-gen-go.
    GO111MODULE=on go get google.golang.org/protobuf/cmd/protoc-gen-go@v${GO_PROTOC_GEN_GO_VERSION} && \
    go get github.com/golang/protobuf/protoc-gen-go && \
    # Install golangci-lint.
    curl -sfL https://install.goreleaser.com/github.com/golangci/golangci-lint.sh | bash -s -- -b /tmp/bin v${GOLANGCILINT_VERSION} && \
    mv /tmp/bin/golangci-lint /go/bin && \
    # Install gocovmerge for e2e coverage.
    GO111MODULE=on go get github.com/wadey/gocovmerge@${GOCOVMERGE_VERSION} && \
    # Install nancy for auditing dependencies.
    curl -sfL -o nancy https://github.com/sonatype-nexus-community/nancy/releases/download/v0.0.39/nancy-linux.amd64-v0.0.39 && \
    echo 'eb3a93d7db24d115e6e67a2b17dba402978f856c891fa6f0ff09ad17ac53ebb5 nancy' | sha256sum -c && \
    mv nancy /go/bin/nancy && \
    chmod +x /go/bin/nancy && \
    # Install gofumpt for code formatting.
    GO111MODULE=on go get mvdan.cc/gofumpt@${GOFUMPT_VERSION} && \
    GO111MODULE=on go get mvdan.cc/gofumpt/gofumports@${GOFUMPT_VERSION}

# Install bubblewrap (we need version 0.3.3 which is not available for 18.04).
wget http://archive.ubuntu.com/ubuntu/pool/main/b/bubblewrap/bubblewrap_0.3.3-2_amd64.deb && \
    echo '1cf9bdae5cfab75f292fad9ee0ef76a7c55243dbc0515709624b2a9573d19447 bubblewrap_0.3.3-2_amd64.deb' | sha256sum -c && \
    dpkg -i bubblewrap_0.3.3-2_amd64.deb && \
    rm bubblewrap_0.3.3-2_amd64.deb

# Install ssvm dependency
mkdir /ssvm \
    && cd ssvm \
    && curl -LO https://github.com/second-state/ssvm-evmc/releases/download/evmc6-0.1.1-rc1/libssvm-evmc.so

# (Optional) Install nodejs for running web3.js
curl -sL https://deb.nodesource.com/setup_14.x | bash
apt update && apt install -y clang llvm nodejs 
```

#### Get latest oasis-core & oasis-ssvm-runtime
```bash
git clone https://github.com/oasisprotocol/oasis-core.git --branch v20.9
git clone https://github.com/second-state/oasis-ssvm-runtime.git --branch ssvm
```

#### Build oasis-core & oasis-ssvm-runtime
```bash
export OASIS_UNSAFE_SKIP_AVR_VERIFY=1
export OASIS_UNSAFE_SKIP_KM_POLICY=1
cd oasis-ssvm-runtime
rustup target add x86_64-fortanix-unknown-sgx
make -C ../oasis-core
make symlink-artifacts OASIS_CORE_SRC_PATH=../oasis-core
make
```

## Requirements before setting up your compute node

- You need to have an entity with some stake.
- To deploy runtimes on Amber Network, you need to have 10000 AMBER in stake per runtime.
- To add nodes to your runtime, you need to have 100 AMBER in stake per node.
- For example, to check status of account `oasis1qrmeqm709yht440e2ypf672p3h2r3gteyqyn6wcp`, use:

```
oasis-node stake account info -a unix:/path/to/internal.sock \
  --stake.account.address oasis1qrmeqm709yht440e2ypf672p3h2r3gteyqyn6wcp

(output below)
General Account:
  Balance: AMBER 0.000000499
  Nonce:   19
Escrow Account:
  Active:
    Balance:      AMBER 51088.150380224
    Total Shares: 50892960329748
  Debonding:
    Balance:      AMBER 0.0
    Total Shares: 0
```

## Register Runtime

- Choose a runtime ID you'd like to use. Make sure your runtime ID follows [Runtime ID Spec](https://github.com/oasisprotocol/oasis-core/blob/master/docs/runtime/identifiers.md).
- You can use `--runtime.genesis.state` option to initialize your runtime state.
- Run the following commands on your validator node with enough stake:

```
export ENTITY_ID=<YOUR_ENTITY_ID>
export RUNTIME_ID=<YOUR_RUNTIME_ID>
export NONCE=<YOUR_NONCE>
export ENTITY_DIR=/path/to/entity/
export GENESIS_JSON=/path/to/genesis.json
export OUTPUT_TX=/path/to/register_runtime.tx

oasis-node registry runtime gen_register \
  --transaction.fee.gas 10000 \
  --transaction.fee.amount 0 \
  --transaction.file $OUTPUT_TX \
  --transaction.nonce $NONCE \
  --genesis.file $GENESIS_JSON \
  --signer.backend file \
  --signer.dir $ENTITY_DIR \
  --runtime.id $RUNTIME_ID \
  --runtime.kind compute \
  --runtime.executor.group_size 1 \
  --runtime.merge.group_size 1 \
  --runtime.txn_scheduler.group_size 1 \
  --runtime.storage.group_size 1 \
  --runtime.admission_policy entity-whitelist \
  --runtime.admission_policy_entity_whitelist $ENTITY_ID \
  --debug.dont_blame_oasis \
  --debug.allow_test_keys \
  --runtime.genesis.state /path/to/oasis_genesis_testing.json

oasis-node consensus submit_tx \
    --transaction.file $OUTPUT_TX \
    --address unix:/path/to/internal.sock
```

## Run a Runtime Node

- Make sure you should use proper IP for `$EXTERNAL_IP`.
- Your `$EXTERNAL_IP:9100` should be able to connect by gateway.
- If you have multiple runtime nodes, your `$EXTERNAL_IP:9200` should be able to connect by other runtime nodes.

```
export ENTITY_ID=<YOUR_ENTITY_ID>
export RUNTIME_ID=<YOUR_RUNTIME_ID>
export NONCE=<YOUR_NONCE>
export EXTERNAL_IP=<YOUR_EXTERNAL_IP>
export ENTITY_JSON=/path/to/entity/entity.json
export GENESIS_JSON=/path/to/genesis.json
export RUNTIME_BINARY=/path/to/oasis-ssvm-runtime
export DATA_DIR=/path/to/runtime-node/
export SEED_NODE_ADDRESS=902521223C5095D74CF97E6CEE86A85038467547@34.86.145.181:26656

mkdir -m 0700 $DATA_DIR
oasis-node \
  --datadir $DATA_DIR \
  --log.level debug \
  --log.format json \
  --log.file $DATA_DIR/node.log \
  --worker.registration.entity $ENTITY_JSON \
  --genesis.file $GENESIS_JSON \
  --storage.backend badger \
  --worker.storage.enabled \
  --worker.compute.enabled \
  --worker.runtime.provisioner unconfined \
  --worker.txn_scheduler.check_tx.enabled \
  --grpc.log.debug \
  --runtime.supported $RUNTIME_ID \
  --runtime.history.tag_indexer.backend bleve \
  --worker.runtime.paths $RUNTIME_ID=$RUNTIME_BINARY \
  --consensus.tendermint.debug.addr_book_lenient \
  --consensus.tendermint.debug.allow_duplicate_ip \
  --debug.dont_blame_oasis \
  --debug.allow_test_keys \
  --consensus.tendermint.p2p.seed $SEED_NODE_ADDRESS \
  --consensus.tendermint.core.listen_address tcp://0.0.0.0:26657 \
  --worker.client.addresses $EXTERNAL_IP:9100 \
  --worker.p2p.addresses $EXTERNAL_IP:9200
```

After running runtime node, your runtime node ID will be at `$DATA_DIR/identity_pub.pem`

```
cat $DATA_DIR/identity_pub.pem

(output below)
-----BEGIN ED25519 PUBLIC KEY-----
k3g1TUDwhI5ELAVxaomUq5zKEGnzTF74QgIdyTdYadM=
-----END ED25519 PUBLIC KEY-----
```

## Update Entity Registration

- This step is to add your new runtime node to your entity.
- Join all your node IDs by `,` to get `$NODE_IDS`.
- Run the following commands on your validator node with enough stake:

```
export NONCE=<YOUR_NONCE>
export ENTITY_DIR=/path/to/entity/
export GENESIS_JSON=/path/to/genesis.json
export OUTPUT_TX=/path/to/update_entity.tx
export NODE_IDS=<NODE_ID_1>,<NODE_ID_2>,...,<NODE_ID_X>

oasis-node registry entity update \
  --signer.dir $ENTITY_DIR  \
  --entity.node.id $NODE_IDS

oasis-node registry entity gen_register \
  --genesis.file $GENESIS_JSON \
  --signer.backend file \
  --signer.dir $ENTITY_DIR \
  --transaction.file $OUTPUT_TX \
  --transaction.fee.gas 7000 \
  --transaction.fee.amount 0 \
  --transaction.nonce $NONCE \
  --debug.dont_blame_oasis \
  --debug.allow_test_keys

oasis-node consensus submit_tx \
    --transaction.file $OUTPUT_TX \
    --address unix:/serverdir/node/internal.sock
```

## Check Your Runtime & Node Status

- List all registered runtimes and make sure your runtime is ready (on validator node):

```
oasis-node registry runtime list -a unix:/path/to/internal.sock

(output below)
000000000000000000000000000000000000000000000000000000000000ff00
...
```

- Check runtime node is ready (on validator node):

```
oasis-node registry node list -v -a unix:/path/to/internal.sock | grep <YOUR_RUNTIME_NODE_ID>

(output below)
{
  "v": 1,
  "id": "KydnX3Ys46J4fxk8Ac5Ni3cTPxi/RbDJGHrUwZ1jYMI=",
  "entity_id": "rbUaXSUbCvrZrYiC0H4eLyGVZvrFkQEOrQoZjaDAolE=",
  "expiration": 1899,
  "tls": {
    "pub_key": "zasV0BVNe2stKCP1FD5PMk3GZDxN8gJ7SVkThjlF5rk=",
    "next_pub_key": "Dp8jy2vUDP4piqZ3rWHjjL2VE9jaQ07k7oOsozql9Sk=",
    "addresses": [
      "zasV0BVNe2stKCP1FD5PMk3GZDxN8gJ7SVkThjlF5rk=@52.187.57.14:9100",
      "Dp8jy2vUDP4piqZ3rWHjjL2VE9jaQ07k7oOsozql9Sk=@52.187.57.14:9100"
    ]
  },
  "p2p": {
    "id": "wIeoVq3awtulSqz8FZ/9EEZVnkMiTvOj1Q5Goh++4f8=",
    "addresses": [
      "52.187.57.14:9200"
    ]
  },
  "consensus": {
    "id": "41F7S7yF3qxarnaXwdEVXOK8LvgbpW/x+aiWF8t1sgc=",
    "addresses": null
  },
  "runtimes": [
    {
      "id": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/wM=",
      "version": {
        "Major": 0,
        "Minor": 3,
        "Patch": 0
      },
      "capabilities": {},
      "extra_info": null
    }
  ],
  "roles": 3
}
```

- Check runtime node is synced (on runtime node):

```
oasis-node control is-synced -a unix:/path/to/internal.sock

(output below)
node completed initial syncing
```

## Run Gateway and Connect to Runtime Node

- First, make sure your gatewy can connect to you runtime node:

```
nc -vz <EXTERNAL_IP> 9100

(output below)
Connection to <EXTERNAL_IP> 9100 port [tcp/*] succeeded!
```

- Run gateway (add `--interface 0.0.0.0` if your want to expose your gateway)

```
export RUNTIME_ID=<YOUR_RUNTIME_ID>
/path/to/gateway \
    --node-address unix:/path/to/internal.sock \
    --runtime-id $RUNTIME_ID
```

## Use Web3.js to Test Your Gateway

- Here we use our `erc20.js` to test our Ewasm contract on `oasis-ssvm-runtime`
- Run tests:

```
wget https://raw.githubusercontent.com/second-state/oasis-ssvm-runtime/ssvm/resources/erc20/erc20.js
npm install web3 truffle-hdwallet-provider
node erc20.js

(output below)
Web3 is connected.
accounts: ["0x1cCA28600d7491365520B31b466f88647B9839eC","0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58"]
ERC-20 contract created at 0xdb1Fa1e892f5490dd706FeCCC7F2e4cA6aB5ebe7

contract.balanceOf(0x1cCA28600d7491365520B31b466f88647B9839eC) = 1000
contract.balanceOf(0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58) = 0

Transfer 1 token from address(0x1cCA28600d7491365520B31b466f88647B9839eC) to address(0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58)

contract.balanceOf(0x1cCA28600d7491365520B31b466f88647B9839eC) = 999
contract.balanceOf(0xB8b3666d8fEa887D97Ab54f571B8E5020c5c8b58) = 1
```