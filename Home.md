Welcome to the asobicoin wiki!
# How to mint tokens

1. Load the __contract owner account__ at `0xa1bf46b7ff6ca593a35c75f9fcaab4861a2a9ccd` in MetaMask.
2. Connect to the __Main Network__ in MetaMask.
3. Verify the receiver address is in the __check-summed format__ ([EIP-55](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-55.md)).
4. Verify the __amount of ABX__ the receiver wants to receive.
5. Calculate the correct amount of tokens __in Wei__: `web3.utils.toWei(amount)`.
6. Launch [Remix](https://remix.ethereum.org/).
7. Compile the flattened smart contract.
8. Load the __contract__ at `0x49ceB57714000F18F3749Cf2D130E135F9c473A4`.
9. Transact mint with __\_to__ set to the receiver address, and __\_value__ to the Wei amount.
10. Navigate to ethgasstation and look for a gas price that will guarantee finishing in around 300 seconds.
11. Enter the gas price.
12. Confirm the transaction in MetaMask
13. Send the etherscan.io link to the receiver.
14. Select a different account in MetaMask.
15. Select a different network in MetaMask.