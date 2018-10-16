To use our custom Smart Contract, **we have to lock some asset amount with it** (usually referred to as `value`), then use some of its clauses to perform a procedure.

To lock an `Amount of AssetID` with our smart contract, we have to perform three steps:
1. Build a transaction, with 3 actions:
    1. A `spend_account` (spend from account) action to pay the GAS cost, in BTM
    1. A `spend_account` (spend from account) action to spend the Asset we intend to Lock with the contract
    1. A `control` action that specifies the recipient `Program` for our Assets (the Smart Contract)
2. Sign the transaction
3. Broadcast the transaction, to be processed by the BYTOM Network

Let's take it step by step:

1. Open up your text-editor of choice and create a JSON payload, to be sent along with `build-transaction`:

You'll need to replace `YOUR_ACCOUNT_ID_HERE` with your own. Make sure you have an Account that has some BTM for GAS costs, and holds the custom Asset you want to lock, and get the ID from the Bytom Dashboard -> Accounts.

Also, replace your `CUSTOM_ASSET_HASH_HERE` with the relevant Hash of your custom Asset (Bytom Dashboard -> Assets - > Asset ID)

Finally, replace `YOUR_PROGRAM_ID_HERE` with the Program address you received as a reply during the `compile` operation when you compiled your Smart Contract, in the previous part of this Guide ([Check it out here](https://github.com/Agouri/BlueChain/wiki/Writing,-Compiling-and-Deploying-your-first-BYTOM-Smart-Contract))

**SOME IMPORTANT NOTES:** 
* `20000000` BTM is actually `0.2` BTM, as decimals are represented with Integers in Smart Contracts, up to the 8th decimal. So to get the amount you want to use in your contract, multiply by `10^8`
* `"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff"` is the asset ID of BTM. The first action in our transaction is, therefore, paying `0.2 BTM` for GAS costs.
* The amount of your custom Asset in your 2nd and 3rd action (`spend_account` and `control) must be the same. In this case, they're both `500000000`, or `500000000 / 10^8 == 5 myAsset`.
* `time_range` refers to how many blocks you want the transaction to remain valid for, until it gets permanently denied and remains unconfirmed. The Wiki provides an arbitrarily large number for this, representing permanent validity.

When you've got all the above data, fill in the following JSON and save it as `build_tx_payload.json`
```json
{
  "base_transaction": null,
  "actions": [
    {
      "account_id": "YOUR_ACCOUNT_ID_HERE",
      "amount": 20000000,
      "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
      "type": "spend_account"
    },
    {
      "account_id": "YOUR_ACCOUNT_ID_HERE",
      "amount": 500000000,
      "asset_id": "YOUR_CUSTOM_ASSET_HASH_HERE",
      "type": "spend_account"
    },
    {
      "amount": 500000000,
      "asset_id": "YOUR_CUSTOM_ASSET_HASH_HERE",
      "control_program": "YOUR_CONTRACT_PROGRAM_ID_HERE",
      "type": "control_program"
    }
  ],
  "ttl": 0,
  "time_range": 1521625823
}
```
Now you can send it to the API, like so, and check out the API's reply:
```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/build-transaction -d @/path/to/build_tx_payload.json 
{"status":"success","data":{"raw_transaction":"0701dfd5c8d50502015f015da1f4a728e11414222deb4925eb681ab1e459562d7ea8c08dbfed758fd5154659ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffc0a796170101160014bf2583b11533c4a12c28a0edb46a5258536cb61301000160015ea1f4a728e11414222deb4925eb681ab1e459562d7ea8c08dbfed758fd5154659c6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780cab5ee010001160014417c02c7294fe98cff7f227e6a6e0e45e3146ca4010002013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffc0cdd10d01160014de016dc346d8b2cdd3e9fd1d8354be534356629700014fc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780cab5ee01012820d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f57403ae7cac00c000","signing_instructions":[{"position":0,"witness_components":[{"type":"raw_tx_signature","quorum":1,"keys":[{"xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b","derivation_path":["010100000000000000","2900000000000000"]}],"signatures":null},{"type":"data","value":"2e2c4b1a83387f2788160ea7c60ca4121c2588358c6d8e3792540feab4e32dc9"}]},{"position":1,"witness_components":[{"type":"raw_tx_signature","quorum":1,"keys":[{"xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b","derivation_path":["010100000000000000","0100000000000000"]}],"signatures":null},{"type":"data","value":"d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f5"}]}],"allow_additional_actions":false}}
```
The important return field here is `raw_transaction`. Save that huge Hash it returns, because now we need to **Sign** the transaction. We also need to get some stuff from the `signing_instructions` field, so what I recommend before building our `sign_tx_payload.json` is to format/indent the API's JSON reply so it's more easily readable. I use an online formatter, [located here](https://jsonformatter.curiousconcept.com/) - Go ahead and paste the entire reply there, and let's write `sign_tx_payload.json`:
```json
{
   "password":"YOUR_PASS_HERE",
   "transaction":{
      "allow_additional_actions":false,
      "local":true,
      "raw_transaction":"YOUR_HUGE_RAW_TX_HERE",
      "signing_instructions":[
         {
            "position":0,
            "witness_components":[
               {
                  "keys":[
                     {
                        "derivation_path":[
                           "POS_0_DERIVATION_PATHS0",
                           "POS_0_DERIVATION_PATHS1"
                        ],
                        "xpub":"YOUR_XPUB_HERE"
                     }
                  ],
                  "quorum":1,
                  "signatures":null,
                  "type":"raw_tx_signature"
               },
               {
                  "type":"data",
                  "value":"POS_0_VALUE_FROM_SIGNING_INSTRUCTIONS"
               }
            ]
         },
         {
            "position":1,
            "witness_components":[
               {
                  "keys":[
                     {
                        "derivation_path":[
                           "POS_1_DERIVATION_PATHS0",
                           "POS_1_DERIVATION_PATHS1"
                        ],
                        "xpub":"YOUR_XPUB_HERE"
                     }
                  ],
                  "quorum":1,
                  "signatures":null,
                  "type":"raw_tx_signature"
               },
               {
                  "type":"data",
                  "value":"POS_1_VALUE_FROM_SIGNING_INSTRUCTIONS"
               }
            ]
         }
      ]
   }
}
```
Start replacing the fields here with the ones in your online formatter. Fill in `YOUR_PASSWORD`, `YOUR_XPUB` and **take special care** to fill in `DERIVATION_PATHS` and `value`s from your signing instructions to this `sign` payload in the same order and relevant fields as they appear. For example, `position 0 value`,`position 0 derivation paths` and `position 0 xpub` should be the same in `signing_instructions` as in `sign_tx_payload.json`, so be careful when you're pasting from the one with the other. **Don't get confused because fields in signing_instructions are in different order than in sign_tx_payload.json, make sure everything is correct.**

When your `sign_tx_payload.json` is filled-out and ready, send it to the API:
```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/sign-transaction -d @/path/to/sign_transaction_payload.json 
{"status":"success","data":{"transaction":{"raw_transaction":"0701dfd5c8d50502015f015da1f4a728e11414222deb4925eb681ab1e459562d7ea8c08dbfed758fd5154659ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffc0a796170101160014bf2583b11533c4a12c28a0edb46a5258536cb613630240767d5c59ee301404709e00e75b1bbcd6717895c22af928eaf90434f050391cc5ffca1e090d6815cc117789d6da81f6169e21e3f8ccd6cf7c63297fb0f6b89e07202e2c4b1a83387f2788160ea7c60ca4121c2588358c6d8e3792540feab4e32dc90160015ea1f4a728e11414222deb4925eb681ab1e459562d7ea8c08dbfed758fd5154659c6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780cab5ee010001160014417c02c7294fe98cff7f227e6a6e0e45e3146ca4630240bde20f54c11a251030d93a31822ee0fe371e90c846a9ce5017772f21bc2a6c12c8aab05f70b573b70caedc1885a6f344306ec73d62e0124e52aa5bc5dfc18b0220d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f502013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffc0cdd10d01160014de016dc346d8b2cdd3e9fd1d8354be534356629700014fc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780cab5ee01012820d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f57403ae7cac00c000","signing_instructions":[{"position":0,"witness_components":[{"type":"raw_tx_signature","quorum":1,"keys":[{"xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b","derivation_path":["010100000000000000","2900000000000000"]}],"signatures":["767d5c59ee301404709e00e75b1bbcd6717895c22af928eaf90434f050391cc5ffca1e090d6815cc117789d6da81f6169e21e3f8ccd6cf7c63297fb0f6b89e07"]},{"type":"data","value":"2e2c4b1a83387f2788160ea7c60ca4121c2588358c6d8e3792540feab4e32dc9"}]},{"position":1,"witness_components":[{"type":"raw_tx_signature","quorum":1,"keys":[{"xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b","derivation_path":["010100000000000000","0100000000000000"]}],"signatures":["bde20f54c11a251030d93a31822ee0fe371e90c846a9ce5017772f21bc2a6c12c8aab05f70b573b70caedc1885a6f344306ec73d62e0124e52aa5bc5dfc18b02"]},{"type":"data","value":"d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f5"}]}],"allow_additional_actions":false},"sign_complete":true}}
```
Again, store the `raw_transaction` returned. We'll need this one to **broadcast the signed transaction** and let it be processed by the Network. To broadcast the transaction, just send this request (you don't need a json payload for this, it's pretty simple):
```bash
curl -X POST http://localhost:9888/submit-transaction -d '{"raw_transaction":"THE_HUGE_RETURNED_RAW_TRANSACTION_FROM_SIGN_TX_HERE"}'
```

***
That's it. If you've done everything correctly, go check your **Bytom Dashboard -> Transactions**. You'll se a new transaction, unconfirmed, of some of custom Assets leaving your account and going towards your Smart Contract. Wait a few minutes for it to get confirmed (if valid), and move on to the next section of this Guide to learn how to Unlock value.