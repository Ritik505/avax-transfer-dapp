AVAX Transfer DApp (Fuji Testnet)

A simple React + Web3 decentralized application that allows users to connect their MetaMask wallet, transfer AVAX on the Avalanche Fuji Testnet, view balances, estimate gas fees, and track transaction history with a confirmation flow.

Features

MetaMask wallet connection

Automatic network switching to Avalanche Fuji Testnet

Send AVAX between addresses

Live balance fetching for sender and receiver

Gas fee estimation

Transaction confirmation modal

Transaction history with SnowTrace links

Account and network change detection

Tech Stack

React (Hooks-based)

Web3.js

MetaMask

Avalanche Fuji Testnet

CSS

Network Details

Network Name: Avalanche Fuji Testnet

Chain ID: 43113 (0xA869)

RPC URL: https://api.avax-test.network/ext/bc/C/rpc

Explorer: https://testnet.snowtrace.io

The app automatically prompts MetaMask to switch or add this network if required.

Installation and Setup

Clone the repository

git clone https://github.com/your-username/avax-transfer-dapp.git
cd avax-transfer-dapp


Install dependencies

npm install


Start the development server

npm start


Open your browser at

http://localhost:3000

Prerequisites

MetaMask browser extension installed

An account funded with Fuji test AVAX
Faucet: https://faucet.avax.network/

How It Works

Connect Wallet
Click “Connect Wallet” and approve the MetaMask connection. The app verifies that the wallet is connected to the Fuji Testnet.

Enter Transaction Details
Provide the sender address, receiver address, and AVAX amount.

Review and Confirm
Review the estimated gas fee and confirm the transaction in the modal.

Send Transaction
The transaction is sent using Web3. Status updates are shown in real time and balances refresh automatically.

Track Transaction History
Completed transactions appear in the history section with links to SnowTrace.