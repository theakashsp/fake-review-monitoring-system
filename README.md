# 🧠🔗 Fake Review Monitoring System

### AI-Driven, Verifiable & Decentralized Fake Review Detection for E-Commerce

![AI](https://img.shields.io/badge/AI-BERT%20%2B%20SVM%20Ensemble-blue)
![Blockchain](https://img.shields.io/badge/Blockchain-Polygon%20Amoy-purple)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express-green)
![Frontend](https://img.shields.io/badge/Frontend-React%20%7C%20Vite%20%7C%20Tailwind-blue)
![Database](https://img.shields.io/badge/Database-MongoDB-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Overview

Online shopping platforms rely heavily on customer reviews, yet fake and manipulated feedback undermines consumer trust. The **Fake Review Monitoring System** is a full-stack, AI-powered, and blockchain-backed platform that detects deceptive reviews and anchors verified genuine reviews on-chain to guarantee **transparency, immutability, and auditability**.

It combines three core pillars:
- **Verified Purchase Gating**: Ensures reviews are tied to verified product purchases (one review per verified purchase transaction).
- **AI / NLP Ensemble Detection**: Evaluates review authenticity using a **BERT + SVM (Word & Character TF-IDF)** ensemble via FastAPI.
- **Blockchain Audit Trail**: Hashes genuine reviews using **SHA-256** and records them on the **Polygon Amoy** testnet through the `ReviewLedger` Solidity smart contract.

---

## ✨ Features

- **Purchase Verification Workflow**: Initiate and verify purchases before unlocking review submission eligibility.
- **Dual-Model AI Detection**: Combines fine-tuned BERT sequence classification with an SVM + TF-IDF classifier for genuine vs. fake review scoring.
- **Cryptographic Integrity**: Generates SHA-256 hashes of review payloads (`backend/utils/crypto.js`).
- **On-Chain Immutability**: Stores and verifies review hashes via `ReviewLedger.sol` on Polygon Amoy.
- **Admin Monitoring Dashboard**: Tracks total reviews, verified purchases, flagged/fake reviews, and on-chain verification metrics at `/admin`.
- **Product Catalog & Seeding**: Includes sample product seeding (`backend/seedProducts.js`) and per-product rating/review analytics.

---

## 📁 Project Structure

```text
fake-review-monitoring-system/
├── ai-engine/                   # Python FastAPI ML inference service
│   ├── app.py                   # FastAPI server (BERT + SVM ensemble at POST /analyze)
│   ├── test_model.py            # Local BERT inference test script
│   ├── requirements.txt         # Python dependencies
│   ├── bert_fake_review_model/  # BERT tokenizer & config files
│   └── fake_review_model/       # Tokenizer & model config files
├── backend/                     # Node.js + Express REST API & MongoDB integration
│   ├── blockchain/              # Ethers.js contract service & ABI
│   ├── config/                  # MongoDB connection setup (db.js)
│   ├── controllers/             # Review submission & verification logic
│   ├── models/                  # Mongoose schemas (Product, Purchase, Review)
│   ├── routes/                  # Product & blockchain Express routes
│   ├── utils/                   # SHA-256 hashing & signature helpers
│   ├── server.js                # Express API entry point (port 5000)
│   ├── seedProducts.js          # Seeds sample e-commerce products into MongoDB
│   └── package.json
├── blockchain/                  # Hardhat smart contract project
│   ├── contracts/
│   │   └── ReviewLedger.sol     # Solidity smart contract for storing/verifying review hashes
│   ├── scripts/
│   │   └── deploy.js            # Deployment script for ReviewLedger
│   ├── hardhat.config.js        # Hardhat & Polygon Amoy network config
│   └── package.json
├── frontend/                    # React + Vite + Tailwind CSS web application
│   ├── src/
│   │   ├── api/                 # Axios & fetch API client (api.js)
│   │   ├── components/          # AdminDashboard, Popup, ReviewBox
│   │   ├── pages/               # Home, ProductsPage, VerifyPurchase, ReviewPage
│   │   └── App.jsx              # Client-side routes
│   └── package.json
├── LICENSE                      # MIT License
└── README.md
```

---

## 🧱 Tech Stack

| Layer | Technologies |
|------|--------------|
| **Frontend** | React 19, Vite, React Router, Tailwind CSS, Axios |
| **Backend** | Node.js, Express 5, Mongoose, Ethers.js v6, Crypto |
| **Database** | MongoDB (Local or MongoDB Atlas) |
| **AI / NLP** | Python, FastAPI, Uvicorn, PyTorch, HuggingFace Transformers (BERT), Scikit-Learn (SVM + TF-IDF), SciPy, NumPy |
| **Blockchain** | Solidity `^0.8.0` (compiled with `0.8.20`), Hardhat, Polygon Amoy Testnet |

---

## 🔄 System Architecture & Workflow

1. **Browse & Purchase**: A user selects a product on the React frontend and initiates/verifies a purchase (`POST /api/purchase/initiate` and `POST /api/purchase/verify`).
2. **Submit Review**: Once verified, the user submits a review (`POST /api/reviews`) tied to their `purchaseTransactionHash`.
3. **AI Analysis**: The backend sends the review text to the AI Engine (`POST http://localhost:8000/analyze`), where BERT and SVM compute genuine/fake probabilities and a `trust_score`.
4. **Cryptographic Hashing & On-Chain Anchoring**: The backend generates a SHA-256 hash of the review. Reviews classified as `REAL` are anchored on Polygon Amoy via `ReviewLedger.storeReview(bytes32 _hash, uint8 _aiScore)`.
5. **Persistence & Monitoring**: The review, AI probability score, and transaction hash are saved to MongoDB and surfaced on product pages and the Admin Dashboard (`/admin`).

---

## 🚀 Step-by-Step Setup Guide

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **Python** (3.9+ recommended) and **pip**
- **MongoDB** (local instance or MongoDB Atlas connection string)
- **Polygon Amoy RPC URL** (e.g., Alchemy / Infura) and a funded test wallet private key (for smart contract deployment & on-chain writes)

---

### 1. Clone the Repository

```bash
git clone https://github.com/theakashsp/fake-review-monitoring-system.git
cd fake-review-monitoring-system
```

---

### 2. Blockchain Setup (Smart Contract)

```bash
cd blockchain
npm install
```

Create a `.env` file inside `blockchain/`:

```env
RPC_URL=your_polygon_amoy_rpc_url
PRIVATE_KEY=your_wallet_private_key
```

Compile and deploy `ReviewLedger.sol` to Polygon Amoy:

```bash
npx hardhat compile
npx hardhat run scripts/deploy.js --network polygon_amoy
```

Copy the deployed contract address printed in the terminal for the backend configuration.

---

### 3. Backend Setup

```bash
cd ../backend
npm install
```

Create a `.env` file inside `backend/`:

```env
MONGODB_URI=your_mongodb_connection_string
RPC_URL=your_polygon_amoy_rpc_url
PRIVATE_KEY=your_wallet_private_key
CONTRACT_ADDRESS=your_deployed_review_ledger_address
PORT=5000
```

*(Optional)* Seed sample products into MongoDB:

```bash
node seedProducts.js
```

Start the backend server:

```bash
node server.js
```

The backend API runs on `http://localhost:5000` (health check: `GET /api/health`).

---

### 4. AI Engine Setup

```bash
cd ../ai-engine
pip install -r requirements.txt
```

> **Note on Model Weights**: Large binary model files (`*.safetensors`, `*.pkl`) are excluded from Git via `.gitignore`. Ensure your trained BERT model weights (`bert_fake_review_model/model.safetensors`) and SVM/TF-IDF pickles (`svm_model_files/svm_model.pkl`, `tfidf_word.pkl`, `tfidf_char.pkl`) are present locally in `ai-engine/` before starting Uvicorn.

Start the FastAPI server:

```bash
uvicorn app:app --reload
```

The AI inference server runs on `http://127.0.0.1:8000`.

---

### 5. Frontend Setup

```bash
cd ../frontend
npm install
npm run dev
```

The React + Vite frontend runs on `http://localhost:5173`.

---

## 📡 API Reference

### Backend API (`http://localhost:5000/api`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Service and MongoDB connection health check |
| `GET` | `/products` | List all products |
| `POST` | `/products` | Create a product |
| `GET` | `/products/:productId` | Get product details, reviews, and rating stats |
| `POST` | `/purchase/initiate` | Create a purchase record for a product |
| `POST` | `/purchase/verify` | Mark a purchase as verified and eligible for review |
| `POST` | `/reviews` | Analyze review via AI, store genuine reviews on-chain, and save to DB |
| `GET` | `/reviews/product/:productId` | Fetch paginated/filtered reviews for a product |
| `GET` | `/reviews/check-eligibility/:purchaseTxHash` | Check if a purchase is eligible for review submission |
| `GET` | `/reviews/transaction/:txHash` | Look up a review by transaction hash |
| `GET` | `/admin/stats` | Aggregated platform, review, and blockchain stats |
| `GET` | `/admin/fake-reviews` | List reviews flagged as fake/suspicious |
| `GET` | `/admin/reviews` | Paginated admin review listing with filters |

### AI Engine API (`http://127.0.0.1:8000`)

**Request:** `POST /analyze`

```json
{
  "review": "This product is amazing and works perfectly!"
}
```

**Response:**

```json
{
  "label": "genuine",
  "bert_genuine": 0.9612,
  "svm_genuine": 0.9425,
  "final_genuine": 0.9519,
  "bert_fake": 0.0388,
  "svm_fake": 0.0575,
  "final_fake": 0.0481,
  "trust_score": 0.952
}
```

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
