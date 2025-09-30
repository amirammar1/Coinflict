# Coinflict

[![Sui](https://img.shields.io/badge/Built%20on-Sui-blue)](https://sui.io/)
[![Move](https://img.shields.io/badge/Smart%20Contracts-Move-orange)](https://move-language.github.io/move/)
[![Next.js](https://img.shields.io/badge/Frontend-Next.js-black)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-blue)](https://www.typescriptlang.org/)

A **decentralized rental deposit escrow system** built on the Sui blockchain, designed to revolutionize the rental deposit process by bringing transparency, fairness, and automation to property rentals.

*Developed for the SUIxBSA Hackathon*

## Overview

Coinflict addresses the common disputes and trust issues in rental deposit management by leveraging blockchain technology and decentralized governance. Our platform ensures that both tenants and landlords are protected through smart contracts and a jury-based dispute resolution system.

## Key Features

- **🔒 Secure Escrow System**: Smart contract-based deposit management on Sui blockchain
- **⚖️ Decentralized Dispute Resolution**: Community-driven jury system for fair dispute handling
- **📸 Evidence Management**: IPFS-powered evidence storage and verification
- **🏠 Multi-party Support**: Streamlined interface for tenants, landlords, and jurors
- **🌐 Cross-platform Access**: Responsive web application with wallet integration
- **📊 Transparent Governance**: On-chain voting and reputation system

## Architecture

### Smart Contracts (Move)
- **Escrow Management**: Handles deposit locking, release, and dispute mechanisms
- **Jury System**: Manages juror selection, voting, and reward distribution
- **Reputation Tracking**: Maintains participant credibility scores

### Frontend (Next.js + TypeScript)
- **Multi-role Dashboards**: Tailored interfaces for tenants, landlords, and jurors
- **Wallet Integration**: Seamless connection with Sui wallets
- **Evidence Gallery**: Image upload and verification system
- **Real-time Updates**: Live contract state monitoring

## 🔗 Live Deployment

**Sui Devnet Contract**: `0x98ce90fff1d1cad3c2f6f59b660c091806fe20d61a6f1c245035a8b57e3f5669`

[View on SuiScan](https://suiscan.xyz/devnet/object/0x98ce90fff1d1cad3c2f6f59b660c091806fe20d61a6f1c245035a8b57e3f5669/tx-blocks)

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- Sui CLI
- A Sui wallet (Sui Wallet, Ethos, etc.)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/coinflict.git
   cd coinflict
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   # Edit .env.local with your configuration
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Deploy smart contracts** (Optional)
   ```bash
   cd backendbsa
   sui move build
   sui client publish --gas-budget 100000000
   ```

## Tech Stack

- **Blockchain**: Sui Network
- **Smart Contracts**: Move Language
- **Frontend**: Next.js 15, React 19, TypeScript
- **Styling**: Tailwind CSS, Radix UI
- **Storage**: IPFS (via Walrus)
- **Wallet Integration**: Mysten Labs Wallet Kit

## User Flows

### For Tenants
1. Connect wallet and create rental agreement
2. Deposit funds into escrow contract
3. Upload property condition evidence
4. Request deposit return at lease end
5. Participate in dispute resolution if needed

### For Landlords
1. Create rental listing and terms
2. Review and accept tenant applications
3. Document property condition
4. Release or dispute deposit claims
5. Provide evidence for damage claims

### For Jurors
1. Stake tokens to become eligible juror
2. Review dispute cases and evidence
3. Cast votes on dispute outcomes
4. Earn rewards for accurate judgments
5. Build reputation through consistent participation

## Dispute Resolution Process

1. **Dispute Initiation**: Either party can raise a dispute
2. **Jury Selection**: Random selection from qualified juror pool
3. **Evidence Review**: All parties submit relevant documentation
4. **Voting Period**: Jurors cast their votes within time limit
5. **Resolution**: Majority vote determines outcome
6. **Execution**: Smart contract automatically executes decision

## Screenshots

![Walrus File Upload](https://github.com/user-attachments/assets/6319558e-67ff-4205-97ab-5c3bbb62bba2)
*Evidence upload system powered by Walrus storage*

![SuiScan Contract Verification](https://github.com/user-attachments/assets/75e924b0-dc0d-4611-8d9d-38b839b7bf9b)
*Live smart contract on Sui Devnet*

## Testing

Run the test suite:

```bash
# Frontend tests
npm run test

# Smart contract tests
cd backendbsa
sui move test
```

## Contributing

We welcome contributions to Coinflict! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details on how to submit pull requests, report issues, and suggest improvements.

### Development Setup

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## Team

**Coinflict** was developed by:

- Amir Ammar
- Akram Hamdouna
- Thomas Joyce

## Hackathon

This project was created for the **SUIxBSA Hackathon**, showcasing the potential of Sui blockchain technology in solving real-world property rental challenges.