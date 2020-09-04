# Deploy SSVM Runtime on Oasis Amber Network

## Requirements

- You need to have a entity with some stake.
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

- Follow [README.md](https://github.com/second-state/oasis-ssvm-runtime/blob/ssvm/README.md) to compile `oasis-ssvm-runtime`
    - After compilation, you'll get the following binaries:
        - `oasis-core/go/oasis-node/oasis-node`
        - `oasis-ssvm-runtime/target/default/debug/gateway`
        - `oasis-ssvm-runtime/target/default/debug/oasis-ssvm-runtime`


## Register Runtime

- Choose a runtime ID you'd like to use. Make sure your runtime ID follows [Runtime ID Spec](https://github.com/oasisprotocol/oasis-core/blob/master/docs/runtime/identifiers.md).
- You can use `--runtime.genesis.state` option to initilize your runtime state.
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