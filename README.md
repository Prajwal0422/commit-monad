# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```
# Commit Monad — On-Chain Financial Accountability dApp

**Commit Monad** is a decentralized financial accountability application built on **Monad Testnet** that encourages individuals and groups to achieve personal goals through blockchain-based commitments and financial incentives.

Users can create commitments, stake MON tokens, invite or join other participants, track progress, and participate in a transparent reward-resolution process. Smart contract interactions manage commitment creation, participation, result verification, settlement, and reward claims.

**Live Application:** https://commit-monad.vercel.app/  
**GitHub Repository:** https://github.com/Prajwal0422/commit-monad

---

## 1. Project Overview

Traditional goal-tracking applications rely primarily on self-reported progress and reminders. Commit Monad introduces financial accountability by allowing users to commit cryptocurrency toward predefined goals.

Participants stake MON tokens when creating or joining a commitment. After the commitment deadline, an authorized verifier records participant outcomes through the smart contract. The contract then resolves the commitment and determines reward eligibility.

The application uses a React and TypeScript frontend connected to a deployed smart contract on Monad Testnet.

### Key Objectives

- Encourage consistent goal completion through financial incentives.
- Enable transparent and verifiable commitment management.
- Provide decentralized participation through blockchain transactions.
- Automate reward distribution according to recorded outcomes.
- Allow users to explore and track commitments through a wallet-connected interface.

---

## 2. Core Features

### A. Create Commitments

Users can create personalized commitments by specifying:

- Goal description.
- Individual MON stake amount.
- Commitment duration.
- Maximum number of participants.

The creation interface includes input validation, wallet balance checking, and a live commitment preview before transaction submission.

Supported duration options include 24 hours, 3 days, 7 days, and 30 days.

### B. Explore Commitments

Users can browse available commitments retrieved directly from the deployed CommitPool smart contract.

Features include:

- View active and existing commitments.
- Search by goal, category, and description.
- Filter commitments by status.
- View participant counts and commitment details.

### C. Join Commitments

Users can participate in existing commitments by connecting their wallet and staking the required MON amount.

The application checks commitment availability, participation status, deadlines, and participant limits before enabling the joining workflow.

### D. Personal Commitment Tracking

The My Commitments section provides a personalized view of commitments associated with the connected wallet.

Users can:

- View commitments they created or joined.
- Track active and completed commitments.
- Filter commitments by status.
- Review participation and outcome information.

### E. Result Verification

An authorized verifier is responsible for submitting participant outcomes.

The verification workflow allows the verifier to record each participant's result as successful or failed through an on-chain transaction.

Verifier authorization is checked against the deployed smart contract.

### F. Commitment Resolution

Once the required participant results have been submitted, the commitment can be resolved through the smart contract.

The application calculates the outcome based on participant results and the staked pool.

### G. Reward Claiming

Following resolution, eligible participants can claim their rewards.

The reward mechanism follows the contract's outcome rules:

- Successful participants share the pool contributed by unsuccessful participants, in addition to recovering their original stake.
- If there are no successful participants, participants can reclaim their original stakes.
- Already-claimed rewards cannot be claimed again.

---

## 3. Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite |
| Blockchain Network | Monad Testnet |
| Blockchain Interaction | Wagmi, Viem |
| Wallet Integration | RainbowKit, Injected Wallets |
| State and Data Management | TanStack Query |
| Smart Contract Interface | Solidity ABI, CommitPool |
| Deployment | Vercel |

---

## 4. System Architecture

The application follows a modular frontend architecture that separates user interfaces, blockchain interactions, application state, and contract configuration.

### Architecture Components

**Presentation Layer**
- React-based application interface.
- Commitment creation and exploration screens.
- Personal commitment dashboard.
- Verification, resolution, and reward interfaces.

**Wallet Integration Layer**
- Wallet connection through RainbowKit and Wagmi.
- Injected wallet support, including MetaMask.
- Wallet address and account balance access.

**Blockchain Interaction Layer**
- Viem for smart contract reads and writes.
- Wagmi hooks for wallet and transaction management.
- TanStack Query for asynchronous blockchain data retrieval and caching.

**Smart Contract Layer**
- CommitPool contract ABI and deployed address.
- Commitment creation and participation.
- Participant result submission.
- Commitment resolution.
- Reward claims.

### Application Workflow

1. User connects a Web3 wallet.
2. User creates a commitment or explores existing commitments.
3. Participants join by staking MON.
4. Commitment information is retrieved from the blockchain.
5. The authorized verifier submits participant outcomes.
6. The commitment is resolved through the smart contract.
7. Eligible participants claim their rewards.

---

## 5. Smart Contract Integration

The frontend interacts with the deployed CommitPool contract on Monad Testnet.

**Network:** Monad Testnet  
**Chain ID:** 10143  
**Native Currency:** MON

**Contract Address:**

`0x4A2D4eb789FE86029C58F2fc604B1957C6D12b09`

**RPC Endpoint:**

https://testnet-rpc.monad.xyz

**Block Explorer:**

https://testnet.monadvision.com

### Main Contract Operations

| Function | Purpose |
|---|---|
| `createChallenge` | Creates a new commitment |
| `joinChallenge` | Allows participants to join |
| `getChallenge` | Retrieves commitment details |
| `getParticipant` | Retrieves participant information |
| `submitResult` | Records participant outcomes |
| `resolveChallenge` | Resolves a commitment |
| `claimReward` | Allows eligible reward claims |

The frontend monitors transaction states, including wallet confirmation, pending transactions, successful receipts, and transaction errors.

---

## 6. Project Structure

```text
commit-monad/
│
├── public/
│
├── src/
│   ├── components/
│   │   ├── Navbar
│   │   ├── Button
│   │   ├── Card
│   │   ├── Badge
│   │   ├── FormField
│   │   ├── CommitmentCard
│   │   └── TransactionState
│   │
│   ├── views/
│   │   ├── Landing
│   │   ├── CreateCommitment
│   │   ├── ExploreCommitments
│   │   ├── MyCommitments
│   │   ├── CommitmentDetails
│   │   ├── SubmitResult
│   │   ├── Resolution
│   │   └── ClaimReward
│   │
│   ├── hooks/
│   │   └── useCommitPool
│   │
│   ├── contracts/
│   │   └── CommitPool
│   │
│   ├── config/
│   │   └── wagmi
│   │
│   ├── utils/
│   │   ├── challenge
│   │   ├── contract
│   │   └── sessionActivity
│   │
│   ├── types/
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── snapshots.md
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## 7. Installation and Setup

### Prerequisites

- Node.js
- npm
- MetaMask or another injected Web3 wallet
- MON test tokens for Monad Testnet transactions

### Clone the Repository

```bash
git clone https://github.com/Prajwal0422/commit-monad.git

cd commit-monad
```

### Install Dependencies

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

### Build for Production

```bash
npm run build
```

### Run Linting

```bash
npm run lint
```

Open the local development URL displayed by Vite.

---

## 8. Transaction Lifecycle and Data Handling

Commit Monad uses a structured transaction lifecycle:

1. Wallet confirmation.
2. Transaction submission.
3. Blockchain confirmation.
4. Transaction receipt verification.
5. Application data refresh.

The application uses transaction receipts to determine successful on-chain execution and refreshes cached contract reads after confirmation.

Commitment and participant information is retrieved from the deployed contract rather than relying on a separate off-chain database.

---

## 9. Future Improvements

Potential enhancements include:

- Decentralized evidence storage for commitment completion.
- More flexible verification and dispute-resolution mechanisms.
- Additional wallet compatibility.
- Enhanced analytics and user performance dashboards.
- Improved activity history and commitment notifications.
- Expanded automated testing and security reviews.

---

## 10. Project Information

**Project Name:** Commit Monad  
**Category:** Decentralized Application / Web3  
**Blockchain:** Monad Testnet  
**Development Stack:** React, TypeScript, Wagmi, Viem, RainbowKit

**Live Demo:** https://commit-monad.vercel.app/  
**Source Code:** https://github.com/Prajwal0422/commit-monad

**Development Focus:** Blockchain integration, smart contract interaction, wallet connectivity, decentralized financial accountability, and transaction lifecycle management.

---

## Disclaimer

This project is deployed on Monad Testnet and is intended for experimentation and demonstration. Testnet tokens do not represent real monetary value. The application and smart contract have not been presented as independently audited or production-ready.
