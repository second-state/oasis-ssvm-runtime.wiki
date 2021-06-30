* Updated on June, 30th 2021

## Current Stage

Dear Community,

Now the OasisEth's 5th Epoch is about to start, the new Node Operator application is now open. Thank you for the waiting. We will add those Nodes that have already applied last month but haven't been added due to the previous Oasis Mainnet bug.

We have got the feedback from the community that before the registration and deployment time is not enough, so we will be open for applications, starting with the next epoch. i.e. the sixth epoch. It will be open every 3-month instead of 1 month like before.

## How to join

*All nodes need to take 1 min to fill out the [OasisEth Node Info Collection Form](https://forms.gle/RriWbkTbKy2kAgyp9) if you have not filled it before. Please only fill it out once.

If you want to get whitelisted to run a node on OasisEth and win OETH, you can always join to get the next epoch's OETH token reward and future reward, please follow the steps:

1. Submit a pull request to our [Oasis-SSVM-Paratime-Entities repository](https://github.com/second-state/oasis-ssvm-paratime-entities) 30 days before the epoch starts. And the submission will be closed 10 days before the next epoch starts. And the next round will be another 3 epochs later. If you had submitted a pull request before and got removed, please create another pull request.
2. Once your pull request got merged, your entity ID will be whitelisted when the submission closes. Then, node operators must deploy their paratime node as soon as possible by following the deployment instructions: [Deploy OasisEth Paratime on Oasis Mainnet](https://github.com/second-state/oasis-ssvm-runtime/wiki/Deploy-OasisEth-Paratime-on-Oasis-Mainnet).
3. We will take a snapshot at 13:00pm UTC+8 on the first day of each epoch. If your paratime node is not online and running when the snapshot is taken, your entity ID will be removed from the whitelist, and you have to wait for the next epoch to join.

### Detailed timeline of the current epoch:

**The Fifth epoch registration is paused as mentioned above.**

OasisEth's Genesis is 2021/03/05 13:00:00 UTC+8. Therefore, The fourth epoch is from `2021/06/03 13:00:00 UTC+8` to `2021/07/03 13:00:00 UTC+8`.

The Sixth epoch registration starts at ``2021/07/10 13:00:00 UTC+8``. (Paused for 4th Epoch) You submit PR to wait to get whitelisted on the 30th.
The Sixth epoch registration closes at `2021/07/30 13:00:00 UTC+8`. Your PR is merged and whitelisted at the point. You have a few days to deploy following the guide.

The first snapshot of the Sixth epoch will be `2021/08/01 13:00:00 UTC+8`. If your steps are correct, you node should be registered and displayed here http://status.oasiseth.org/


## OasisEth Epoch Period

OasisEth's Genesis is `2021/03/05 13:00:00 UTC+8`.

1. First Epoch: `2021/03/05 13:00:00 UTC+8` ~ `2021/04/04 13:00:00 UTC+8`
2. Second Epoch: `2021/04/04 13:00:00 UTC+8` ~ `2021/05/04 13:00:00 UTC+8`
3. Third Epoch: `2021/05/04 13:00:00 UTC+8` ~ `2021/06/03 13:00:00 UTC+8`
4. Fourth Epoch: `2021/06/03 13:00:00 UTC+8` ~ `2021/07/03 13:00:00 UTC+8`
5. Fifth Epoch: `2021/07/03 13:00:00 UTC+8` ~ `2021/08/02 13:00:00 UTC+8`
6. Sixth Epoch: `2021/08/02 13:00:00 UTC+8` ~ `2021/09/01 13:00:00 UTC+8`




## FAQ

Q1. If my entity id is whitelisted in the previous round, do I need to submit a new pull request again?

A1. Nope, your entity id will be kept unless your paratime node is not online when the next snapshot takes. Please keep your node alive at the snapshot period.

Q2. I've submitted a pull request and got merged. However, my entity id is removed from the whitelist, because of some issues (e.g. not registered before the snapshot). Should I need to submit a new pull request again? 

A2. Yes. You have to submit a new pull request again. Because we have no idea which entity id is ready for joining the network.