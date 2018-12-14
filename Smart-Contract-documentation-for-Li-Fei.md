# contract FixedLimitCollect && FixedLimitProfit
Submitted 11 Dec 2018, in [Commit #28](https://github.com/Bytom/equity/commit/4e795f95e1ee96d2d342fd139fea3c1f6815a5b2)

The **FixedLimitCollect** contract is a BYTOM Smart Contract intended to reward users that keep an **Amount of Asset** locked with the contract and don't instantly liquidate them in the market.

The contract expires after some time, returning the assets to the users. Additionally, users receive profit for having locked their assets, through a sister-contract, **FixedLimitProfit**. The Profit Asset may or may not be the same one locked initially by the savers.

The behaviour of the contracts **closely resembles the behaviour of [Time Deposits](https://en.wikipedia.org/wiki/Time_deposit) or [Financial Bonds](https://en.wikipedia.org/wiki/Bond_(finance))**.

Contents:
1. [Source code](#source-code)
   1. [FixedLimitCollect](#fixedlimitcollect)
   1. [FixedLimitProfit](#fixedlimitprofit)
1. [Compiling the contracts](#compiling-the-contracts)
1. [Clauses and parameters](#clauses-and-parameters)
1. [Example workflow](#example-workflow)

## Source code

### FixedLimitCollect:

```equity
import "./FixedLimitProfit"

contract FixedLimitCollect(assetDeposited: Asset,
                           totalAmountBill: Amount,
                           totalAmountCapital: Amount,
                           dueBlockHeight: Integer,
                           expireBlockHeight: Integer,
                           additionalBlockHeight: Integer,
                           banker: Program,
                           bankerKey: PublicKey) locks billAmount of billAsset {
  clause collect(amountDeposited: Amount, saver: Program) {
    verify below(dueBlockHeight)
    verify amountDeposited/100000000 > 0 && amountDeposited <= billAmount && totalAmountBill <= totalAmountCapital
    define sAmountDeposited: Integer = amountDeposited/100000000
    define sTotalAmountBill: Integer = totalAmountBill/100000000
    verify sAmountDeposited > 0 && sTotalAmountBill > 0
    define gain: Integer = totalAmountCapital*sAmountDeposited/sTotalAmountBill
    verify gain > 0
    if amountDeposited < billAmount {
      lock amountDeposited of assetDeposited with FixedLimitProfit(billAsset, totalAmountBill, totalAmountCapital, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
      lock amountDeposited of billAsset with saver
      lock billAmount-amountDeposited of billAsset with FixedLimitCollect(assetDeposited, totalAmountBill, totalAmountCapital, dueBlockHeight, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
    } else {
      lock amountDeposited of assetDeposited with FixedLimitProfit(billAsset, totalAmountBill, totalAmountCapital, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
      lock billAmount of billAsset with saver
    }
  }
  clause cancel(bankerSig: Signature) {
    verify above(dueBlockHeight)
    verify checkTxSig(bankerKey, bankerSig)
    unlock billAmount of billAsset
  }
}
```

### FixedLimitProfit:

```equity
contract FixedLimitProfit(assetBill: Asset,
                          totalAmountBill: Amount,
                          totalAmountCapital: Amount,
                          expireBlockHeight: Integer,
                          additionalBlockHeight: Integer,
                          banker: Program,
                          bankerKey: PublicKey) locks capitalAmount of capitalAsset {
  clause profit(amountBill: Amount, saver: Program) {
    verify above(expireBlockHeight)
    define sAmountBill: Integer = amountBill/100000000
    define sTotalAmountBill: Integer = totalAmountBill/100000000
    verify sAmountBill > 0 && sTotalAmountBill > 0 && amountBill < totalAmountBill
    define gain: Integer = totalAmountCapital*sAmountBill/sTotalAmountBill
    verify gain > 0
    if gain < capitalAmount {
      lock amountBill of assetBill with banker
      lock gain of capitalAsset with saver
      lock capitalAmount - gain of capitalAsset with FixedLimitProfit(assetBill, totalAmountBill, totalAmountCapital, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
    } else {
      lock amountBill of assetBill with banker
      lock capitalAmount of capitalAsset with saver
    }
  }
  clause cancel(bankerSig: Signature) {
    verify above(additionalBlockHeight)
    verify checkTxSig(bankerKey, bankerSig)
    unlock capitalAmount of capitalAsset
  }
}
```
### Compiling the contracts

To compile the above source code, you can either pass them to the [Equity compiler tool](https://github.com/Bytom/equity) or send them to a running [BYTOM node](https://github.com/Bytom/bytom) through the `compile` command.

The resulting binary code for compiling them should be as follows:
```
======= FixedLimitProfit =======
Binary:
587a64980000005479cd9f6959790400e1f5059653790400e1f505967800a07800a09a5c7956799f9a6955797b957c967600a069c3787c9f91616481000000005b795479515b79c1695178c2515d79c16952c3527994c251005d79895c79895b79895a79895979895879895779895679890274787e008901c07ec1696393000000005b795479515b79c16951c3c2515d79c16963a4000000557acd9f69577a577aae7cac
Hex length: 328

======= FixedLimitCollect =======
Binary:
597a64370200005479cda069c35b790400e1f5059600a05c797ba19a53795579a19a695a790400e1f5059653790400e1f505967800a07800a09a6955797b957c9600a069c35b797c9f9161645b010000005b79c2547951005e79895d79895c79895b7989597989587989537a894ca4587a64980000005479cd9f6959790400e1f5059653790400e1f505967800a07800a09a5c7956799f9a6955797b957c967600a069c3787c9f91616481000000005b795479515b79c1695178c2515d79c16952c3527994c251005d79895c79895b79895a79895979895879895779895679890274787e008901c07ec1696393000000005b795479515b79c16951c3c2515d79c16963a4000000557acd9f69577a577aae7cac890274787e008901c07ec169515b79c2515d79c16952c35c7994c251005d79895c79895b79895a79895979895879895779895679895579890274787e008901c07ec1696332020000005b79c2547951005e79895d79895c79895b7989597989587989537a894ca4587a64980000005479cd9f6959790400e1f5059653790400e1f505967800a07800a09a5c7956799f9a6955797b957c967600a069c3787c9f91616481000000005b795479515b79c1695178c2515d79c16952c3527994c251005d79895c79895b79895a79895979895879895779895679890274787e008901c07ec1696393000000005b795479515b79c16951c3c2515d79c16963a4000000557acd9f69577a577aae7cac890274787e008901c07ec16951c3c2515d79c1696343020000547acd9f69587a587aae7cac
Hex length: 1158
```

_Note the difference in length._ Longer binary codes directly represents longer instruction codes, therefore longer, more complex contracts.

### Clauses and parameters

***

**FixedLimitCollect - initial parameters**

**locks:** `billAmount` of `billAsset`: The amount and type of the Asset exchanged as a certificate for the time deposit of assets - The asset that you return back to the bank/institution which instantiated the contract to prove your participation, and claim your locked assets and profits.

| Parameter | Description |
| ------ | ------ |
| assetDeposited of type: **Asset** | The asset deposited and secured in the Smart Contract, to be locked and secured |
| totalAmountBill of type: **Amount** | The total amount of `billAsset` issued by the bank/institution as a certificate. Should be the same as `billAmount` initially, and become larger than `billAmount` as more and more `FixedLimitCollect` contracts are created, and is here to be used for `gain` calculations inside the contract.  |
| totalAmountCapital of type: **Amount** | The total capital of reward assets, to be distributed as `gain` after the time deposit expiration. **NOTE:** Although `billAsset`s are exchanged at a 1-to-1 ratio for collection assets (to be locked with the contract), the reward asset capital can (and should, if the contract wants to reward users!) be larger than `billAmount`, and rewards/gains are calculated as a percentage of certificate `billAsset`s given by the users (savers). |
| dueBlockHeight of type: **Integer** | The block height (time) **up until which** collection of saving assets are allowed to be deposited in the locking contract by savers. The relation to the other two block height parameters (`expireBlockHeight`,`additionalBlockHeight`) is as follows: ![timeline](https://i.imgur.com/GyAfZAi.png)  |
| expireBlockHeight of type: **Integer** | As described above, the block height after which users/savers can get their locked assets back, and claim their reward. |
| banker of type: **Program** | The reference of the bank/institution issuing the contract. |
| bankerKey of type: **PublicKey** | The banker's public key, to be checked against the entity signing a contract invocation (See the `cancel()` clause). |

**FixedLimitCollect.collect**

**Description:** Up until `dueBlockHeight`, users can send their Assets in the contract through this clause, until the limit is reached. The more you send, the bigger percentage of the final reward a saver can claim for himself.

| Parameter | Description |
| ------ | ------ |
| amountDeposited of type: **Amount** | The amount of Asset deposited by the user/saver to the contract. |
| saver of type: **Program** | The program reference of the saver of assets, to receive the billAsset certificates.  |

**FixedLimitCollect.cancel**

| Parameter | Description |
| ------ | ------ |
| bankerSig of type: **Signature** | The signature of the cancel clause invocation, to be checked against `bankerKey` in the initial parameters and verify that the invoker is indeed the initial deployer of the contract. |

**FixedLimitProfit - initial parameters**

**locks:** `capitalAmount` of `capitalAsset`: The amount and type of the Asset intended for rewarding savers for having participated in the time deposit contract - `FixedLimitCollect`. Funds and rewards are available to be transferred out after a certain block height.

| Parameter | Description |
| ------ | ------ |
| assetBill of type: **Asset** | The certificate/bill asset that the user returns to the contract to receive his funds and reward. |
| totalAmountBill of type: **Amount** | The total amount of `billAsset` issued by the bank/institution as a certificate.  |
| totalAmountCapital of type: **Amount** | The total capital of reward assets, to be distributed as `gain` after the contract expiration at `expireBlockHeight`. Should be the same as `capitalAmount` initially, and become larger than `capitalAmount` as more and more `FixedLimitProfit` contracts break away and are created. |
| expireBlockHeight of type: **Integer** | The block height after which savers are allowed to withdraw their initially locked assets, plus their reward. |
| additionalBlockHeight of type: **Integer** | A block height later than `expireBlockHeight`, after which the bank/institution can cancel the contract and receive all unclaimed assets and profits. This acts as a failsafe. |
| banker of type: **Program** | The reference of the bank/institution issuing the Profit contract, like in `FixedLimitCollect`. |
| bankerKey of type: **PublicKey** | The banker's public key, to be checked against the entity signing a contract invocation (Again, see the `cancel()` clause). |

**FixedLimitProfit.profit**

**Description:** After `expireBlockHeight`, savers can send back the `billAsset`s (acting as certificates), to claim back their initial assets and receive their reward for having used the time deposit contract.

| Parameter | Description |
| ------ | ------ |
| amountBill of type: **Amount** | The amount of `billAsset` deposited by the user/saver to the Profit contract. |
| saver of type: **Program** | The Program reference of the saver of assets, to receive his/her locked initial assets and rewards.  |

**FixedLimitProfit.cancel**

| Parameter | Description |
| ------ | ------ |
| bankerSig of type: **Signature** | The signature of the cancel clause invocation, to be checked against `bankerKey` in the initial parameters and verify that the invoker is indeed the initial deployer of the `FixedLimitProfit` contract. |

***

### Example workflow

The **Bank** decides to deploy `FixedLimitCollect` and `FixedLimitProfit`, to give an incentive to holders of a certain Asset (let's say `exampleToken`) not to instantly use it in the market, but keep it saved to receive a reward instead.
It sets a limit/total (`totalAmountBill`) of assets it wants to keep saved and give a reward for - in this case, `totalAmountBill == 1000`.
It also sets up a `FixedLimitProfit` contract with the separate reward capital - which could be another asset entirely (let's say `rewardAsset`). In this case, `totalAmountCapital == 2000`.

Let us review a simple case. Two users, Alice and Bob, decide to act as savers and deposit their `exampleTokens`s in the time-locking contracts. Alice has `500 exampleToken`, and Bob holds another `500 exampleToken`.

They deposit `500 exampleToken` each, and their gain is calculated at exactly 50% of the reward capital, so `1000 rewardAsset` each.
When they deposit to the `FixedLimitCollect` contract, they receive `500 billAsset` each, as a certificate of their deposit. At the same time, new `FixedLimitProfit` contracts are dynamically created, holding their initial assets, their `500 exampleToken`s.

After `expireBlockHeight`, Alice and Bob can return the certificate tokens, `billAsset` to the `FixedLimitProfit` contracts and:
1. Get their assets back from the relevant dynamically created `FixedLimitProfit` contracts.
2. Get their reward assets from the initially-created `FixedLimitProfit` contract.

![example workflow](https://i.imgur.com/j1Vwm1R.png)

