
# Agentic btcFi

**Agentic btcFi** is an autonomous Bitcoin DeFi optimization agent that plans, analyzes, and executes yield strategies on behalf of its users. It monitors liquidity pools, evaluates APRs, and reallocates assets in real time to capture the best opportunities — without requiring constant human oversight.

> 🏆 **This project is a submission for the [Core Connect Global Buildathon](https://dorahacks.io/hackathon/core-connect-global-buildathon/detail)** — competing for a share of **up to \$1.2M in rewards**.
>
> The Core Connect Global Buildathon is an online, worldwide innovation event featuring BTCfi, AI, SocialFi, DeFi, Gaming, and Web3 infrastructure projects. It culminates in a **global pitch finale in Singapore at Token2049**, with travel scholarships for all finalists.


## ✨ Features

* **Autonomous Strategy Planning** – Forecasts and simulates yield optimization moves.
* **Real-Time Yield Assessment** – Tracks APR changes across multiple platforms.
* **Dynamic Asset Reallocation** – Moves funds to maximize returns.
* **Secure Wallet Execution** – Uses an `ethers.js` wallet to interact with smart contracts.
* **Multi-Platform Support** – Integrates with CoreDAO-supported DeFi platforms.


## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/agentic-btcfi.git
cd agentic-btcfi
```

### 2. Install dependencies

```bash
npm install
```

*(If using Yarn)*

```bash
yarn install
```

### 3. Create the `.env` file

Create a `.env` file in the project root with the following variables:

```env
# Blockchain RPC Endpoint
COREDAO_RPC_URL="https://rpc.coredao.org"

# Private key for the ethers.js wallet (DO NOT SHARE)
WALLET_PRIVATE_KEY="your-private-key"

# LangChain API key (if applicable)
LANGCHAIN_API_KEY="your-langchain-api-key"

# Additional API keys for DeFi platforms (if needed)
ARCHERSWAP_API_KEY=""
MOLTEN_API_KEY=""
NAWA_API_KEY=""
COREX_API_KEY=""
```

> ⚠️ **Important:** Never commit `.env` files to version control.


## 🚀 Usage

1. Ensure your `.env` file is configured.
2. Run the AI Agent:

```bash
npm run start
```

3. The agent will:

   * Fetch investment opportunities from CoreDAO-supported platforms.
   * Analyze APR and liquidity data.
   * Plan yield strategies.
   * Execute moves via the secure wallet.


## 🏗 High-Level Architecture

```plaintext
        ┌─────────────────────┐
        │    User Deposit     │
        │ (BTC-wrapped asset) │
        └───────────┬─────────┘
                    │
          ┌─────────▼─────────┐
          │   Agentic btcFi   │
          │   Planning Core   │
          └─────────┬─────────┘
                    │
    ┌───────────────┼───────────────────────────┐
    │               │                           │
┌───▼───────┐   ┌───▼────────────┐        ┌─────▼──────────┐
│ LangChain │   │ Data Fetchers  │        │  ethers.js     │
│ AI Logic  │   │ (APIs / SCs)   │        │ Wallet Layer   │
└────┬──────┘   └─────┬──────────┘        └─────┬──────────┘
     │                │                         │
     │        ┌───────▼─────────┐        ┌──────▼──────────┐
     │        │ CoreDAO Pools   │        │  On-Chain       │
     │        │ & Platforms     │        │  Execution      │
     │        └───────┬─────────┘        └──────┬──────────┘
     │                │                         │
     └────────────────┴─────────────────────────┘
                    │
          ┌─────────▼─────────┐
          │    User Yield     │
          │    Maximized      │
          └───────────────────┘

```



## 📚 Related Issues

* [#1 Setup LangChain for AI Agent](#1)
* [#2 Configure ethers.js Wallet](#2)
* [#3 Integrate CoreDAO Data Sources](#3)



## 📜 License

MIT License — free to use and modify.

