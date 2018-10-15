To use our custom Smart Contract, **we have to lock some asset amount with it** (usually referred to as `value`), then use some of its clauses to perform a procedure.

To lock an `Amount of AssetID` with our smart contract, we have to perform three steps:
1. Build a transaction, with 3 actions:
    1. A `spend_account` (spend from account) action to pay the GAS cost, in BTM
    1. A `spend_account` (spend from account) action to spend the Asset we intend to Lock with the contract
    1. A `control` action that specifies the recipient `Program` for our Assets (the Smart Contract)
1. Sign the transaction
1. Broadcast the transaction, to be processed by the BYTOM Network

Let's take it step by step: