Welcome to the asobicoin wiki!
# How to mint tokens

1. Verify the receiver address is in the check-summed format ([EIP-55](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-55.md)).
2. Verify the amount the receiver wants to receive.
3. Calculate the correct amount of tokens: `web3.utils.toWei(amount)`.
4. Launch [Remix](0xa1bf46b7ff6ca593a35c75f9fcaab4861a2a9ccd).
5. Compile the flattened smart contract.
6. Load the __contract__ at `0x49ceB57714000F18F3749Cf2D130E135F9c473A4`.
7. Load the __contract owner account__ at `0xa1bf46b7ff6ca593a35c75f9fcaab4861a2a9ccd` in MetaMask.
8. Connect to the Main Network in MetaMask.
9. Launch the transaction.
10. Navigate to ethgasstation and look for a gas price that will guarantee finishing in around 300 seconds.
11. Enter the gas price.
12. Confirm the transaction in MetaMask
13. Send the etherscan.io link to the receiver.
14. Select a different account in MetaMask.
15. Select a different network in MetaMask.