# Timelock dApp for Parental Allowance
This project consists of three smart contracts in total. Two smart contracts are located in the "contracts" folder and are deployed locally. One smart contract is located in the "Chainlink contract" folder and is deployed using Chainlink Automation.

Procedures to Deploy the Chainlink Contract on the Ethereum Sepolia Testnet

Open Remix and paste the Chainlink smart contract into the editor. Select Injected Provider – MetaMask as the environment and connect to a MetaMask wallet configured for the Sepolia ETH testnet. Deploy the contract and confirm the transaction fee.

After deployment, go to https://automation.chain.link/
 and register a new Upkeep. Choose time-based upkeep and enter the deployed contract address along with the contract ABI. Select the "request" function to be executed by Chainlink Upkeep. Configure the upkeep to run every 1 minute using a CRON expression, assign a name to the upkeep, and fund it with LINK tokens. Complete the upkeep registration.

Procedures to Deploy the Other Two Smart Contracts on Ganache and Run the dApp

There is no need to run "truffle compile" or "truffle test" as these steps have already been completed. In the command line, navigate to the "TimelockDApp Final Submission" directory and run "truffle migrate".

Copy the deployed contract addresses into the relevant JavaScript files in the js folder, as well as into the login.html and register.html files. Next, navigate to the "src" folder and start the Node.js server by running "node myserver14.js".

Open a browser and go to http://127.0.0.1:5000
 to access the dApp. When testing the application, ensure that multiple wallets from Ganache are connected.

Important Note

To properly view and interact with the web application, the Node.js server must be running. Do not open the HTML or CSS files directly, as the application depends on the server configuration defined in myserver14.js.
