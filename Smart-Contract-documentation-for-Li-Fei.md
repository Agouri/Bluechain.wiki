# contract FixedLimitCollect && FixedLimitProfit
Submitted 11 Dec 2018, in [Commit #28](https://github.com/Bytom/equity/commit/4e795f95e1ee96d2d342fd139fea3c1f6815a5b2)

The **FixedLimitCollect** contract is a BYTOM Smart Contract intended to reward users that keep an **Amount of Asset** locked with the contract and don't instantly liquidate them in the market.

The contract expires after some time, returning the assets to the users. Additionally, users receive profit for having locked their assets, through a sister-contract, **FixedLimitProfit**. The Profit Asset may or may not be the same one locked initially by the savers.

The behaviour of the contracts **closely resembles the behaviour of [Time Deposits](https://en.wikipedia.org/wiki/Time_deposit) or [Financial Bonds](https://en.wikipedia.org/wiki/Bond_(finance))**.

Contents:
1. [Source code](#source-code)
   1. [FixedLimitCollect](#fixedlimitcollect)
   1. [FixedLimitProfit](#fixedlimitprofit)
1. Compiling the contracts
1. Clauses and parameters
1. Workflow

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


| Plugin | README |
| ------ | ------ |
| Dropbox | [plugins/dropbox/README.md][PlDb] |
| Github | [plugins/github/README.md][PlGh] |
| Google Drive | [plugins/googledrive/README.md][PlGd] |
| OneDrive | [plugins/onedrive/README.md][PlOd] |
| Medium | [plugins/medium/README.md][PlMe] |
| Google Analytics | [plugins/googleanalytics/README.md][PlGa] |