After discussion and input from @oysheng (dev on the BYTOM project) [in this GitHub issue](https://github.com/Bytom/bytom/issues/1414):

The general process of unlocking an amount of Assets from your deployed Smart Contract is the following:
1. Compile the source code of the contract again, with `compile`, to get the contract's bytecode
2. Use the bytecode of the contract with `decode-program`, to get the contract's OPCODES and identify clause codes
3. Build a transaction with `build-transaction` that specifically references which clause of your contract you want to run, and fill it with the appropriate parameters
4. Sign the built transaction
5. Broadcast the transaction

**IMPORTANT NOTE:** `args` (parameters) are filled in REVERSE order since we're filling up a STACK structure on the VM - For example, to run a clause with 3 parameters, args[0], args[1], args[2] are `clause_param2`, `clause_param1`, `clause_param0` and `args[3]` is the actual clause selector, a numerical code provided by `decode-program`.
***

With that said, let's continue to the step-by-step guide.