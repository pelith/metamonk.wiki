# The interface

Currently Metamonk supports two types of interfaces of proxy contracts, each of which contains a specific function signature and follows a convention:

1. Traditional: `execute(address, uint256, bytes)`
2. Gnosis-compatible: `executeTransaction(address, uint256, bytes)`

You can see this list in Metamonk when switching identities:

![screenshot](https://user-images.githubusercontent.com/5269414/49098596-2e4d9a80-f2aa-11e8-9bfc-bc205ffd9755.png)

The traditional interface is most suitable for designing new contracts.

The Gnosis-compatible interface works as a drop-in replacement of [Gnosis' multisig wallet](https://github.com/gnosis/MultiSigWallet). It mimics what Gnosis' web app has done for you in MetaMask.

# The specification of proxy contracts

The three arguments are **to, value, data**, respectively. The value is transferred from the contract to the destination `to`, and `data` is the data attached to this transaction. As a reference, [**this**](https://gist.github.com/andy0130tw/6385c080293d8de66ef697410629c7ba) is a minimal construction. **The current Metamonk implementation set value to zero when sending transactions to proxy contract, in case that the function is non-payable.** As a result, always check whether the contract balance is sufficient before performing stored operations in the proxy contract.

The above convention is hardcoded for now, but we are planning to make it fully-programmable to support as many proxy contracts as possible.
