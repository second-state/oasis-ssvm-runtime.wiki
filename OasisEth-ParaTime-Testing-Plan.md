# OasisEth ParaTime Testing Plan

## Current Parameters
1. We will have two entities: EntityA (Initialer), EntityB (Follower)
2. Each entity will have only one ParaTime node.

## Workflow
1. Initialize:
	1. Specify new runtime id `RUNTIME_ID`
	2. EntityA registers `RUNTIME_ID` and set the group size to `1`
	3. EntityA starts a new ParaTime node `ParaTimeA`
	4. Wait for the `ParaTimeA` syncing up with the oasis network
	5. Wait for the `ParaTimeA` joining the ParaTime committee
	6. EntityA starts a client node for enabling an RPC endpoint server
	7. Use a cronjob to send the following transactions to the RPC endpoint server
		1. Transfer OETH from `AddressA` to `AddressB`
		2. Deploy an EVM version of ERC20 contract from `AddressA` and call the `transfer` function to send ERC20 to `AddressB`
		3. Deploy an EWasm version of ERC20 contract from `AddressA` and call the `transfer` function to send ERC20 to `AddressB`
2. Add new ParaTime nodes:
	1. EntityB starts a new ParaTime node `ParaTimeB`
	2. EntityA signs a transaction to add `EntityB` into the ParaTime allowlist.
	3. Wait for the `ParaTimeB` syncing up with the oasis network
	4. Wait for the `ParaTimeB` joining the ParaTime committee
	5. Continue to send the above testing transactions to the RPC endpoint server. If the `ParaTimeB` works with no issues. The testing transactions should not fail at any moment.
	6. Before we increase the committee group size, the new ParaTime nodes should join the committee with no issues at least 6 epoch times.