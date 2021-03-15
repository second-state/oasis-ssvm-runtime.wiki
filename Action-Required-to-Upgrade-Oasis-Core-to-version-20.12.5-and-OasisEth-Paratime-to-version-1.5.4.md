Dear OasisEth Paratime Node Operators,

Due to the Oasis Foundation released the 20.12.5 version of Oasis Core, the Second State Team also released the 1.5.4 to adopt the changes.

**ACTION REQUIRED**: The Oasis Core 20.12.5 and OasisEth Paratime 1.5.4 are available now, please upgrade at your earliest convenience. The Oasis network plans to do the first major network upgrade in April. Please make sure you finish the upgrade process before the major network upgrade happens. 

The upgrading process:

1. Stop your paratime node.
2. Download [Oasis Core 20.12.5](https://github.com/oasisprotocol/oasis-core/releases/tag/v20.12.5). After decompressing, copy the `oasis-node` to overwrite the old one.
3. Download [OasisEth Paratime 1.5.4](https://github.com/second-state/oasis-ssvm-runtime/releases/tag/v1.5.4). After decompressing, copy the `gateway` and `oasis-ssvm-runtime` to overwrite the old ones.
4. Start your paratime node.


Also, we provide a web page [http://status.oasiseth.org/](http://status.oasiseth.org/) to query the registered paratime nodes and current whitelist every minute. The data comes from the oasis-node registry runtime list -v | grep AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/wM= and oasis-node registry node list -v | grep AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA/wM= 


Best wishes,

The Second State Team