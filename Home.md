# Buy-incy smart contract bridge
Official buy-incy smart contract bridge for INCY—Cardano native token.  
For more information about INCY: https://github.com/incremental-series/cardano-incy

# What is a buy-incy smart contract bridge?
This is a locally hostable website providing a connection to the on-chain buy-incy contract.

All the transactions can be done manually without any of this code, as long as the on-chain contract transfer and datum information are satisfied correctly. This code merely provides an example of how to do that and also the original on-chain contract source code.

# How does it work?
This website allows you to both monitor and interact with the on-chain contract. You can also build a transaction without signing or sending it to the blockchain network for more advanced transaction building.

For automated on-chain contract information retrieval, Blockfrost.io configuration is required. __Alternatively__, contract information can be manually passed to the contract in the UI—apart from the contract address—in which case only wallet integration from the browser is required.

1. For the basic use of the contract, a browser with a Cardano wallet is required.
   - This is the bare minimum for calculating the contract address from the included source code, depending on whether the wallet is connected to testnet or mainnet.
     - If wanting to use testnet, then preview testnet is recommended; preproduction testnet has had some service problems before regarding some Cardano wallets.
1. For a quick and painless user experience, __Blockforst.io__ project ID configuration is _recommended_.
   - This allows for the automated data retrieval services to be used regarding the latest state of the contract on-chain. With this, the use of the bridge becomes as simple as:
     1. Selecting wallet to be used from the topbar.
     1. Retrieving the latest contract information automatically, or with a press of a button.
     1. Previewing the latest state of the contract, including the current price point and final purchase price for any number of tokens.
     1. And buying those tokens with another press of a button.
        - OR building, signing, and submitting the transaction in separate stages for more advanced use cases.

For any questions, simply try to use the code and check the browser log for more information. No support is officially provided for this code, other than potential future updates.

## What is included or required?
This source code comes with an example VS Code configuration to install and launch a development local server; the user can host this website with whatever means they desire; VS Code is not required.

The easiest and fastest way to use the code is to _provide contract information manually_ or by using the Blockfrost.io integration.

## Why is it so difficult to use?
This is simply a very early example of how to interact with the contract. There may be some future development that makes everything easier, but for now, this should be sufficient for anyone really needing to use the contract on-chain.

# Current contract configuration
The on-chain contract has an internal counter for the number of tokens sold, determining the price of each token bought. The current configuration of the contract has a price group size of 100, meaning that 100 tokens are sold at the same price before the unit price increments by 1 Lovelace.
- Price group size: **100** INCY
- Price increment step: **1 Lovelace**  
- Contract token supply: **100 million** INCY.  
- Sum of all purchases: **50 million ADA** for **100 million INCY**.  
- Final Group Price: **1 ADA** per INCY; for the last 100 INCY sold.

# Token Details
Policy ID: **0000001c1f5134859ee40556e75834b9929d1b393ab94858a3d27ae0**  
Asset Name: **494e4359**  
Total Supply: **100,000,000 INCY**  

<img src="https://github.com/user-attachments/assets/da4145f3-e7a2-4f16-9345-fcbed1f0b38f" width="256"/>  <img src="https://github.com/user-attachments/assets/1b2f426f-c97e-4ba6-b746-87d00f6fb003" width="256"/>

For more information about INCY: https://github.com/incremental-series/cardano-incy