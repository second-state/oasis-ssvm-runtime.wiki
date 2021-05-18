## **Action Required** to restart and re-register your paratime node with a new command before `2021/03/19 13:00:00 UTC+8`.
## The form is closed. Thanks for your submissions and contributions.


### 1. What are the storage-related issues?

The current oasis-core 20.12.X has a bug in the paratime storage node synchronization process. Which is that storage nodes can register before they are fully synced up. So when we add other paratime node operator's entity IDs into the whitelist., those storage nodes will get elected in the committee before they are synced, and will cause failures.

In the previous announcement, we asked paratime node operators to remove the `storage role` only and restart the oasis-node. However, when we do several experiments and discuss the situation with the Oasis team. We found that **it's not possible to remove the storage role once registered.**

So we have to update the announcement again to ask every paratime node operator to restart your node with brand new instructions. 


To make sure the storage is not affected, we are going to remove all the whitelist temporarily. And OasisEth paratime node operators will have 8 days from now (`2021/03/11 13:00:00 UTC+8` ~ `2021/03/19 13:00:00 UTC+8`) to update their registration with the new paratime node ID and change the running command. (The detailed instructions are described in the following section). After you have finished the registration, modified the command, and restarted your new node, please fill [this form (https://forms.gle/nELzzMmEsiHiJtGP9)](https://forms.gle/nELzzMmEsiHiJtGP9) to notify us to add your entity ID back to the whitelist. We've taken a snapshot of the current whitelist: [2021/03/10 snapshot](https://github.com/second-state/oasis-eth-snapshot/blob/master/2021-03-10-05-00-01/runtime_list.2021-03-10-05-00-01.json#L1). And we are going to take a snapshot of your staked amount of ROSE every day. So your reward will be unaffected as long as you update your command and contact us once done by `2021/03/19 13:00:00 UTC+8` to the latest. However, please note that if you have not updated your paratime node and let us know by `2021/03/19 13:00:00 UTC+8`, you will not be able to receive the OETH reward for this epoch.

### 2. How to fix it?

- 1. Stop your current paratime node
- 2. Remove your previous node identity files.
  ```bash
  cd $DATA_DIR
  rm *.pem
  ```
- 3. Use `oasis-node identity init --datadir $DATA_DIR` to generate new key pairs
- 4. The new paratime node ID will be `$DATA_DIR/identity_pub.pem`
- 5. Sign the update registration with your Oasis validator node ID and your new paratime node ID: (This step will use your private key to sign, so it should be run on the machine which has your `entity.pem`)
  ```bash
  export NONCE=<YOUR_NONCE>
  export ENTITY_DIR=/home/user/mainnet/entity/
  export GENESIS_JSON=/home/user/mainnet/genesis.json
  export OUTPUT_TX=/home/user/update_entity.tx
  export NODE_IDS=<VALIDATOR_NODE_ID>,<NEW_PARATIME_NODE_ID>,<OTHER_NODE_ID_1>,...,<OTHER_NODE_ID_N>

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
    --transaction.nonce $NONCE
  ```
- 6. Submit the new registration transaction to the Oasis network:
  ```bash
  oasis-node consensus submit_tx \
      --transaction.file /path/to/your/tx/file/in/previous/step \
      --address unix:/home/user/mainnet/node/internal.sock
  ```
- 7. Before your start the new paratime node, you should also remove `./node/tendermint/{oasis_priv_validator.json,config}` to avoid re-syncing the full oasis network states again.
- 8. Start the paratime node **WITHOUT `--worker.storage.enabled` and `--worker.storage.backend badger`** like the previous announcement do:

  ```bash
  # The following commands should be executed in /home/user/mainnet folder
  cd /home/user/mainnet
  export RUNTIME_ID=<SSVM_RUNTIME_ID, see the current parameters section in this wiki>
  export EXTERNAL_IP=<YOUR_EXTERNAL_IP>
  export ENTITY_DIR=/home/user/mainnet/entity
  export DATA_DIR=/home/user/mainnet/node
  export GENESIS_JSON=/home/user/mainnet/genesis.json
  export RUNTIME_BINARY=/home/user/mainnet/oasis-ssvm-runtime
  export SEED_NODE_ADDRESS=<OASIS_SEED_NODE_ADDRESS>
  /home/user/mainnet/oasis-node \
    --datadir $DATA_DIR \
    --log.level warn \
    --log.format json \
    --log.file $DATA_DIR/node.log \
    --worker.registration.entity $ENTITY_DIR/entity.json \
    --genesis.file $GENESIS_JSON \
    --worker.compute.enabled \
    --worker.runtime.provisioner unconfined \
    --worker.executor.schedule_check_tx.enabled \
    --runtime.history.tag_indexer.backend bleve \
    --runtime.supported $RUNTIME_ID \
    --worker.runtime.paths $RUNTIME_ID=$RUNTIME_BINARY \
    --debug.dont_blame_oasis \
    --consensus.tendermint.p2p.seed $SEED_NODE_ADDRESS \
    --consensus.tendermint.core.listen_address tcp://0.0.0.0:26656 \
    --worker.client.addresses $EXTERNAL_IP:9100 \
    --worker.p2p.addresses $EXTERNAL_IP:9200
  ```
- 9. To check your new paratime ID is in your entity registration, you can use the following command to show the information:
  ```bash
  ./oasis-node registry entity list -v -a unix:./node/internal.sock | grep "<YOUR_ENTITY_ID>"
  # The output should be:
  {"v":1,"id":"<YOUR_ENTITY_ID>","nodes":["<YOUR_VALIDATOR_NODE_ID>","<YOUR_NEW_PARATIME_NODE_ID>"]}
  ```
- 10. After the new node starts, please fill [this form (https://forms.gle/nELzzMmEsiHiJtGP9)](https://forms.gle/nELzzMmEsiHiJtGP9), so we can add your entity ID back to the whitelist. However, the current design of paratime node registration will be finished when your entity ID is in the whitelist. In this moment, your new paratime node may receive one of the following error messages:

  ```bash
  {"caller":"worker.go:746","err":"registry: forbidden by policy","level":"error","module":"worker/registration","msg":"failed to register node",...}
  {"caller":"transactions.go:244","entity":"YOUR_ENTITY_ID","level":"error","mode":"deliver tx","module":"consensus/tendermint/abci","msg":"RegisterNode: node's entity not in a runtime's whitelist","runtime":"AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/wM=","ts":"2021-03-12T04:46:13.339426568Z"}
  ```
- 11. Since the adding whitelist cannot be done automatically for the security issue, we will update the whitelist based on the form manually. You can use [this spreadsheet](https://docs.google.com/spreadsheets/d/1c_CgSS-KR04KCDFGZzXQS-5kqUeQ9nSukZCoU55a84s/edit?usp=sharing) to check if your entity ID is added back to the whitelist or not. Once your entity ID is added back to the whitelist, your new node should finish the registration, then use `./oasis-node stake account info -a unix:./node/internal.sock --stake.account.address <YOUR_ACCOUNT_ADDRESS>` to check your new paratime node only has the ` Global: node-compute` property . The output should be:

  ```bash
  General Account:
    Balance: ROSE XXXXXXX
    Nonce:   XX
  Escrow Account:
    Active:
      Balance:      ROSE XXX
      Total Shares: XX
    Debonding:
      Balance:      ROSE 0.0
      Total Shares: 0
    Commission Schedule:
      Rates:
        (1) start: epoch 355
            rate:  13.0%
      Rate Bounds:
        (1) start:        epoch 0
            minimum rate: 0.0%
            maximum rate: 20.0%
    Stake Accumulator:
      Claims:
        - Name: registry.RegisterEntity
          Staking Thresholds:
            - Global: entity
        - Name: registry.RegisterNode.<OLD_NODE_ID>
          Staking Thresholds:
            - Global: node-compute
          Staking Thresholds:
            - Global: node-storage

  #--------------------------------------------------------------- Your new paratime node should have only the Global: node-compute property
        - Name: registry.RegisterNode.<NEW_NODE_ID>
          Staking Thresholds:
            - Global: node-compute
  #---------------------------------------------------------------

        - Name: registry.RegisterNode.<VALIDATOR_NODE_ID>
          Staking Thresholds:
            - Global: node-validator
  ```


We are sorry for the inconvenience. To maintain the network stability, we have to ask you to update the running command again. We appreciate all your help.



## There will be an issue if you only staked the minimum requirement ROSEs on your validator node after running this instructions

We found some people will need to increase the staked amount when running our latest instructions to resolve the storage related issue.

For those who only stake the MINIMUM REQUIREMENTS amount of running a paratime node (400 ROSEs staked), please check if your new paratime node receives an error message of the insufficient staked amount to register a new node.

Because the previous stake claim (200 ROSEs) is still locked for the previous paratime node (compute role + storage role), and the current Oasis Network debonding time is 14 days. Your 200 ROSEs will be unlocked after the debonding time. However, your new paratime node WILL NOT GET REGISTERED at this moment, because your current staked amount is not enough to register a new paratime node.

To fix this issue, you will need to add another 100 ROSEs to make your new paratime node register.