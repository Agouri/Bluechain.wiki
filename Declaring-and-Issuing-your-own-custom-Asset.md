If you're writing BYTOM Equity Smart Contracts, chances are you're going to be issuing some custom Asset of your own, to represent a digitized concept or real-world asset. The [bytom git wiki](https://github.com/Bytom/bytom/wiki/Advanced-Transaction) has a very good description for it, but I'll be focusing on the process, which is:

1. Declare & Define a new, custom Asset in the Assets menu. Fill in its description and symbol fields as needed, in the provided JSON formatter.
1. Set up an Advanced Transaction to issue your assets to your wallet. Go to Dashboard->Transactions->+New and select "Advanced". The transaction needs three (3) Actions, which you will add:
    1. An `Issue` Action, to set up how many assets you want to enter circulation.
    1. A `Control with address` Action, to lock the amount you just issued to your public address & account. To find the address you need to input here, go to Dashboard->Accounts->[Your alias]->View details and grab the value starting with "t..." under `Addresses`.
    **NOTE:** All Testnet addresses start with "t". Additionally, the amount you are trying to control needs to match the amount issued in the above `Issue` Action, otherwise you might end up with headless, locked assets.
    1. A `Spend by Account` Action, to pay the BTM cost (you'll see people referring to it as BTM_GAS cost or GAS cost, also) for the assets you just issued. The higher the amount of assets you issue, the higher the cost.
    
    _**Some notes on `Spend by Account`:**_

    **Firstly**, you'll need BTM to use as GAS. There's a faucet site that gives you free Testnet BTM, as much as you need, [:potable_water: located here :potable_water:](http://btmdemo.ppkpub.org/joy/faucet.php).

    **Secondly**, the `bytomd` environment cannot, as of now, calculate the BTM_GAS cost of issuing your number of assets before submitting the transaction, therefore you need to pre-emptively _guess_ and send more BTM than needed.
    So far I've tried (feel free to experiment yourself):
    > Tried issuing 5000 tokens of type `myAsset`, with 0.5 BTM as gas: `failed to issue`
    >
    > Tried issuing 5000 tokens of type `myAsset`, with 10 BTM as gas: `succeeded`
    >
    > Tried issuing 10,000 tokens of type `myAsset`, with 2 BTM as gas: `succeeded`
1. Wait for transaction confirmation, and use your assets when they get locked to your account. **If the transaction remains unconfirmed, the BTM you provided as GAS was too low**. It took 15-20 minutes for me to receive my assets on (the much slower block generation rate of) the Testnet