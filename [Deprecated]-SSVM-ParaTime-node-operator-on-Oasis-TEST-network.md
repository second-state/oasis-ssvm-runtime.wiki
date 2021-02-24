# NOTICE
The following guide is based on the Oasis **TEST** network. If you are looking for a guide to deploy ParaTime on the Oasis **Mainnet beta**, please refer to [this document](https://github.com/second-state/oasis-ssvm-runtime/wiki/SSVM-ParaTime-node-operator-on-Oasis-MAINNET-beta-network) instead.

Please notice that this is ***NOT a production version of ParaTime***. We will run the SSVM ParaTime beta for several weeks before we launch the production version.

# Overview

In this guide, you will deploy two different nodes including:

1. an Oasis Ethereum ParaTime node (**required**) and
1. a gateway node that provides public web3 RPC services (**optional**)

We suggest each node to be deployed on a separate virtual machine. To learn more about the Oasis Ethereum ParaTime, please visit https://www.oasiseth.org/

# TOC
- [NOTICE](#notice)
- [Overview](#overview)
- [TOC](#toc)
- [Architecture](#architecture)
- [Current TEST network parameters](#current-test-network-parameters)
- [Recommended Hardware](#recommended-hardware)
- [For setting up a ParaTime node](#for-setting-up-a-paratime-node)
  * [Environment Setup: Prepare environment and download pre-built binaries](#environment-setup--prepare-environment-and-download-pre-built-binaries)
  * [Submit your entity id](#submit-your-entity-id)
  * [Requirements before setting up a new ParaTime node](#requirements-before-setting-up-a-new-paratime-node)
  * [Run a ParaTime Node](#run-a-paratime-node)
  * [Update Entity Registration on your Oasis validator node](#update-entity-registration-on-your-oasis-validator-node)
  * [Check Your ParaTime node Status](#check-your-paratime-node-status)
- [For setting up a gateway node for the web3 JSONRPC](#for-setting-up-a-gateway-node-for-the-web3-jsonrpc)
  * [Environment Setup](#environment-setup)
  * [Run a web3 gateway node](#run-a-web3-gateway-node)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


# Architecture

To run the ParaTime node, you must already be an  Oasis validator with a registered entity ID on the network. You are probably already running:
- One or more validator nodes
- Optional non-validator nodes

The ParaTime node can replace a non-validator node since the ParaTime node provides all services the non-validator node provides. If you do not have any non-validator node, we recommend you spin up a new virtual machine to run the ParaTime node.

In this document, we will discuss how to
- Run a ParaTime node alongside with your validator node.
- Run an **optional** web3 gateway node to provide services to the public

The web3 gateway node is entirely optional. Your ParaTime node will participate in the consensus and earn OETHs regardless of whether you run the web3 gateway. However, if you do run a web3 gateway, it must reside on its own virtual machine.

In summary, your node network may look like this:
- Required: validator node
- Required: ParaTime node that also serves as a non-validator node
- Optional: additional non-validator nodes
- Optional: web3 gateway nodes


# Current TEST network parameters
- RUNTIME_ID: `000000000000000000000000000000000000000000000000000000000000ff01`
- OASIS_SEED_NODE_ADDRESS: `05EAC99BB37F6DAAD4B13386FF5E087ACBDDC450@34.86.165.6:26656`
- CHAIN ID: `69`
- Oasis-SSVM-Runtime & Gateway Version: [v1.2.2](https://github.com/second-state/oasis-ssvm-runtime/releases/tag/v1.2.2)
- Oasis-node Version: [v20.11.3](https://github.com/oasisprotocol/oasis-core/releases/tag/v20.11.3)

# Recommended Hardware

- CPU: 2.0 GHz x86-64 CPU
- Memory: 4GB RAM
- Disk: 500GB High-Speed Storage (SSD)
- For your reference, we deploy our own ParaTime node on Azure D4S V3 instances (4 VCPU, 16GB Memory, 500GB Disk space)

# For setting up a ParaTime node

## Environment Setup: Prepare environment and download pre-built binaries

### Operating System

We provide pre-built binaries for ***Ubuntu 18.04/20.04***.

### Get SSVM

The `libssvm-evmc.so` MUST be put into `/ssvm` folder.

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
wget https://github.com/oasisprotocol/oasis-core/releases/download/v20.11.3/oasis_core_20.11.3_linux_amd64.tar.gz
tar zxvf oasis_core_20.11.3_linux_amd64.tar.gz
cp oasis_core_20.11.3_linux_amd64/oasis-node ./
rm -r oasis_core_20.11.3_linux_amd64 oasis_core_20.11.3_linux_amd64.tar.gz

# Testnet genesis
wget https://github.com/oasisprotocol/public-testnet-artifacts/releases/download/2020-09-15/genesis.json

# oasis-ssvm-runtime
wget https://github.com/second-state/oasis-ssvm-runtime/releases/download/v1.2.2/oasis-ssvm-runtime.tgz
tar zxvf oasis-ssvm-runtime.tgz
rm oasis-ssvm-runtime.tgz
```

### Copy the `entity.json` from your validator node

```bash
cd /path/to/your/mainnet/folder
mkdir entity
cd entity
scp YourOtherNode:/path/to/your/entity.json ./entity.json
```

#### Create your entity if you don't have one

Please refer to the [Oasis: Create your entity guide](https://docs.oasis.dev/general/run-a-node/set-up-your-node/run-validator#creating-your-entity) to generate your own entity.

The **entity id** is required. We must add your entity id to our ParaTime allowlist to make sure you have the permission to run a runtime node.

#### Setup an Oasis node if you don't have one

You need an Oasis node to submit `register node` transactions. If you don't have one of these nodes, please follow the oasis docs to set up a [Validator Node](https://docs.oasis.dev/general/run-a-node/set-up-your-node/run-validator) or a [Non-Validator Node](https://docs.oasis.dev/general/run-a-node/set-up-your-node/run-non-validator)

### The file structure

```bash
/ssvm/libssvm-evmc.so

/path/to/your/testnet/folder
├── entity 
│   └── entity.json
├── genesis.json
├── gateway
├── oasis-node
└── oasis-ssvm-runtime
```

## Submit your entity id

Please refer to [our ParaTime entities repo](https://github.com/second-state/oasis-ssvm-paratime-entities).
Follow the README and [an example](https://github.com/second-state/oasis-ssvm-paratime-entities/pull/1) to learn how to submit your entity id.

## Requirements before setting up a new ParaTime node
- You must create your own entity first. If you don't have an entity, please follow the [Oasis Official Guide](https://docs.oasis.dev/general/run-a-node/set-up-your-node/running-a-node#creating-your-entity) to generate one.
- You must submit your entity id to us. This information is required to register for the allowlist of joining our ParaTime.
- To run one runtime compute node, you must have 100 TEST token to stake. This is limited by oasis-genesis, 100 TEST per runtime compute node.
- You can use the following command to check your escrow information and NONCE on your validator/non-validator node:

```
oasis-node stake account info -a unix:/path/to/your/internal.sock \
  --stake.account.address <your_account_address>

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

## Run a ParaTime Node

- Make sure you should use a proper IP for `$EXTERNAL_IP`.
- You should expose the following ports: `9100`, `9200`, `26656`, `8545`
  - `9100`: This port is for OasisParaTime gateway connection.
  - `9200`: This port is for OasisParaTime P2P connection.
  - `26656`: This port is for tendermint consensus gossip.
  - `8545`: This port is for JSONRPC endpoint.

```
# In /path/to/your/testnet/folder folder
export RUNTIME_ID=<SSVM_RUNTIME_ID, see the current parameters section in this wiki>
export EXTERNAL_IP=<YOUR_EXTERNAL_IP>
export ENTITY_DIR=/path/to/your/testnet/folder/entity
export DATA_DIR=/path/to/your/testnet/folder/node
export GENESIS_JSON=/path/to/your/testnet/folder/genesis.json
export RUNTIME_BINARY=/path/to/your/testnet/folder/oasis-ssvm-runtime
export SEED_NODE_ADDRESS=<OASIS_SEED_NODE_ADDRESS>

mkdir -m 700 -p node
oasis-node \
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
  --consensus.tendermint.core.listen_address tcp://0.0.0.0:26656 \
  --worker.client.addresses $EXTERNAL_IP:9100 \
  --worker.p2p.addresses $EXTERNAL_IP:9200
```

After starting the ParaTime node, your ParaTime node ID will be generated automatically at `$DATA_DIR/identity_pub.pem`

```
cat $DATA_DIR/identity_pub.pem

(output below)
-----BEGIN ED25519 PUBLIC KEY-----
k3g1TUDwhI5ELAVxaomUq5zKEGnzTF74QgIdyTdYadM=
-----END ED25519 PUBLIC KEY-----
```

## Update Entity Registration on your Oasis validator node

- This step is to add your new ParaTime node to your entity.
- Join all your node IDs (Including your **validator node ID** and **other node IDs**) by `,` to get `$NODE_IDS`.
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
  --debug.dont_blame_oasis

oasis-node consensus submit_tx \
    --transaction.file $OUTPUT_TX \
    --address unix:/path/to/internal.sock
```

## Check Your ParaTime node Status

- Check ParaTime node is ready. Peform the following on your Oasis validator node:

```
oasis-node registry node list -v -a unix:/path/to/internal.sock | grep <RUNTIME_NODE_ID>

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

- Check ParaTime node is synced. Perform the following on the ParaTime node you just setup:

```
oasis-node control is-synced -a unix:/path/to/internal.sock

(output below)
node completed initial syncing
```

After your runtime nodes are synced and registered, please wait about an epoch time to join the consensus if your nodes are selected by the oasis consensus layer.

# For setting up a gateway node for the web3 JSONRPC

## Environment Setup

On the gateway node, you only need the `oasis-core`, `libssvm-evmc.so`, and `gateway`.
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
wget https://github.com/oasisprotocol/oasis-core/releases/download/v20.11.3/oasis_core_20.11.3_linux_amd64.tar.gz
tar zxvf oasis_core_20.11.3_linux_amd64.tar.gz
cp oasis_core_20.11.3_linux_amd64/oasis-node ./
rm -r oasis_core_20.11.3_linux_amd64 oasis_core_20.11.3_linux_amd64.tar.gz

# genesis
wget https://github.com/oasisprotocol/public-testnet-artifacts/releases/download/2020-09-15/genesis.json

# oasis-ssvm-runtime and gateway
wget https://github.com/second-state/oasis-ssvm-runtime/releases/download/v1.2.2/oasis-ssvm-runtime.tgz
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

## Run a web3 gateway node

- You should expose the following ports: `9100`, `9200`, `26656`, `8545`
  - `9100`: This port is for OasisParaTime gateway connection.
  - `9200`: This port is for OasisParaTime P2P connection.
  - `26656`: This port is for tendermint consensus gossip.
  - `8545`: This port is for JSONRPC endpoint.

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

### Run web3 gateway node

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
