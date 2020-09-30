# TOC
- [NOTICE](#notice)
- [Overview](#overview)
- [Current TEST network parameters](#current-test-network-parameters)
- [For setting up a runtime node](#for-setting-up-a-runtime-node)
  * [Environment Setup](#environment-setup)
    + [Get SSVM](#get-ssvm)
    + [Get oasis-core, testnet genesis, and oasis-ssvm-runtime](#get-oasis-core--testnet-genesis--and-oasis-ssvm-runtime)
    + [Create your entity if you don't have one](#create-your-entity-if-you-don-t-have-one)
    + [The file structure](#the-file-structure)
  * [Requirements before setting up a new runtime node](#requirements-before-setting-up-a-new-runtime-node)
  * [Run a Runtime Node](#run-a-runtime-node)
  * [Update your Entity Registration](#update-your-entity-registration)
  * [Check Your Runtime & Node Status](#check-your-runtime---node-status)
- [For setting up a client node for the JSONRPC gateway](#for-setting-up-a-client-node-for-the-jsonrpc-gateway)
  * [Environment Setup](#environment-setup-1)
    + [Get SSVM](#get-ssvm-1)
    + [Get latest oasis-core, testnet genesis, and oasis-ssvm-runtime](#get-latest-oasis-core--testnet-genesis--and-oasis-ssvm-runtime)
    + [The file structure](#the-file-structure-1)
  * [Run a client node and gateway](#run-a-client-node-and-gateway)
    + [Create config.lightweight.yml in your/testnet/folder](#create-configlightweightyml-in-your-testnet-folder)
    + [Run client node](#run-client-node)
    + [Run gateway in another window](#run-gateway-in-another-window)


# NOTICE
The following guide is based on the Oasis **TEST** network. If you are looking for a guide to deploy ParaTime on the Oasis **Mainnet beta**, please refer to [this document](https://github.com/second-state/oasis-ssvm-runtime/wiki/SSVM-ParaTime-node-operator-on-Oasis-MAINNET-beta-network) instead.

# Overview

In this guide, you will deploy two different nodes including (a) one runtime node which runs SSVM runtime and (b) one client node which provides JSONRPC gateway and WebSocket to your web3 client. 

# Current TEST network parameters
- RUNTIME_ID: `000000000000000000000000000000000000000000000000000000000000ff01`
- OASIS_SEED_NODE_ADDRESS: `05EAC99BB37F6DAAD4B13386FF5E087ACBDDC450@34.86.165.6:26656`
- CHAIN ID: `69`

# For setting up a runtime node

## Environment Setup

We provide pre-built binaries for Ubuntu 18.04 or 20.04.

### Get SSVM

The `libssvm-evmc.so` must be put into `/ssvm` folder.

```bash
mkdir /ssvm \
    && cd /ssvm \
    && curl -LO https://github.com/second-state/ssvm-evmc/releases/download/evmc6-0.1.1-rc1/libssvm-evmc.so
```

### Get oasis-core, testnet genesis, and oasis-ssvm-runtime

```bash
mkdir /path/to/your/testnet/folder
cd /path/to/your/testnet/folder

# Oasis-Core
wget https://github.com/oasisprotocol/oasis-core/releases/download/v20.11/oasis_core_20.11_linux_amd64.tar.gz
tar zxvf oasis_core_20.11_linux_amd64.tar.gz
cp oasis_core_20.11_linux_amd64/oasis-node ./
rm -r oasis_core_20.11_linux_amd64 oasis_core_20.11_linux_amd64.tar.gz

# Testnet genesis
wget https://github.com/oasisprotocol/public-testnet-artifacts/releases/download/2020-09-15/genesis.json

# oasis-ssvm-runtime
wget https://github.com/second-state/oasis-ssvm-runtime/releases/download/v1.1.0/oasis-ssvm-runtime.tgz
tar zxvf oasis-ssvm-runtime.tgz
rm oasis-ssvm-runtime.tgz
```

### Create your entity if you don't have one

Please refer to the [Oasis: Create your entity guide](https://docs.oasis.dev/general/run-a-node/set-up-your-node/run-validator#creating-your-entity) to generate your own entity.

The **entity id** is required. We must add your entity id to our ParaTime allowlist to make sure you have the permission to run a runtime node.


### The file structure

```bash
/ssvm/libssvm-evmc.so

/path/to/your/testnet/folder
├── entity 
│   ├── entity.json
│   ├── entity.pem
│   └── entity_genesis.json
├── genesis.json
├── gateway
├── oasis-node
└── oasis-ssvm-runtime
```

## Requirements before setting up a new runtime node
- You must create your own entity first. If you don't have an entity, please follow the [Oasis Official Guide](https://docs.oasis.dev/general/run-a-node/set-up-your-node/running-a-node#creating-your-entity) to generate one.
- You must submit your entity id to us. This information is required to register for the allowlist of joining our ParaTime.
- To run one runtime node, you must have 100 TEST token to stack. This is limited by oasis-genesis, 100 TEST per runtime node.
- You can use the following command to get your escrow information and NONCE:

```
oasis-node stake account info -a unix:/path/to/internal.sock \
  --stake.account.address your_account_address

(output below)
General Account:
  Balance: TEST 0.000000499
  Nonce:   19
Escrow Account:
  Active:
    Balance:      TEST 51088.150380224
    Total Shares: 50892960329748
  Debonding:
    Balance:      TEST 0.0
    Total Shares: 0
```

## Run a Runtime Node

- Make sure you should use proper IP for `$EXTERNAL_IP`.
- Your `$EXTERNAL_IP:9100` should be able to connect by the gateway.
- Your `$EXTERNAL_IP:9200` should be able to connect by other runtime nodes.
- Your `$EXTERNAL_IP:26656` should be able to connect by tendermint.

```
export ENTITY_ID=<YOUR_ENTITY_ID>
export RUNTIME_ID=<SSVM_RUNTIME_ID, see the specification in the bottom of this wiki>
export NONCE=<YOUR_NONCE>
export EXTERNAL_IP=<YOUR_EXTERNAL_IP>
export ENTITY_JSON=/path/to/testnet/folder/entity/entity.json
export GENESIS_JSON=/path/to/testnet/folder/genesis.json
export RUNTIME_BINARY=/path/to/testnet/folder/oasis-ssvm-runtime
export DATA_DIR=/path/to/testnet/folder/node
export SEED_NODE_ADDRESS=<OASIS_SEED_NODE_ADDRESS>

mkdir -m 0700 $DATA_DIR
$HOME/testnet/oasis-node \
  --datadir $DATA_DIR \
  --log.level warn \
  --log.format json \
  --log.file $DATA_DIR/node.log \
  --worker.registration.entity $ENTITY_DIR/entity.json \
  --genesis.file $GENESIS_JSON \
  --storage.backend badger \
  --worker.storage.enabled \
  --worker.compute.enabled \
  --worker.runtime.provisioner unconfined \
  --worker.executor.schedule_check_tx.enabled \
  --grpc.log.debug \
  --runtime.supported $RUNTIME_ID \
  --runtime.history.tag_indexer.backend bleve \
  --worker.runtime.paths $RUNTIME_ID=$RUNTIME_BINARY \
  --debug.dont_blame_oasis \
  --consensus.tendermint.p2p.seed $SEED_NODE_ADDRESS \
  --consensus.tendermint.core.listen_address tcp://0.0.0.0:26657 \
  --worker.client.addresses $EXTERNAL_IP:9100 \
  --worker.p2p.addresses $EXTERNAL_IP:9200
```

After running runtime node, your runtime node ID will be generated automatically at `$DATA_DIR/identity_pub.pem`

```
cat $DATA_DIR/identity_pub.pem

(output below)
-----BEGIN ED25519 PUBLIC KEY-----
k3g1TUDwhI5ELAVxaomUq5zKEGnzTF74QgIdyTdYadM=
-----END ED25519 PUBLIC KEY-----
```

## Update your Entity Registration

- This step is to add your new runtime node to your entity.
- Join all your node IDs by `,` to get `$NODE_IDS`.
- Run the following commands on **your validator node** with enough stake:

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
    --address unix:/path/to/your/node/internal.sock
```

## Check Your Runtime & Node Status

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

After your runtime nodes are synced and registered, please wait about an epoch time to join the consensus if your nodes are selected by the oasis consensus layer.

# For setting up a client node for the JSONRPC gateway

## Environment Setup

On the client node, you only need the `oasis-core`, `libssvm-evmc.so`, and `gateway`.
We provide pre-built binaries for Ubuntu 18.04 or 20.04.

### Get SSVM

The `libssvm-evmc.so` must be put into `/ssvm` folder.

```bash
mkdir /ssvm \
    && cd /ssvm \
    && curl -LO https://github.com/second-state/ssvm-evmc/releases/download/evmc6-0.1.1-rc1/libssvm-evmc.so
```

### Get latest oasis-core, testnet genesis, and oasis-ssvm-runtime
```bash
# oasis-node
wget https://github.com/oasisprotocol/oasis-core/releases/download/v20.11/oasis_core_20.11_linux_amd64.tar.gz
tar zxvf oasis_core_20.11_linux_amd64.tar.gz
cp oasis_core_20.11_linux_amd64/oasis-node ./
rm -r oasis_core_20.11_linux_amd64 oasis_core_20.11_linux_amd64.tar.gz

# genesis
wget https://github.com/oasisprotocol/public-testnet-artifacts/releases/download/2020-09-15/genesis.json

# oasis-ssvm-runtime and gateway
wget https://github.com/second-state/oasis-ssvm-runtime/releases/download/v1.1.0/oasis-ssvm-runtime.tgz
tar zxvf oasis-ssvm-runtime.tgz
rm oasis-ssvm-runtime.tgz
```

### The file structure

```bash
/ssvm/libssvm-evmc.so

/path/to/your/testnet/folder
├── genesis.json
├── gateway
├── oasis-node
└── oasis-ssvm-runtime
```

## Run a client node and gateway

### Create config.lightweight.yml in your/testnet/folder

```yml
datadir: /path/to/your/testnet/data_dir
log:
  level: warn
  format: json
  file: /path/to/your/log
genesis:
  file: /path/to/your/testnet/genesis.json
storage:
  backend: client
grpc:
  log:
    debug: true
runtime:
  supported: "<RUNTIME_ID>"
  history:
    tag_indexer:
      backend: bleve
worker:
  p2p:
    enabled: true
consensus:
  tendermint:
    core:
      listen_address: tcp://0.0.0.0:26656
    p2p:
      seed:
        - "<OASIS_SEED_NODE_ADDRESS>"
```

### Run client node

```bash
# run node
oasis-node --config ./config.lightweight.yml
```

### Run gateway in another window

```bash
# run gateway
export RUNTIME_ID=<RUNTIME_ID>
gateway \
  --interface 0.0.0.0 \ # Remove this line, if you don't want to expose your gateway.
  --node-address unix:./node/internal.sock \
  --runtime-id $RUNTIME_ID
```