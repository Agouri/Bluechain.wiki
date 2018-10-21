After discussion and input from @oysheng (dev on the BYTOM project) [in this GitHub issue](https://github.com/Bytom/bytom/issues/1414):

The general process of unlocking an amount of Assets from your deployed Smart Contract is the following:
1. Compile the source code of the contract again, with `compile`, to get the contract's bytecode
2. Use the bytecode of the contract with `decode-program`, to get the contract's INSTRUCTIONS and identify clause codes
3. Build a transaction with `build-transaction` that specifically references which clause of your contract you want to run, and fill it with the appropriate parameters
4. Sign the built transaction
5. Broadcast the transaction

**IMPORTANT NOTE:** `args` (parameters) are filled in REVERSE order since we're filling up a STACK structure on the VM - For example, to run a clause with 3 parameters, args[0], args[1], args[2] are `clause_param2`, `clause_param1`, `clause_param0` and `args[3]` is the actual clause selector, a numerical code provided by `decode-program`.
***

With that said, let's continue to the step-by-step guide.
We will be using the same `MySendContract` as we used and deployed in the previous parts of this Guide.

Let's write a compilation payload, `unlockContract_compile_payload.json`.  It's just a `compile` request of the same contract without arguments, just the source code::
```json
{
  "contract": "contract MySendContract(issuer: PublicKey, recipient: Program) locks someAsset { clause doSend(sig: Signature) { verify checkTxSig(issuer, sig) lock someAsset with recipient } clause cancel(sig1: Signature) { verify checkTxSig(issuer, sig1) unlock someAsset }}"
}
```
Send the payload with:

```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/compile -d @/path/to/unlockContract_compile_payload.json 
```

And we get the following reply from the API (By the way, I'm formatting the JSON replies so that they're properly indented and eye-friendly - the API will reply with unformatted, single-line, long JSONs, just throw those replies to a JSON formatter to get something more easily readable. Gedit has a JSON formatter plugin by default):

```json
{
   "status":"success",
   "data":{
      "name":"MySendContract",
      "source":"contract MySendContract(issuer: PublicKey, recipient: Program) locks someAsset { clause doSend(sig: Signature) { verify checkTxSig(issuer, sig) lock someAsset with recipient } clause cancel(sig1: Signature) { verify checkTxSig(issuer, sig1) unlock someAsset }}",
      "program":"7b64180000007b7cae7cac6900c3c251547ac1631d0000007b7cae7cac",
      "params":[
         {
            "name":"issuer",
            "type":"PublicKey"
         },
         {
            "name":"recipient",
            "type":"Program"
         }
      ],
      "value":"someAsset",
      "clause_info":[
         {
            "name":"doSend",
            "params":[
               {
                  "name":"sig",
                  "type":"Signature"
               }
            ],
            "values":[
               {
                  "name":"someAsset",
                  "program":"recipient"
               }
            ]
         },
         {
            "name":"cancel",
            "params":[
               {
                  "name":"sig1",
                  "type":"Signature"
               }
            ],
            "values":[
               {
                  "name":"someAsset"
               }
            ]
         }
      ],
      "opcodes":"ROT JUMPIF:$cancel $doSend ROT SWAP TXSIGHASH SWAP CHECKSIG VERIFY 0 AMOUNT ASSET 1 4 ROLL CHECKOUTPUT JUMP:$_end $cancel ROT SWAP TXSIGHASH SWAP CHECKSIG $_end",
      "error":""
   }
}
```
The important field here is `program`. Get that bytecode (in this example, `7b64180000007b7cae7cac6900c3c251547ac1631d0000007b7cae7cac` - Notice that it is different from when we compiled our contract with `args` in the previous part of this Guide).

We send that over in a `decode-program` request:

```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/decode-program -d '{"program":"7b64180000007b7cae7cac6900c3c251547ac1631d0000007b7cae7cac"}'
```

And we get the reply:
```
{"status":"success","data":{"instructions":"ROT \nJUMPIF 18000000\nROT \nSWAP \nTXSIGHASH \nSWAP \nCHECKSIG \nVERIFY \nFALSE \nAMOUNT \nASSET \n1 01\n4 04\nROLL \nCHECKOUTPUT \nJUMP 1d000000\nROT \nSWAP \nTXSIGHASH \nSWAP \nCHECKSIG \n"}}
```

Note the large Hex codes that represent our clause identifiers: `18000000`, `1d000000`. As we said, these Instruction codes are **REVERSED**, so `1800000` is the identifier for the 2nd clause (in our example, `cancel()` and `1d000000` is the identifier for the 1st clause (in our example, `doSend()`)
**However, the clause identifier for the 1st clause (which always exists if a contract is valid, is always `00000000`**. This is explained in the Issue I linked in the beginning of this page.


So, we are going to perform a `doSend()`, and use `00000000` as a clause identifier. For any other clause identifiers that you have in your contracts other than the first (for example, if we wanted to use `cancel()` in this example), use the instruction code hex provided by `decode-program` **as-is**.

So, let's build our unlock transaction payload, `unlockContract_build_tx.json`:

**NOTE**: Remember, the `output_id` provided in the `spend_account_unspent_output` action of this tx is found in your Contract deployment (Lock) transaction. You can easily find it through the BYTOM Dashboard - Find your contract deployment transaction, go to Details, and find the `control` action (usually at the very bottom) that has your deployment compilation bytecode in its `CONTROL PROGRAM` field, and the Custom Asset & Asset Amount you originally locked with it. The `ID` field of that action is your `output_id` here.

```json
{
  "base_transaction": null,
  "actions": [
    {
      "type": "spend_account_unspent_output",
      "output_id": "84204ef71658da17fadc9ee691f6ea4e65bef7969bbcc8cd7b410c3a89b838cb",
      "arguments": [
        {
          "type": "raw_tx_signature",
          "raw_data": {
            "xpub": "dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b",
            "derivation_path": [
              "010100000000000000",
              "0100000000000000"
            ]
          }
        },
        {
          "type": "data",
          "raw_data": {
            "value": "00000000"
          }
        }
      ]
    },
    {
      "type": "control_program",
      "asset_id": "c6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d7",
      "amount": 10000000000,
      "control_program": "001433f6ffaf977141b598fcc6bbe4a8f144fc438875"
    },
    {
      "type": "spend_account",
      "asset_id": "ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff",
      "amount": 20000000,
      "account_id": "0JA63BNUG0A02"
    }
  ],
  "ttl": 0,
  "time_range": 1521625823
}
```
Don't forget some BTM as GAS costs for the transaction, represented by the last `spend_account` action in our `actions` list.

The reply we get from the API when we send this over is:
```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/build-transaction -d @unlockContract_build_tx_payload.json 

{
   "status":"success",
   "data":{
      "raw_transaction":"0701dfd5c8d5050201a40101a1017ffa65d384e5d58c38d212836d1b4b285d46bcdf16a9e30adcf0f00a2518edcbc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780c8afa02502015916001433f6ffaf977141b598fcc6bbe4a8f144fc43887520d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f5741d7b64180000007b7cae7cac6900c3c251547ac1631d0000007b7cae7cac00c00100015f015d8ed18fa7d4388ad3fc0ee1ed8f41e54646c9db629127e99d16ad36ad96738403ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80aaea5501011600148b9db423fd28e3c10decc5a0dc12e9d188ec8d9b010002013dc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780c8afa0250116001433f6ffaf977141b598fcc6bbe4a8f144fc43887500013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80d0a54c01160014bab357f037b5ce33cb696297b3db792fe35f19e300",
      "signing_instructions":[
         {
            "position":0,
            "witness_components":[
               {
                  "type":"raw_tx_signature",
                  "quorum":1,
                  "keys":[
                     {
                        "xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b",
                        "derivation_path":[
                           "010100000000000000",
                           "0100000000000000"
                        ]
                     }
                  ],
                  "signatures":null
               },
               {
                  "type":"data",
                  "value":"00000000"
               }
            ]
         },
         {
            "position":1,
            "witness_components":[
               {
                  "type":"raw_tx_signature",
                  "quorum":1,
                  "keys":[
                     {
                        "xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b",
                        "derivation_path":[
                           "010100000000000000",
                           "3200000000000000"
                        ]
                     }
                  ],
                  "signatures":null
               },
               {
                  "type":"data",
                  "value":"e6b87cf028c8f4e75d3ed56ed99630a78701f1cd5e86dbe1b1f45537886947eb"
               }
            ]
         }
      ],
      "allow_additional_actions":false
   }
}
```

Now that the hard part is over, we just need to `sign` the transaction using the provided `signing_instructions` above, `broadcast` it, and that's it:
Write the `sign-transaction` payload, `unlockContract_sign_tx_payload.json`:

**NOTE:** Don't forget to change your pass, and the `raw_transaction` you received fro `build-transactin`'s reply. Also, for the `"signing_instructions":[...]` argument list, you can just copy-paste the whole thing as provided from `build-transaction`'s reply, previously. Make sure you don't forget any symbols, and close your `[]`s and `{}`s.

```json
{
   "password":"YOUR_PASS",
   "transaction":{
      "allow_additional_actions":false,
      "local":true,
      "raw_transaction":"0701dfd5c8d5050201a40101a1017ffa65d384e5d58c38d212836d1b4b285d46bcdf16a9e30adcf0f00a2518edcbc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780c8afa02502015916001433f6ffaf977141b598fcc6bbe4a8f144fc43887520d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f5741d7b64180000007b7cae7cac6900c3c251547ac1631d0000007b7cae7cac00c00100015f015d8ed18fa7d4388ad3fc0ee1ed8f41e54646c9db629127e99d16ad36ad96738403ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80aaea5501011600148b9db423fd28e3c10decc5a0dc12e9d188ec8d9b010002013dc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780c8afa0250116001433f6ffaf977141b598fcc6bbe4a8f144fc43887500013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80d0a54c01160014bab357f037b5ce33cb696297b3db792fe35f19e300",
      "signing_instructions":[
         {
            "position":0,
            "witness_components":[
               {
                  "type":"raw_tx_signature",
                  "quorum":1,
                  "keys":[
                     {
                        "xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b",
                        "derivation_path":[
                           "010100000000000000",
                           "0100000000000000"
                        ]
                     }
                  ],
                  "signatures":null
               },
               {
                  "type":"data",
                  "value":"00000000"
               }
            ]
         },
         {
            "position":1,
            "witness_components":[
               {
                  "type":"raw_tx_signature",
                  "quorum":1,
                  "keys":[
                     {
                        "xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b",
                        "derivation_path":[
                           "010100000000000000",
                           "3200000000000000"
                        ]
                     }
                  ],
                  "signatures":null
               },
               {
                  "type":"data",
                  "value":"e6b87cf028c8f4e75d3ed56ed99630a78701f1cd5e86dbe1b1f45537886947eb"
               }
            ]
         }
      ]
   }
}
```
The reply you'll get is the signed raw transaction ID, like so:

```json
{
   "status":"success",
   "data":{
      "transaction":{
         "raw_transaction":"0701dfd5c8d5050201a40101a1017ffa65d384e5d58c38d212836d1b4b285d46bcdf16a9e30adcf0f00a2518edcbc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780c8afa02502015916001433f6ffaf977141b598fcc6bbe4a8f144fc43887520d14c492bd6859f727eb64568e0980317f8c57092ef1b23297bb03c764039b7f5741d7b64180000007b7cae7cac6900c3c251547ac1631d0000007b7cae7cac00c04702409a6a420974dc28de4ef36b9513fc3962d88a1015d94e940070c39b8ed2e55256d567136dddc4f67ccbcf9732df2666c3e6138aa4bb23b9e1a4fd19db64a39a060400000000015f015d8ed18fa7d4388ad3fc0ee1ed8f41e54646c9db629127e99d16ad36ad96738403ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80aaea5501011600148b9db423fd28e3c10decc5a0dc12e9d188ec8d9b6302405e7a60544d9906772ed502de527dee154ea25b3fa16453f74d3e6c690190c367de0dd6e2d6ca482379ca399a0154e4151b7a08e2320338817727bd20fde7580020e6b87cf028c8f4e75d3ed56ed99630a78701f1cd5e86dbe1b1f45537886947eb02013dc6538ede04deda1074c790446d67799d7569f82d11f3ae2eabc3fed14cf243d780c8afa0250116001433f6ffaf977141b598fcc6bbe4a8f144fc43887500013cffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff80d0a54c01160014bab357f037b5ce33cb696297b3db792fe35f19e300",
         "signing_instructions":[
            {
               "position":0,
               "witness_components":[
                  {
                     "type":"raw_tx_signature",
                     "quorum":1,
                     "keys":[
                        {
                           "xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b",
                           "derivation_path":[
                              "010100000000000000",
                              "0100000000000000"
                           ]
                        }
                     ],
                     "signatures":[
                        "9a6a420974dc28de4ef36b9513fc3962d88a1015d94e940070c39b8ed2e55256d567136dddc4f67ccbcf9732df2666c3e6138aa4bb23b9e1a4fd19db64a39a06"
                     ]
                  },
                  {
                     "type":"data",
                     "value":"00000000"
                  }
               ]
            },
            {
               "position":1,
               "witness_components":[
                  {
                     "type":"raw_tx_signature",
                     "quorum":1,
                     "keys":[
                        {
                           "xpub":"dc60eb1721fc57deed62f2b28af53e9fb43a7af4337612cddf458ecb2816ad167051ed7742c2533cd6a6ec7d550100c0414e4caed25ff3898114a7bb8f45b23b",
                           "derivation_path":[
                              "010100000000000000",
                              "3200000000000000"
                           ]
                        }
                     ],
                     "signatures":[
                        "5e7a60544d9906772ed502de527dee154ea25b3fa16453f74d3e6c690190c367de0dd6e2d6ca482379ca399a0154e4151b7a08e2320338817727bd20fde75800"
                     ]
                  },
                  {
                     "type":"data",
                     "value":"e6b87cf028c8f4e75d3ed56ed99630a78701f1cd5e86dbe1b1f45537886947eb"
                  }
               ]
            }
         ],
         "allow_additional_actions":false
      },
      "sign_complete":true
   }
}
```

Keep that huge `raw_transaction` hash from the above reply. Now just broadcast it to the network, so it can be mined, and that's it!
```bash
dimitris@dimitris-ThinkPad-T580:~$ curl -X POST http://localhost:9888/submit-transaction -d '{"raw_transaction":"YOUR_HUGE_RAW_TX_HERE"}'

{"status":"success","data":{"tx_id":"4b53dd2434e49e807c875d8b709dc6b95770a36c2dd92b93c54975c969767ef8"}}
```

You should see your transaction in BYTOM Dashboard now, under "Transactions". Wait for it to be confirmed, and it should look like this:

![The resulting tx](https://i.imgur.com/awDUJQv.png)
