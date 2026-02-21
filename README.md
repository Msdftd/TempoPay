# 💳 TempoPay — Stablecoin Merchant Payment Dashboard

> Lightweight, real-data merchant dashboard for receiving and sending stablecoin payments on Tempo Network (EVM Compatible).

![License](https://img.shields.io/badge/license-MIT-green)
![Network](https://img.shields.io/badge/network-Tempo%20Testnet-00e5a0)
![Type](https://img.shields.io/badge/type-Static%20Web3%20DApp-blue)

---

## 🚀 Live Demo

Deploy your own → [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/tempopay)

---

## 📌 What is TempoPay?

TempoPay is a **merchant-first payment dashboard** that lets Web3 businesses, freelancers, and crypto merchants:

- ✅ Connect MetaMask wallet
- ✅ View **real** native & token balances from blockchain
- ✅ Send stablecoin/native payments with invoice tracking
- ✅ Scan **real on-chain transactions** from recent blocks
- ✅ Generate shareable payment request links
- ✅ Real gas estimation before sending
- ✅ Auto-detect chain name & native currency
- ✅ Filter & sort transaction history

**Zero fake data. Zero random numbers. 100% real blockchain data.**

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, CSS, JavaScript (Single File) |
| Web3 | ethers.js v6 |
| Wallet | MetaMask (any EVM wallet) |
| Network | Tempo Testnet (any EVM chain) |
| Token | ERC-20 / TIP-20 Compatible |
| Fonts | DM Sans + Space Mono |
| Deployment | Vercel / Netlify / GitHub Pages |

---

## 📂 Project Structure

```
tempopay/
├── index.html          # Complete DApp (HTML + CSS + JS)
├── package.json        # Project metadata
├── vercel.json         # Vercel deployment config
├── LICENSE             # MIT License
└── README.md           # This file
```

Single-file architecture — no build step, no bundler, no npm install required.

---

## ⚡ Quick Start

### Option 1: Just open it
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/tempopay.git
cd tempopay

# Open directly in browser
open index.html
```

### Option 2: Local server
```bash
npx serve .
# Opens at http://localhost:3000
```

### Option 3: Deploy to Vercel
1. Push to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Import your GitHub repo
4. Click **Deploy** — done!

---

## 🔧 Configuration

After connecting wallet, go to **Settings** tab:

| Setting | Description |
|---------|------------|
| **Block Explorer URL** | Set your chain's explorer (e.g., `https://testnet.temposcan.io`) |
| **Token Contract** | Paste ERC-20 contract address to track token balance & send tokens |
| **Scan Depth** | Number of recent blocks to scan for your transactions (default: 200) |
| **Auto-refresh** | Toggle 30-second auto balance refresh |

---

## 🌐 Supported Chains

TempoPay auto-detects these chains (and works with any EVM chain):

| Chain | Symbol | Chain ID |
|-------|--------|----------|
| Ethereum | ETH | 1 |
| Sepolia | ETH | 11155111 |
| Polygon | MATIC | 137 |
| BSC | BNB | 56 |
| Arbitrum | ETH | 42161 |
| Optimism | ETH | 10 |
| Base | ETH | 8453 |
| Avalanche | AVAX | 43114 |
| Linea | ETH | 59144 |
| Tempo Testnet | NATIVE | Custom |

---

## 📋 Features Breakdown

### 🔐 Wallet Module
- MetaMask connect/disconnect
- Auto-reconnect on page load
- Real-time chain & account change detection
- Address display with copy button

### 💰 Balance Module
- Real native balance from `getBalance()`
- Real ERC-20 token balance from `balanceOf()`
- Live block number from chain
- Auto-refresh every 30 seconds

### 📤 Send Payment
- Native coin or ERC-20 token transfer
- Real `estimateGas()` before sending
- Invoice ID memo tracking
- MetaMask confirmation flow
- Real TX hash + block confirmation
- Success modal with explorer link

### 📥 Receive
- Full wallet address display
- One-click copy
- Payment link generator (auto-prefills send form via URL params)

### 📜 Transaction History
- Real on-chain TX scanning (block-by-block)
- Dashboard session TX tracking
- Deduplication of on-chain + dashboard TX
- Filter by type (incoming/outgoing)
- Sort by date or amount
- Explorer links for every TX

---

## 🛣️ Roadmap

- [x] MVP — Wallet, Send, Receive, TX History
- [ ] Invoice PDF generation
- [ ] Multi-token selector dropdown
- [ ] QR code generation for receive address
- [ ] Download TX history as CSV
- [ ] Backend integration (Express + MongoDB)
- [ ] Merchant accounts with role system
- [ ] Recurring payment support
- [ ] Telegram payment bot integration

---

## 🤝 Contributing

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/new-feature`)
3. Commit changes (`git commit -m 'Add new feature'`)
4. Push to branch (`git push origin feature/new-feature`)
5. Open a Pull Request

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

## 🎯 Positioning

> *"TempoPay simplifies stablecoin merchant payments on Tempo by providing a clean, low-cost, dashboard-driven experience for Web3 businesses."*

---

**Built with ❤️ for the Tempo ecosystem**
