Dear Community,

*Updated on May, 25th 2021

Now the OasisEth's 4th Epoch is about to start, but it is decided that the new Node Operator application will be paused for this 4th Epoch and will be resumed before the 5th Epoch.

***


*All nodes need to take 1 min to fill out the [OasisEth Node Info Collection Form](https://forms.gle/RriWbkTbKy2kAgyp9) if you have not filled it before. 

If you want to get whitelisted to run a node on OasisEth and win OETH, you can always join to get the next epoch's OETH token reward and future reward, please follow the steps:

1. Submit a pull request to our [Oasis-SSVM-Paratime-Entities repository](https://github.com/second-state/oasis-ssvm-paratime-entities) 10 days before each epoch (30 days) starts. And the submission will be closed 5 days before the next epoch starts. If you had submitted a pull request before and got removed, please create another pull request.
2. Once your pull request got merged, your entity ID will be whitelisted when the submission closed. Then, node operators must deploy their paratime node as soon as possible by following the deployment instructions: [Deploy OasisEth Paratime on Oasis Mainnet](https://github.com/second-state/oasis-ssvm-runtime/wiki/Deploy-OasisEth-Paratime-on-Oasis-Mainnet).
3. We will take a snapshot at 13:00pm UTC+8 on the first day of each epoch. If your paratime node is not online and running when the snapshot is taken, your entity ID will be removed from the whitelist, and you have to wait for the next epoch to join.

#### Detailed timeline of the second epoch:
OasisEth's Genesis is `2021/03/05 13:00:00 UTC+8`. Therefore, the second epoch is from `2021/04/04 13:00:00 UTC+8` to `2021/05/04 13:00:00 UTC+8`.

- The second epoch registration starts at `2021/03/25 13:00:00 UTC+8`. You submit PR to wait to get whitelisted on 30th.
- The second epoch registration closes at `2021/03/30 13:00:00 UTC+8`. Your PR is merged and whitelisted at the point. You have a few days to deploy following the guide.
- The first snapshot of second epoch will be `2021/04/04 13:00:00 UTC+8` (The snapshot is taken: [2021/04/04 13:00 UTC+8](https://github.com/second-state/oasis-eth-snapshot/tree/master/2021-04-04-05-00-01)). If your steps are correct, you node should be registered and displayed here http://status.oasiseth.org/ 

Detailed timeline of the third epoch:
OasisEth's Genesis is 2021/03/05 13:00:00 UTC+8. The second epoch is from 2021/04/04 13:00:00 UTC+8 to 2021/05/04 13:00:00 UTC+8. And the third epoch is from 2021/05/04 13:00:00 UTC+8 to 2021/06/03 13:00:00 UTC+8.

The third epoch registration starts at 2021/04/27 13:00:00 UTC+8. You submit PR to wait to get whitelisted on 29th. The third epoch registration closes at 2021/04/29 13:00:00 UTC+8. Your PR is merged and whitelisted at the point. You have a few days to deploy following the guide.

The first snapshot of forth epoch will be 2021/05/04 13:00:00 UTC+8. If your steps are correct, you node should be registered and displayed here http://status.oasiseth.org/

Detailed timeline of the Forth epoch:
OasisEth's Genesis is 2021/03/05 13:00:00 UTC+8. The second epoch is from 2021/04/04 13:00:00 UTC+8 to 2021/05/04 13:00:00 UTC+8. The third epoch is from 2021/05/04 13:00:00 UTC+8 to 2021/06/03 13:00:00 UTC+8.The forth epoch is from 2021/06/03 13:00:00 UTC+8 to 2021/07/03 13:00:00 UTC+8.

The Forth epoch registration is paused as mentioned above.

### FAQ

Q1. If my entity id is whitelisted in the previous round, do I need to submit a new pull request again?

A1. Nope, your entity id will be kept unless your paratime node is not online when the next snapshot takes. Please keep your node alive at the snapshot period.

Q2. I've submitted a pull request and got merged. However, my entity id is removed from the whitelist, because of some issues (e.g. not registered before the snapshot). Should I need to submit a new pull request again? 

A2. Yes. You have to submit a new pull request again. Because we have no idea which entity id is ready for joining the network.